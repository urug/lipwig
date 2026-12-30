# 1. One file per request; a collection is a directory

Date: 2026-12-30
Status: accepted

lipwig needs an on-disk format for requests before anything else can be built on it. We store each Request as its own plain-text file and represent a Collection as a directory of those files, so git is lipwig's sync and sharing mechanism: a change to one request is a change to one file, diffs stay reviewable, and users can grep or open requests in $EDITOR without lipwig running.

## Options
- **One file per request, collection is a directory** (chosen): collection-wide data such as request order and shared settings needs its own file in the directory, and lipwig must handle files that were added, renamed, or hand-edited behind its back.
- **One document per collection** (as in Postman and Insomnia exports): saves are a single atomic write, order and collection settings live naturally in one place, import/export with those tools is close to 1:1, and the app never sees a half-edited tree. It lost because every edit produces a hunk in one large file, merge conflicts between teammates are common, and the file is awkward to read or edit outside the app.
- **Database with export** (app state is the source of truth): fastest queries and simplest consistency, but git becomes an export target rather than the source of truth, which defeats the terminal-native workflow.

## Consequences
Postman/Insomnia import and export become translation layers rather than near-identity mappings. Request order lives in the one collection-level file, so concurrent adds or reorders on separate branches still conflict there; this design moves that hotspot to one small file rather than removing it. Revisit if lipwig ever needs transactional multi-request edits that a filesystem can't provide.
