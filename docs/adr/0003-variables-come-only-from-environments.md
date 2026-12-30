# 3. Variables come only from Environments, never from settings files

Date: 2026-12-30
Status: accepted

ADR 0002 substitutes `{{variable}}` placeholders at send time, which forces a choice of where their values live. A `{{variable}}` takes its value only from Environment files, per key: the Collection's file for the active **Environment**, then the Workspace's, then the Collection's reserved `default` file, then the Workspace's. `default` is never selectable, and a named Environment always beats any `default`. Request, Folder and Collection settings files carry settings (auth, timeouts, redirects) and never define variables. No settings file can pin a variable, so switching Environment reaches every Request in the Workspace.

## Options
- **Variables only from Environments** (chosen): a Folder cannot pin a different value for its subtree; it must reference a differently named variable (`{{adminBaseUrl}}`) defined in each Environment. Resolution has four steps, so lipwig must show which file a value came from.
- **Environments as the outermost layer of the settings cascade** (Request → Folder → Collection → Collection environment → Workspace environment), as Postman and Bruno do with folder- and collection-scoped variables: one resolution rule instead of two, a Folder can pin a host for its subtree, constants live once in the Collection file, and Postman/Bruno imports map nearly one to one. It lost because any key pinned above the Environment makes switching Environment silently do nothing for that subtree, which is how a request meant for staging reaches prod.
- **Cascade wins, with a shadowing warning**: keeps the cascade's flexibility and makes the shadowing visible. It lost because a warning on every send of a pinned subtree is either ignored or turned off, and the failure it guards against is the dangerous one.
- **Default ranked by level** (Collection `staging` → Collection `default` → Workspace `staging` → Workspace `default`): keeps each Collection's values together. It lost because a Collection's `default` would then beat the Workspace's named Environment, reintroducing the silent pinning this ADR rejects.

## Consequences
Postman and Bruno importers must translate folder- and collection-scoped variables, either into Environment files or into renamed variables, rather than copying them across. A `default` that defines an environment-specific key such as `baseUrl` reintroduces silent pinning for any Environment that leaves that key out; nothing guards against this yet. Revisit if users routinely expect `default` to be selectable.
