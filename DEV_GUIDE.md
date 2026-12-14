# Dev Guide

Internal notes for contributors. This content is intentionally kept out of
README.md, which is published to package registries.

## Architecture

### Processes

```text
plugin process (setupNodeEvents)            reporter process (Cypress Node)           worker (child_process.fork)
registerReportPortalPlugin(on, config)      CypressReporter (Mocha reporter)           lib/worker.js
  connectIPCClient(config) ───── node-ipc ──▶ startIPCServer listeners                   new Reporter(config) → RPClient
  on('task', { rp_Log, rp_setStatus, … })     IPC_EVENTS.* → worker.send(reporterEvents.*) ─▶ reporter.sendLog…, setStatus…
  on('after:screenshot') → SCREENSHOT         Mocha EVENT_* → worker.send(EVENT_*, info) ───▶ reporter.suiteStart, testEnd…
                                                                                       EVENT_RUN_END → runEnd → process.exit
```

Cypress builds a new `CypressReporter` per spec. The worker is forked on the first spec, and again per spec only when `autoMerge` is off or `parallel` is on; static fields keep the worker and launch counters between specs.

### Event flow

| Mocha / IPC event                            | Worker → `Reporter` method                                      | ReportPortal effect                                                          |
| -------------------------------------------- | --------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `reporterEvents.INIT` / `FULL_CONFIG`        | `new Reporter(config)` / `saveFullConfig`                       | create `RPClient`; keep the full Cypress config (video, spec count)          |
| `EVENT_RUN_BEGIN`                            | `runStart`                                                      | `startLaunch`; merge lock file when `isLaunchMergeRequired`                  |
| `EVENT_SUITE_BEGIN`                          | `suiteStart`                                                    | `startTestItem(SUITE)` under `testItemIds.get(parentId)`                     |
| `EVENT_HOOK_BEGIN` / `END` (`reportHooks`)   | `hookStart` / `hookEnd`                                         | hook items; a failing hook also ends its test as FAILED                      |
| `EVENT_TEST_BEGIN`                           | `testStart`                                                     | `startTestItem(STEP)`                                                        |
| `EVENT_TEST_END` / `EVENT_TEST_PENDING`      | `testEnd` / `testPending`                                       | error log on failure; `finishTestItem` with status + stored API data         |
| `EVENT_SUITE_END`                            | `suiteEnd`                                                      | `finishTestItem`; root suite of a spec may upload the video first            |
| IPC `LOG`, `ADD_ATTRIBUTES`, `SET_STATUS`, … | `sendLogToCurrentItem`, `addAttributes`, `setTestItemStatus`, … | log to the current test / cucumber step, or store for the finish             |
| IPC `SCREENSHOT`                             | `sendScreenshot`                                                | log with the screenshot file                                                 |
| IPC `CUCUMBER_STEP_START` / `END`            | `cucumberStepStart` / `cucumberStepEnd`                         | nested STEP items for cucumber-preprocessor steps                            |
| `EVENT_RUN_END` (last spec)                  | `runEnd`                                                        | wait for items + `videoPromises`; `finishLaunch`; merge launches if required |

### Item tree

```text
Launch  "launch name"                       one per run (autoMerge) or per spec
└─ Suite "spec root describe"               SUITE; video attached here when uploadVideo
   └─ Suite "nested describe"               SUITE
      ├─ Step "does a thing"                STEP; screenshots and cy.* logs
      │  └─ Step "Given …"                  cucumber-preprocessor step (via cy.cucumberStepStart)
      └─ "before each" hook                 only with reportHooks
```

### Patterns in the code

- **Serialize, then forward.** `lib/utils/objectCreators.js` (`getSuiteStartInfo`, `getTestInfo`, `getHookInfo`, …) turns Mocha objects into plain data before `worker.send`; the worker never sees Mocha objects.
- **Ids, not objects.** `Reporter.testItemIds` maps Mocha ids to `tempId`s; `suitesStackTempInfo` tracks the open suites.
- **Store, apply at finish.** Attributes, description, testCaseId and status from `cy.*` are kept in the current-test finish params and applied in `testEnd`.
- **Spec counting.** `getTotalSpecs` (`lib/utils/specCountCalculation.js`) decides when the last spec ends for `autoMerge`.
- **Files.** `index.js`, `lib/cypressReporter.js`, `lib/worker.js`, `lib/reporter.js`, `lib/plugin/index.js` + `ipcClient.js`, `lib/ipcServer.js`, `lib/ipcEvents.js`, `lib/commands/reportPortalCommands.js` (+ `.d.ts`), `lib/utils/` (`objectCreators.js`, `attachments.js`, `specCountCalculation.js`, `common.js`), `lib/mergeLaunches.js` + `mergeLaunchesUtils.js`, `lib/constants.js`, `lib/testStatuses.js`.

### Where to look

| Symptom                           | Look here first                                                                                     |
| --------------------------------- | --------------------------------------------------------------------------------------------------- |
| Items missing or out of order     | `lib/reporter.js` (`testItemIds`, `suitesStackTempInfo`), `worker.js` switch                        |
| `cy.*` log / attribute not in RP  | the chain: `plugin/index.js` task → `cypressReporter.js` IPC listener → `worker.js` → `reporter.js` |
| Screenshot not attached           | `plugin/index.js` `after:screenshot`, `sendScreenshot`, `utils/attachments.js`                      |
| Video not attached                | `suiteEnd` → `finishSuiteWithVideo` / `sendVideo`, `video: true`, ffmpeg deps                       |
| Several launches instead of one   | `autoMerge`, `getTotalSpecs`, `shouldStopLaunch`; `parallel` → `mergeLaunches.js`                   |
| Cucumber preprocessor steps wrong | `cucumberStepStart` / `cucumberStepEnd`, `cucumberKeywordMap`                                       |
| IPC connect retries forever       | `ipcServer.js`, `retryIpcInterval`, `debugIpc`                                                      |
| `npm test` hangs                  | IPC server or worker still running (`--detectOpenHandles`)                                          |

## Code knowledge graph

This repo carries a local **code knowledge graph** ([colbymchenry/codegraph](https://github.com/colbymchenry/codegraph))
that the ReportPortal AI agents (and your own tooling) use to resolve symbols and
references without scanning raw files.

```bash
npm run codegraph             # build it the first time, fast incremental sync after
npm run codegraph -- --force  # rebuild from scratch
```

The graph lives in `.codegraph/codegraph.db` — it is **gitignored and local to your
machine** (only `.codegraph/.gitignore` is committed). It is a pure derivative of the
source, so regenerate it any time. The engine is fetched on demand via `npx`, so there
is no added project dependency.
