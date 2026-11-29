# Upstream issue drafts (review only, do not merge)

## Draft 1

**Title:** pass items create/update: take the note, username and email from stdin, byte for byte

````markdown
### What you want to do

Create and edit Pass items from a program that drives `proton` non-interactively, without any part of the item appearing in the command line (where `ps` and the shell history show it), and without the value being altered on the way in.

#14 moved the password out of argv with `--secret-file NAME=FILE` (`-` for stdin), and I read the v5.6.0 source to see what that leaves. Four gaps remain:

1. **The note, the username and the email can only be given as `--note`, `--username` and `--email`**, so they are in argv. Each of them can be the secret part of a login: a note often holds recovery codes, a username can be an API key, an email address identifies a person. `--secret-file note=-` does not help: only the names in `secretFields` (`cvv`, `number`, `password`, `pin`, `private-key`, `totp-uri`) are item fields, and any other name becomes a hidden custom field. So `--secret-file note=-` succeeds and stores a hidden custom field called `note`, and leaves the note alone.
2. **A value is trimmed** (`strings.TrimSpace` in `internal/cli/kit/secrets.go`). That is right for a password read from a file with a trailing newline. It is wrong for a note, whose leading and trailing spaces or line breaks can be part of it, and for a password that really ends in a space. There is no way to store such a value exactly.
3. **Standard input can be read once**, so a caller with a password and a note for one item has to put one of them in a temporary file, which is what it was trying to avoid.
4. **`items update` ignores a field the item does not have.** `ItemEdit` only has cases for a login and a Wi-Fi network (`internal/service/pass/items.go`), so `items update <note item> --password ...` drops the password without an error. As far as I can tell from reading the source, the item is then saved again unchanged and the command reports an edit. I have not run this against a live account.

### Where this lives in Proton's own clients

Every one of these fields is in the item form of the Pass web app and desktop app. The question here is only how the CLI receives them, not whether it should.

### The command you would want to type

A single stream on stdin that carries every secret field of one command, with the length of each value stated up front so that nothing needs escaping and nothing is trimmed. For example, one framing that does this (the format is a suggestion; any encoding that can carry arbitrary bytes and several fields in one read would do):

```console
$ printf 'secret-frames/1\npassword:6\ns3cr3t\nnote:13\nline 1\nline 2\n' \
    | proton pass items create --type login --name Example --secret-frames -

$ printf 'secret-frames/1\nnote:5\nnew  \n' \
    | proton pass items update ITEM --secret-frames -
```

Each frame is `NAME:LENGTH`, a newline, `LENGTH` bytes, a newline. `NAME` is one of `password`, `note`, `username` or `email`, each at most once. The value is stored exactly as sent. A frame for a field that the item type does not have (a password for a note, a username for anything but a login) is an error before anything is written, and a field given both by a frame and by its own flag is refused rather than resolved silently.

I understand why #14 went with per-field `NAME=FILE` rather than one JSON object: a field name has to travel with its source, and stdin can only be read once. A framed stream keeps the name with the value and still uses a single read. If you would rather extend `--secret-file` (for example by letting `note`, `username` and `email` name the item's own fields and by adding a way to skip the trim), that would close gaps 1 to 3 for me as well; gap 4 is independent of either.

### What you have found out

I have this working as one commit on a fork of v5.1.0, with tests, and can describe or test anything here. I know pull requests are off, so I am not sending one; I am filing this so you can decide whether you want it and in which shape.
````

## Draft 2

**Title:** pass: a vault whose keys or pages cannot be read is left out of items list and trash list without a trace

````markdown
### What you want to do

Know whether a Pass listing is complete. Today `proton pass items list` and `proton pass trash list` can return fewer items than the account holds, and neither the screen nor the JSON envelope says so.

In v5.6.0, `itemsFull` (`internal/service/pass/items.go`) reads every wanted vault and, for each one, drops it when its share keys cannot be decrypted or its items cannot be fetched:

```go
sk, err := s.decryptShareKeys(ctx, v.ShareID)
if err != nil {
    return nil
}
items, err := s.fetchItems(ctx, v.ShareID, sk, withTrashed)
if err != nil {
    return nil
}
```

The doc comment states it ("A vault that cannot be read is left out."), but nothing is recorded. The rest of the Pass code already treats a lost vault as a loss that counts: `internal/service/pass/folders.go` calls `skip.Record(ctx, skip.KindVault, v.ShareID, skip.Unreadable, err)` when it cannot read one, and `KindVault` is in `skip.Hides`. Items are handled the same way inside a vault (`skip.Record(ctx, skip.KindItem, ...)`). The vault loop is the one place where the loss is silent.

The consequence for a script is that an empty answer from `items list --vault=NAME` is ambiguous: it can mean "the vault is empty" or "the vault could not be read". A program that restores, empties or backs up on the strength of that listing cannot tell the two apart, and the user gets no warning that the listing is short.

### Where this lives in Proton's own clients

Not applicable: this is about the CLI saying what it could not read. I did not check how the Pass apps present an unreadable vault.

### The command you would want to type

No new command. The same invocation, with the existing skipped-count behaviour:

```console
$ proton pass items list --vault=Work
```

with the usual warning that the listing is short, and `skipped` in the JSON envelope counting the vault, as it does for any other `skip.Record`. The reason distinguishes "keys could not be decrypted" from "items could not be fetched" so that a stranger reading the log can tell which one it was.

### What you have found out

The fix is two `skip.Record(ctx, skip.KindVault, v.ShareID, skipReason(err), err)` lines in the two `return nil` branches above, plus a test that a vault which fails to decrypt is counted and the other vaults are still listed. I have this on a fork as one small commit with tests; I am not sending a pull request since they are off here.
````

## Draft 3

**Title:** pass trash list: add --vault, so the trash of a single vault (hidden or not) can be listed

````markdown
### What you want to do

List what one vault holds in its trash, including a hidden vault.

`proton pass trash list` has no vault flag. It walks every vault the user has not hidden, and the help text says "What a hidden vault holds in its trash is left out." `trash empty` leaves it alone for the same reason. So the trash of a hidden vault cannot be listed at all unless the user first runs `vaults unhide`, which changes the account to read it. Meanwhile `items list --vault` already names a hidden vault on purpose ("A hidden vault is left out unless --vault names it"), so the two commands disagree.

Two things follow for someone scripting it:

- a hidden vault that is set up to be reached explicitly looks like it has an empty trash, when it has not;
- a program that knows which vault it cares about still has to read every vault's trash and filter, and a vault it cannot read is silently missing from the result (see the separate issue about unreadable vaults).

### Where this lives in Proton's own clients

I have not checked how the Pass apps present the trash of a hidden vault. The request is about parity inside the CLI: `items list --vault` can read a hidden vault, `trash list` cannot.

### The command you would want to type

```console
$ proton pass trash list --vault=Work
$ proton pass trash list --vault=<share ID>
```

`--vault` takes a name or an ID, as it does on `items list`, and reads that vault whether it is hidden or not. Without `--vault` nothing changes. An unknown name or ID should be an error, not an empty list: an empty trash and a typo must not look the same. `trash restore` and `trash empty` can stay as they are for this request.

### What you have found out

The change is small: `ItemsTrashed` takes the vault filter that `itemsFull` already has, resolves it with `ResolveVault` (which gives the error for an unknown vault), and the help line becomes "...is left out unless --vault names it." I have this on a fork as one commit with tests and a docs change; I am not sending a pull request since they are off here.
````
