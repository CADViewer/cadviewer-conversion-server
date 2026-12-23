## Git Policy
- Never create a git commit or run `git push` without an explicit instruction from the user in the prompt.
- Always run tests and present a summary of changes before requesting to commit.

## Request Handlers Must Not Block the Event Loop
- Never use synchronous fs calls (`readdirSync`, `statSync`, `readFileSync` on large or unbounded data, recursive walks) inside a request handler. Node serves every request on one thread, so one blocking handler stalls all others (CORS preflights, `callapiconversion`, `getcadviewercontent`) for its whole duration.
- Walk directory trees with `fs.promises` and bounded concurrency; see `libs/folder-tree.js` (async walk, shared single-flight cache, `?refresh=true` bypass).
- The `content/` root holds ~12,800 files: test anything that lists or scans it against the real tree, not a small fixture.

## Regressions
### Default DWG demo stalls 12-25 s (listdwgdirectory)
- Symptom: with a logged-in browser the default DWG demo hangs in bursts of 12-25 s, even on a converter cache hit; preflights show "stalled", `callapiconversion`/`getcadviewercontent` show "waiting for server response". curl without a token is always fast; the SVG demo is unaffected.
- Cause: `GET /listdwgdirectory` walked all of `content/` with synchronous `readdirSync`/`statSync`, freezing the event loop. The front end also called it several times at startup and on every panel open and close.
- Files: `routes/listdwgdirectory.js`, `libs/folder-tree.js`; front end `FolderListRightPanel.component.tsx`, `folderFetchMode.ts`.
- Invariant: the listing is asynchronous and bounded; other requests stay responsive during a full walk (measured under 0.22 s on the 12,800-file tree).
- Test: `libs/folder-tree.test.js`.
- How it was found: a Node CPU profile (`node --require <preload that records an inspector Profiler session and event-loop lag> app.js`) showed `statSync` from `listFolderStructure` as ~47 s of a 240 s window. Use the same approach for any "server is slow only from the browser" report.