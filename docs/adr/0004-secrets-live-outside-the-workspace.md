# 4. Secret values live outside the Workspace

Date: 2026-12-30
Status: accepted

ADR 0001 makes git lipwig's sharing mechanism, so every **Environment** file is committed, yet some variables (tokens, passwords) must never reach a repository. A **Secret** is declared by name in a committed Environment file, and its value lives outside the Workspace: in the OS keychain, or behind an external reference written in the file (`env:STAGING_TOKEN`, `op://vault/item`) that lipwig resolves at send time. A teammate who clones a Collection sees which Secrets it needs, and no Secret value ever sits in the working tree.

## Options
- **Keychain plus external references** (chosen): values are invisible to `grep`, `$EDITOR` and `git diff`, which cuts against the terminal-native workflow; headless machines without a keychain (SSH sessions, CI, minimal Linux) must use `env:` references; lipwig owns a keychain integration per OS.
- **Gitignored local overlay per Environment** (`staging.local`, as Bruno and dotenv do with `.env`): plain text, editable in `$EDITOR`, works identically on every machine including CI, needs no OS integration, and is the convention most developers already know. It lost because the value sits in the working tree, one `git add -f`, a bad `.gitignore` edit, or a `cp -r` of the Collection away from being leaked or shared, and a leaked secret cannot be un-leaked.
- **External references only**: no lipwig-owned storage at all. It lost because a solo developer without a vault would have to export shell variables for every token, which pushes them toward pasting values straight into committed files.

## Consequences
Postman and Bruno imports must move secret values into the keychain and rewrite the file to a declaration. Revisit if headless use becomes the main way lipwig is run, since there the keychain adds nothing over `env:`.
