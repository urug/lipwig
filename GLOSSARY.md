# Glossary

## Collection
A directory of **Request** files and **Folder**s, plus one collection-level file for settings, order and the Collection's stable ID, that is the unit a team shares and copies within a **Workspace**.

## Environment
A named set of variable values, such as `local` or `staging`, of which a **Workspace** has exactly one active at a time; it is defined by an environment file of that name at the Workspace level, in a **Collection**, or both. The reserved name `default` is never active itself; it supplies fallback values beneath whichever Environment is.

## Exchange
The record of one send of a **Request**: the **Environment** that was active, the request as resolved for that send, the Response or the failure that came instead, and when it happened. A Request's Exchanges, newest first, are its history.
_Avoid:_ response (only half of an Exchange), run (Postman's word for sending a whole Collection)

## Folder
A subdirectory of a **Collection** that groups **Request**s and other Folders for organization, and may carry its own settings file that applies to everything beneath it.

## Request
One HTTP call a user can edit and send, stored as a single plain-text file that carries its own stable ID.

## Secret
A variable whose **Environment** file declares its name but not its value; the value comes at send time from the OS keychain or from an external reference (`env:`, `op://`) written in the file.

## Workspace
The directory tree under a `lipwig.toml` marker file, which carries the Workspace's stable ID, holding the **Collection**s that lipwig loads together.
