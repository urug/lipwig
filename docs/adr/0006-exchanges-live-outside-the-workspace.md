# 6. Exchanges live outside the Workspace, with Secrets redacted

Date: 2026-12-30
Status: accepted

Every send of a **Request** produces an **Exchange**, and Exchanges hold what ADR 0004 keeps out of the working tree: resolved **Secret** values in the sent request, and often in the Response too. Exchanges are kept in lipwig's own per-user data directory, keyed by the **Workspace** ID and the Request ID as Secrets are, so every clone and worktree of a Workspace shares one history and moving a directory orphans nothing. Every send is kept, pruned by age and count. Before an Exchange is written, the request is stored as resolved before lipwig's own encoding, with each Secret left as its `{{name}}`, and every literal occurrence in the Response of a Secret value used for that send is replaced the same way.

## Options
- **Data directory, Secrets redacted on write** (chosen): history is invisible to `grep`, `$EDITOR` and `git`, which cuts against the terminal-native workflow; lipwig must offer its own way to read and search Exchanges; a stored Exchange can't be replayed byte for byte without the keychain; tokens a Response mints are stored as received.
- **Gitignored files beside the Collection** (`.lipwig/history/`): plain files you can grep, diff and open in `$EDITOR`, consistent with ADR 0001's everything-is-a-file stance, and easy to delete with `rm`. It lost for ADR 0004's reason: one `git add -f`, a bad `.gitignore` or a `cp -r` shares every token a Response ever returned, and redaction can't catch minted tokens.
- **Store verbatim, or encrypt the store**: verbatim gives exact replay and faithful debugging of auth problems; encryption keeps that while protecting the disk. Verbatim lost because it puts plaintext Secrets on disk the moment they leave the keychain; encryption lost because it adds a key-management layer to protect data that redaction simply doesn't keep.
- **Memory only, or latest per Request**: no store to secure or prune. It lost because comparing today's 500 with yesterday's 200 is the main reason to keep history.
- **Pattern-based redaction** (credential-looking headers and JSON keys): would catch tokens a Response mints. It lost because a heuristic with false positives alters Response bodies unpredictably and its misses give false assurance.

## Consequences
Chaining (feeding one Response's value into another Request) can't assume a stored Exchange holds the real value of anything that was a Secret. Revisit if users need to share an Exchange with a teammate, since nothing here can be committed.
