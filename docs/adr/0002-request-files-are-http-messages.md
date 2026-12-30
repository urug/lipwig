# 2. Request files are HTTP messages with a metadata header

Date: 2026-12-30
Status: accepted

ADR 0001 makes each Request a plain-text file, so its format is what every user reads, diffs, and edits by hand. We write the request itself as literal HTTP text (request line, headers, blank line, verbatim body) preceded by a small metadata block holding the Request's ID and settings. The metadata block is written as `# @key value` comment lines, the convention JetBrains and VS Code REST Client already use for `# @name`, so a lipwig Request file stays a valid `.http` file those tools can run. Anyone who knows HTTP can read the file, and bodies stay byte-for-byte as sent.

## Options
- **HTTP message with a metadata header** (chosen): lipwig still owns a parser for the metadata block and for `{{variable}}` placeholders, and some settings (auth helpers, scripts) have no natural home in HTTP syntax and must live in the metadata block.
- **YAML or TOML**: off-the-shelf parsers in every language, schema validation tools, and a format every developer already knows. It lost because request bodies become block strings whose indentation and escaping get in the way of hand-editing, and the file no longer looks like the request it sends.
- **Custom DSL** (as in Bruno's `.bru`): can be designed for clean diffs, with named sections for body, auth, scripts, and tests, all as first-class syntax. It lost because lipwig would own a whole grammar and its parser forever, and no editor highlights it.

## Consequences
Features that don't fit HTTP syntax (scripts, tests, multi-step auth) push the metadata block to grow; if it starts carrying most of the file, revisit.
