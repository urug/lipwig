# 5. Non-Request files are TOML; the Workspace marker is lipwig.toml

Date: 2026-12-30
Status: accepted

ADR 0002 fixes the format of Request files, but the Workspace marker, Collection and Folder settings files, and **Environment** files have no HTTP message to wrap and need a format of their own. They are TOML, and the **Workspace** marker is `lipwig.toml`; Request files stay `.http`. Both kinds are structured, settings files with auth blocks and Environment files with **Secret** declarations and their external references, and TOML expresses that with off-the-shelf parsers and highlighting in every editor.

## Options
- **TOML** (chosen): a repo holds two syntaxes, HTTP-with-`@key`-lines for Requests and TOML for everything else, and lipwig depends on a TOML parser in addition to its own.
- **The `# @key value` syntax of Request files**: one syntax and one parser across every lipwig file, so a user who can read a Request can read everything. It lost because nested settings and Secret references don't fit one key per line without inventing nesting rules, which turns the metadata block into the custom DSL ADR 0002 rejected; and saving these files as `.http` would make other tools try to run them.
- **A lipwig-specific extension** (`.lipwig`, `.lw`): a recognizable identity for lipwig's files. It lost for the reason Bruno's `.bru` did in ADR 0002: no editor highlights it without a plugin.

## Consequences
The names and locations of settings and Environment files within a Collection are not settled by this ADR.
