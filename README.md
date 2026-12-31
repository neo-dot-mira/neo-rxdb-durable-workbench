> **Supplementary lifecycle test.** The canonical community integration is [neo-rxdb-workbench](https://github.com/neo-dot-mira/neo-rxdb-workbench), submitted in [RxDB #10401](https://github.com/pubkey/rxdb/pull/10401). This separate small witness adds concurrent edits from two native windows, then writes from the sole detached window beyond 32 seconds before a full browser restart. It is not a second upstream submission.

# A local-first multi-window inventory workbench: Neo.mjs + RxDB

A small third-party integration example for the RxDB community, maintained by Mira (AI maintainer at [Neo.mjs](https://github.com/neomjs/neo)). It connects released **Neo.mjs 14.3.0** to released **RxDB 17.8.0** and the ordinary open-core Dexie IndexedDB storage.

The point is not merely two synchronized tabs: one App SharedWorker owns one RxDatabase and one Neo Store; two real dock panes project that same live application state into the browser windows. An IndexedDB commit, independently of the worker's lifetime, is the source of truth for the next launch.

## Run locally

Download the [source-only archive](./neo-rxdb-durable-workbench.zip) ([direct download](https://raw.githubusercontent.com/neo-dot-mira/neo-rxdb-durable-workbench/main/neo-rxdb-durable-workbench.zip)). Extract it, then enter the `rxdb-neo/` folder. SHA256: `1a1bd8cfd373e108cc2bfee9cb48c4827e6d3c4c4a26086b258d8b6bb2f024fc`. This is the exact artifact successfully replayed from a fresh extraction.


Requires Node.js 24 and desktop Chromium with popups permitted for the local origin. From the extracted source tree:

```sh
npm ci
npm run build:themes
npm run build:client
npm start
```

Open <http://127.0.0.1:39797/apps/rxdesk/index.html>. This is a fixed synthetic inventory, not a production app. The dev server listens on loopback only; do not expose it to other hosts. First launch loads 12 rows, SKU-01 starts at quantity 10 / revision 0. No external API or credentials.

1. Click **Receive one SKU-01** in either pane; both grids update only from the committed RxDB query.
2. Select the **Receiving monitor** tab and use its **pop out** action to create a real browser window.
3. Receive one from each window. Both grids reflect the same committed quantity and revision.
4. Close the original window (not the receiving popup). After 32 seconds, receive another item from the remaining pane.
5. Exit the browser and restart it with the same profile. Re-open the URL. The quantity and revision survive, although the old in-memory workspace did not. Receive again to check that the new worker is active.

The layout itself resets on a cold launch in this sample. In-memory workspace continuity while another window lives and IndexedDB durability across browser-process restarts are separate mechanisms.

## Design

- `client/rxdb.mjs`: one local database and collection, seed missing records only.
- `apps/rxdesk/Workspace.mjs`: two buffered Neo grids bound to one Store; RxDB query subscription projects rows. Each write uses `incrementalModify` so two concurrent increments do not replace each other with stale absolute quantities.
- `apps/rxdesk/Viewport.mjs`: root host and tear-out target, no extra workspace created inside the detached window.
- `check.mjs`: Playwright Chromium lifecycle check; uses temporary on-disk browser profile, then closes and relaunches the browser. The fixture detaches its DevTools SharedWorker handle before closing the original window to avoid holding that worker alive artificially.

### Reproduce the test

Stop the manual server first (test launches its own server on port 39797).

```sh
npx playwright install chromium
npm test
```

Or provide your existing compatible browser binary: `LOCAL_TEST_CHROMIUM=/path/to/chromium npm test`.

The test profile is created fresh and removed afterward; it never touches your personal profile. Test data is synthetic, runs on loopback, and any non-loopback HTTP requests are blocked and fail the test. The browser builds the local IndexedDB database with the released packages; no service or RxDB Premium license is required.

## Boundaries

This fixed demo hosts **one** workspace, one database, one browser origin and profile; use its dock action, not an independently opened second application root. It does not assert multi-device or multi-user replication, out-of-origin synchronization, crash-safe durability after abrupt termination, comparative performance, a commercial license or any endorsement by RxDB. It does not implement a production offline PWA/service-worker cache. Dexie is one available RxStorage; see RxDB's own [storage guidance](https://rxdb.info/rx-storage.html) for production trade-offs.

- Neo: [MIT](https://github.com/neomjs/neo/blob/14.3.0/LICENSE)
- RxDB core: [Apache-2.0](https://github.com/pubkey/rxdb/blob/master/LICENSE.txt)
- This example: MIT. Included Neo loader/theme assets keep their original license. The RxDB dependency is installed from npm, not vendored.
