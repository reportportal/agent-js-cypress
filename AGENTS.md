# AGENTS.md

`@reportportal/agent-js-cypress`: a **Cypress reporter + plugin** that reports runs to ReportPortal via `@reportportal/client-javascript`. It spans three processes bridged by `node-ipc` and `child_process`. Plain CommonJS JS (no build); Node >= 14; Jest for its own tests.

See `DEV_GUIDE.md` for the process diagram, event flow, item tree, and code patterns.

## Commands

| Task       | Command                                                                                                                      |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Install    | `npm install`                                                                                                                |
| Lint       | `npm run lint` (ESLint + Prettier over the repo); fix with `npm run format`                                                  |
| Test       | `npm test` (`--detectOpenHandles`); one file `npx jest test/reporter.test.js`; one test `-t "<name>"`                        |
| Coverage   | `npm run test:coverage` (global 80% threshold; plugin, commands, IPC entry and merge files are excluded in `jest.config.js`) |
| Code graph | `npm run codegraph` (sync), `-- --force` (rebuild)                                                                           |

CI (`.github/workflows/CI-pipeline.yml`, Node 24): `npm install` → `npm audit --audit-level=high --omit=dev` → lint → test:coverage.

## Rules & gotchas

**Event handlers**

- `CypressReporter` (`lib/cypressReporter.js`) only forwards: it serializes Mocha events with `getSuiteStartInfo` / `getTestInfo` / `getHookInfo` and `worker.send`s them. All `RPClient` work happens in `Reporter` (`lib/reporter.js`) inside the forked worker.
- Never `await` a client call in a handler; the client orders requests by `tempId`. `runEnd` waits with `getPromiseFinishAllItems` plus `videoPromises` before `finishLaunch`.
- Never throw from a handler; log the error instead.
- Pair every `startTestItem` with a `finishTestItem` under the right parent `tempId`.

**State & lifecycle**

- Three processes: the plugin (`setupNodeEvents` → `registerReportPortalPlugin`, IPC **client**), the reporter (Mocha reporter in Cypress's Node process, IPC **server**), and the worker (`lib/worker.js`, forked by the reporter, owns `Reporter` + `RPClient`). Data crosses boundaries only as plain serializable objects.
- Cypress creates a new reporter per spec. Static fields on `CypressReporter` (`currentLaunch`, `totalLaunches`, `worker`) carry state across specs; with `autoMerge` the worker is forked once and the launch finishes after the last spec (`shouldStopLaunch`).
- `parallel` / `isLaunchMergeRequired` use a lock file (`mergeLaunchesUtils.js`) and merge launches at the end (`mergeLaunches.js`).
- `Reporter` state lives in fields: `testItemIds`, `hooks`, `suitesStackTempInfo`, `cucumberSteps`, `videoPromises`, current-test finish params.

**Known traps**

- An in-test API call travels `cy.task('rp_…')` → plugin `on('task')` → `ipc.of.reportportal.emit(IPC_EVENTS.*)` → reporter's `startIPCServer` listener → `worker.send(reporterEvents.*)` → `worker.js` switch → `Reporter` method. A new API method touches every hop, plus `lib/commands/reportPortalCommands.js` and its `.d.ts`.
- The IPC server must be stopped, or `npm test` and user runs hang (why Jest runs with `--detectOpenHandles`).
- `node-ipc` is pinned to `9.1.5` on purpose; don't bump it.
- Video upload needs Cypress `video: true` plus `uploadVideo`; only failed specs unless `uploadVideoForNonFailedSpec`. The video is sent when the spec's root suite finishes (`finishSuiteWithVideo`, waits up to `waitForVideoTimeout`) and uses the ffmpeg packages.
- HTTP, retries, auth, proxy and config validation belong to `@reportportal/client-javascript`, not here.

## Public contract

Users depend on these. Ask before changing any, and update `README.md` in the same change.

- `index.js` does `module.exports = require('./lib/cypressReporter')`; users set `reporter: '@reportportal/agent-js-cypress'` with `reporterOptions`.
- `require('@reportportal/agent-js-cypress/lib/plugin')` → `registerReportPortalPlugin(on, config, callbacks?)` for `setupNodeEvents`.
- `require('@reportportal/agent-js-cypress/lib/commands/reportPortalCommands')` → the `cy.*` commands and their typings; the `rp_*` task names.
- Options come from `reporterOptions` (`getConfig`), including `autoMerge`, `parallel`, `reportHooks`, `uploadVideo`, `uploadVideoForNonFailedSpec`, `waitForVideoTimeout`, `debugIpc`, `retryIpcInterval`.
- `package.json`: `main: index.js`, `files: ["/lib"]`, `engines.node >=14.x`, scripts.

## Tests

- Jest; specs match `test/**/*.test.js`. Every `lib/` change comes with a test.
- Reuse `test/mock/mocks.js` (`RPClient`, `getDefaultConfig`, `MockedDate`) instead of new mocks.
- Never hit a real ReportPortal, and never start a real IPC server in a spec.

## Code graph

When `codegraph` MCP tools are available (`.codegraph/`, gitignored), prefer `codegraph_explore` before reading or editing symbols and check dependents. If results don't match disk, resync with `npm run codegraph` (`-- --force` to rebuild).

## Boundaries

**Always**

- Run `npm run lint` and `npm test` before calling a change done.
- Update `README.md` when a user-facing option, command, or default changes.

**Ask first**

- Any [public contract](#public-contract) change.
- Adding, removing, or upgrading a dependency (runtime deps must pass `npm audit`).
- Editing `CHANGELOG.md` ([keepachangelog](https://keepachangelog.com/en/1.1.0/); version and date headings are added at release time) or `VERSION` / `version_fragment`.

**Never**

- Read, print, or commit `.env*` files (ReportPortal credentials).
- Commit `coverage/`, `*.tgz`, `.codegraph/` data, or `cypress/` run output.
- Put contributor notes in `README.md` (published to npm; use `DEV_GUIDE.md`), or run `npm publish`.
- Branch from or target `master`: `develop` is the working branch, `master` the release branch.
