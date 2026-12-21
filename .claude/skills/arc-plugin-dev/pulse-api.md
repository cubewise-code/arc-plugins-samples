# Pulse API from an Arc plugin

Reference for plugins that read from or write to Pulse through Arc. Every call in the
**Verified** tables was run from a plugin page in Arc 6.1.2810 against Pulse 8.0.1
(November 2026), and is kept runnable in the `pulse-api-sanity-check` plugin
(`requests.json`). Calls marked **from Arc source** were read in Arc's code but not run.

When Pulse or Arc changes, run that plugin first: it tells you which of these still work.

## How Arc reaches Pulse

- Arc's server proxies every request under `/_pulse/` to the Pulse URL in Arc's
  `settings.yml` (`pulseurl`, or the server group's `pulseurloverrides`). See
  `server/pulse.go` (`pulseProxy`) in the Arc source.
- From a plugin, call the proxy with a **relative** URL and `$http`, not `$tm1`:
  `$http.get("_pulse/api/state/after")`. Do not call the Pulse URL directly: the
  browser has no Pulse session on that origin.
- The Pulse session is a cookie set when the user signs in to Pulse **in Arc**.
  Signing in on the Pulse site itself (port 8099) does not give Arc a session.
- Arc caches `GET api/object-locking/locks` answers in its proxy
  (`objectlockingsettings.cachetimeout` in `settings.yml`, default 2s). A lock you
  just made can be missing from a cached answer for that long. A POST or DELETE to
  the locks URL clears the cache.

## Rules for calling Pulse

1. **Find the Pulse server and service of the instance** with Arc's `$pulse` service:
   ```js
   // inject "$pulse"
   $pulse.serviceFromInstance($scope.instance).then(function (service) {
      // service.serverName  e.g. "CWVV"      (the Pulse environment)
      // service.serviceName e.g. "tm1srv01"  (the instance as Pulse names it)
   }, function (error) {
      // error.message says why: no pulseurl, no pulseenvironment for the
      // instance, Pulse disconnected, or the instance not found in Pulse
   });
   ```
   It reads `pulseenvironment` / `pulseinstance` from Arc's settings and matches them
   against `api/state/after`.
2. **Send `x-login-no-prompt: true` and `x-non-interactive: true`** on calls the plugin
   makes by itself. Without them, a 401 makes Arc's interceptor open the Pulse sign-in
   dialog, or sign the user out of Pulse. With them, the 401 comes back to your code.
3. **Check `status` and then `data.Failed`.** Pulse reports many errors as HTTP 200 with
   `{"Success": false, "Failed": true, "Message": "..."}`. Arc's own code checks
   `!success.data.Failed`; do the same. Errors can also be 400 with the same body.
4. **Handle both `.then` callbacks.** With the headers above, a 4xx may resolve or reject
   depending on Arc's interceptor; pass one handler to both and read `response.status`.
5. **Not every answer is JSON.** `api/raw` returns a file as text, `login` returns HTML,
   reports return PDFs. Use a `transformResponse` that parses JSON only when the text
   starts with `{` or `[`.
6. **No CSRF token is needed** for the `api/...` writes listed here (locking, Test Hub,
   validation). Only `login` uses one (`GET _pulse/login` with `X-CSRF-Token: Fetch`,
   then send the returned `x-csrf-token`).
7. **Parameter names are not consistent.** Copy them exactly from the tables:
   `servername` vs `server-name`, `service` vs `service-name` vs `serviceName`,
   `start`/`end` vs `dayfrom`/`dayto`. A wrong name usually gives 200 with
   `Failed: true` or an empty result, not a 400.
8. **Dates** are `yyyy-MM-dd` unless noted. `state/nearest` takes Unix milliseconds.
9. **Signed in or not:** `isLoggedIn()` is `$pulse.isLoggedIn()`. To ask the user to sign
   in, call `$pulse.loginRequired()`. It does nothing when Pulse is *disconnected* in Arc
   (the user pressed Cancel in Arc's Pulse sign-in dialog), so reconnect first:
   ```js
   if ($rootScope.uiPrefs.pulseDisconnected) { $pulse.setConnectedStatus(); }
   $pulse.loginRequired();
   ```
   Listen for `$scope.$on("pulse-login-change", ...)` to reload once signed in.
   `$dialogs.pulseConnection()` exists in newer Arc source but not in Arc 6.1.

Minimal helper:

```js
var pulseGet = function (url) {
   var done = function (r) { return r || {}; };
   return $http({
      method: "GET",
      url: url,                                   // e.g. "_pulse/api/state/after"
      headers: { "x-login-no-prompt": true, "x-non-interactive": true },
      transformResponse: function (text) {
         if (!_.isString(text) || !/^\s*[\[{]/.test(text)) { return text; }
         try { return JSON.parse(text); } catch (e) { return text; }
      }
   }).then(done, done).then(function (r) {
      if (r.status !== 200) { return $q.reject("Pulse answered " + r.status); }
      if (r.data && r.data.Failed === true) { return $q.reject(r.data.Message || "Pulse reported a failure"); }
      return r.data;
   });
};
```

In the tables, `{server}` is `service.serverName`, `{service}` is `service.serviceName`,
and every URL is relative to `_pulse/`.

## Verified: calls Arc makes

### Connection and sign-in

| Method | URL | Expected | Notes |
|---|---|---|---|
| GET | `login` (header `X-CSRF-Token: Fetch`) | 200 | HTML page; the CSRF token is in the `x-csrf-token` response header |
| GET | `api/system/status/check` | 200 | `version` (e.g. `8.0.1`), `overallStatus`, `storageStatus`. Arc uses `version` for feature checks (`$pulse.getFeatureSupport`) |
| GET | `api/system/account` | 200 | Signed in: `name`, `displayName`, `isAdmin`... Signed out: still 200, without `name` |
| GET | `api/setting/?include-connection-url=true` | 200 | Array of Pulse environments with their `Services` and connection URLs |

### Monitoring and change tracking

| Method | URL | Expected | Notes |
|---|---|---|---|
| GET | `api/state/after` | 200 | Array of `{State: {ServerName, ServiceStates: [{ServiceName, Status...}]}}`. Arc polls it with `logindex-<server>=` / `alertindex-<server>=` params |
| GET | `api/changes/all?max=10` | 200 | Object keyed by server; Arc polls it with `index-<server>=` params |
| GET | `api/changes?service={service}&start=&end=&types=All&servername={server}&max=100` | 200 | **Pulse 8:** `{count, pages, commits: [{id, userName, message, timeStamp, filesInCommit: [{path, changeType}]}]}`. Older Pulse: the array alone. Read both |
| GET | `api/change?service={service}&id={commitId}&servername={server}` | 200 | One commit |
| GET | `api/diff?service={service}&id={commitId}&path={file}&servername={server}` | 200 | `{content, commit}`; `content` has `&quot;` to unescape |
| GET | `api/changesbyauthor?service={service}&author={user}&start=&end=&servername={server}` | 200 | |
| GET | `api/changesbyfile?service={service}&path={file}&start={yyyy-MM-dd}&end={yyyy-MM-dd}&servername={server}` | 200 | `path` is a file Pulse tracks: `<process>.pro`, `<cube>.rux`, `<chore>.cho` (e.g. `}Academy.SaveProgress.pro`). Answer: array of commits `{id, userName, displayName, message, timeStamp, filesInCommit}`. **Send dates**: on Pulse 8.1.0, empty `start`/`end` answered `Failed: ERRUNABLETORETREIVEFILECHANGES` for a file that has history (seen in `code-health-check`, 2026-12-11); a file with no history answers the same. `api/changes` with empty dates also failed there (`Unable to get changes from the repository`) |

`types` for `changes`: `All`, or a comma list such as `Applications` (see Arc's
`change-tracking.js`). Dates for `changes` are `DD-MM-YYYY` on Pulse 7.1.0 only
(see **Feature versions** below).

### Search, process history, validation, locking

| Method | URL | Expected | Notes |
|---|---|---|---|
| GET | `api/search?service={service}&query={text}::pro%2Crux%2Ccho%2Ccubx%2Cdimx%2Cdimd&servername={server}&max=100` | 200 | After `::`, the URL-encoded object types to search |
| GET | `api/processhistory?servername={server}&service={service}&start={yyyy-MM-dd}&end={yyyy-MM-dd}` | 200 | **Always send `start` and `end`** (default: the last 30 days). Without `start`, Pulse (since the 2026-02 date-range check in `ProcessHistoryServlet`) hits a null date and answers `Failed: Unable to load process history`, with no stack trace in `pulse.log`. The same applies to `processeshistory.csv` and `choreshistory.csv`. Arc's `$pulse.getHistoryStats` sends no dates, so Arc's process and chore pages fail on an affected Pulse |
| GET | `api/processhistorysearch?servername={server}&service={service}&dayfrom=&dayto=&timefrom=&timeto=` | 200 | `{maxResults, items: [{name, type, startTime, endTime, runTime, result, calledBy...}]}`. Add `&chore=false&name={process}` or `&chore=true&name={chore}` for one object; the name match ignores case. `result` was `INFO` (success) or `ERROR` on Pulse 8.1.0. A chore's run is `INFO` even when its process's run is `ERROR`. `calledFrom` is the user who started the run, or `R*<chore>` when the scheduler ran the chore; `calledBy` is the process or chore that called it (Pulse 8.1.0, in `data-change-finder`) |
| POST | `api/validation/{server}/process/{process}` | 200 | Body: the process as `GET /Processes('name')` returns it from TM1 (Arc selects `Name,HasSecurityAccess,Parameters,DataSource,Variables,PrologProcedure,MetadataProcedure,DataProcedure,EpilogProcedure,UIData,VariablesUIData`). Add `?v12=true` to also get the category `TM1 v12 Compatibility` (functions v12 does not support). Answer: array of `{category, name, description, remedy, level, items: [{location, startLine, endLine, start, end}]}`; `startLine` counts from 1 like TM1's; `level` seen: 0 (information, remedy `None`), 20, 60, 80; a finding can have an empty `items` |
| POST | `api/validation/{server}/rule/{cube}` | 200 | Body: **the rules text itself**, not JSON (Arc's `getPulseValidationForRule` sends `ruleObj.Rules`). Sent as `{Name, Rules}` or as a JSON-quoted string, Pulse 8.1.0 answered `[]` for every cube; as plain text (`Content-Type: text/plain`) it gave findings. Same answer shape, `location: "Rule"` |
| GET | `api/object-locking/locks?server-name={server}&service-name={service}` | 200 | All locks of the instance |
| GET | `...locks?server-name=&service-name=&object-type=process&object-path={name}` | 200 / 204 / 404 | One object; "not locked" differs by Pulse version |

### Test Hub (Arc Test Centre)

| Method | URL | Expected | Notes |
|---|---|---|---|
| GET | `api/arc/test/category/list?server-name={server}&service-name={service}` | 200 | Array of `{id, label, color, description}` |
| GET | `api/arc/test/unit/list?server-name=&service-name=&page=0&size=10` | 200 | Total in the `arc-test-unit-total` response header |
| GET | `api/arc/test/package/list?...&page=0&size=10` | 200 | Collections; total in `arc-test-package-total` |
| GET | `api/arc/test/result/list?...&page=0&size=10` | 200 | Total in `arc-test-result-total` |
| GET | `api/arc/test/coverage/list?...&page=0&size=10` | 200 | |

List filters (from Arc's `$unit-testing.js`): `filter-text`, `filter-test-category-names`,
`filter-target-objects`, `filter-action-types`, `filter-test-package-ids`,
`filter-test-test-ids`, `order-by`, `order`.

## Verified: writes

| Method | URL | Body | Expected |
|---|---|---|---|
| POST | `api/object-locking/locks?server-name={server}&service-name={service}` | `{serverName, serviceName, TM1ObjectType, TM1ObjectPath, TM1Username}` | 201 |
| DELETE | same URL | `{serverName, serviceName, TM1ObjectType, TM1ObjectPath}` | 200 |
| POST | `api/arc/test/category/create?server-name=&service-name=` | `{id, label, color}` (`id`: a new UUID made by the caller) | 204 |
| GET | `api/arc/test/category/item?server-name=&service-name=&test-category-id={id}` | | 200 |
| PUT | `api/arc/test/category/update?server-name=&service-name=` | `{id, label, color}` | 204, but see below |
| DELETE | `api/arc/test/category/delete?server-name=&service-name=` | `{id, label}` | 204 |

`TM1ObjectType` values are Arc's `$tm1.objectTypes`: `process`, `rule`, `cube`,
`dimension`, `chore`... `DELETE` with a body: `$http({method: "DELETE", url, data, headers: {"Content-Type": "application/json"}})`.

**Test Hub categories: two Pulse 8.0.1 problems.**
- Pulse keeps one folder per category **label**, at
  `C:\Program Files\Pulse for TM1\tests\units\<server>\<service>\<label in lower case>`.
  Deleting a category deletes that folder even if another category has the same label;
  the other category can then not be deleted (`Could not delete folder with name [...]`).
  Give test or temporary categories unique labels.
- `PUT .../category/update` indexes the category twice. After that `item` and `delete`
  fail (`Cursor returned more than one result` in `pulse.log`). Waiting does not help.
  Avoid updating categories from a plugin until this is fixed.

## Verified: Pulse data (Arc does not call these)

What Pulse has collected, mostly stored in its OpenSearch indices. These are the calls
Pulse's own pages and its MCP tools use (see `resources/js/api/*.api.js` inside
`pulse.jar`). There is no call that passes a raw query to OpenSearch, and OpenSearch
(HTTPS on a local port, client certificate required) cannot be reached from a plugin.

| Method | URL | Notes |
|---|---|---|
| GET | `api/system/status` | `storageStatus`: OpenSearch `elasticStatus`, `clusterHealth`, `indices` (name, health, `docs_count`, size), `totalElasticSpace`, `databaseHealth` (H2). **Signed in only**: signed out the block is empty |
| GET | `api/system/state` | Pulse configuration, settings, license |
| GET | `api/system/logs/application` | `{index, lines: [{index, timeStamp, logger, level, message}]}`: Pulse's last 200 lines, **newest first**. `timeStamp` is local time with no zone (`2026-12-10 09:15:26`); `level` has trailing spaces (`"INFO "`). `api/system/logs/monitor` for the monitor log, same shape but with `logger` and `level` **swapped** (`logger: "WARNING"`, `level: "refresh"`): take whichever field is a level word. Verified in `log-explorer` on Pulse 8.1.0 |
| GET | `api/performance/server?server-name={server}&start=&end=` | Memory and CPU by day, alerts |
| GET | `api/performance/instance?server-name={server}&service={service}&start=&end=` | Uptime, thread states, memory and CPU by day |
| GET | `api/state/nearest?servername={server}&date={unix ms}` | Full server state nearest to that time |
| GET | `api/session/runtime?server-name={server}&start=&end=` | Tree `{name, color, children}` |
| GET | `api/session/waittime?server-name={server}&start=&end=` | Same shape |
| GET | `api/cancel/requests?server-name=&start=&end=` | Array; also `api/disconnect/requests`, `api/service/requests` |
| GET | `api/cubestats/{server}/{service}/{cube}?start=0&max=50` | `{hasRuleFile, items}`. **The server is in the path.** Pulse's JS client documents `/{service}/{cube}`, which answers `Failed: An invalid path was used` |
| GET | `api/rulestats/{server}/{service}/{cube}[/{lineNo}]?start=0&max=50` | `{statistics}`. Same path rule |
| GET | `api/processhistory?servername={server}&service={service}&start=&end=` | Process and chore history by day. Always pass `start` and `end` (default: last 30 days); without `start` it fails, see above. Answer (Pulse 8.1.0): one row per object and type, `{name, type: "TM1.Process"|"TM1.Chore", timesRun, errors, result, startTime, lastTimeRun, avgRunTime, minRunTime, maxRunTime, calledBy...}`; `startTime` and `result` are those of the last run. One call gives every run summary of an instance (used by `code-health-check`), without the names that match Pulse's `ExclusionPatterns` setting (`[ProcessHistory]`, default `^\}.*`): a missing process is not proof it never ran |
| GET | `api/processhistorygantt?servername={server}&service={service}&day={yyyy-MM-dd}` | Array of tasks; add `&chore=true` for chores |
| GET | `api/raw?servername={server}&service={service}&file={file}` | **Plain text**: the file as Pulse stores it (e.g. a `.pro`) |
| GET | `api/source/level?servername={server}&service={service}` | `{maxElements, dimensions: [{name, elements, sourceControlLevel...}]}` |
| GET | `api/instance?servername={server}&service={service}` | Documentation: `apps`, `dims`, `lastUpdate`... |
| GET | `api/sessions?server-name={server}&service={service}&start=&end=` | `{sessions, sessionsByDay, namedUsersByDay, totalUniqueUsers...}` |
| GET | `api/system/sessions?start=&end=` | All instances: `{summary, sessions, logSummary, logs}`. **Slow** (about 3.5 s for 30 days) |
| GET | `api/system/session/user?username={user}&start=&end=` | `{sessions, logs}` for one user |
| GET | `api/user?id={user}&servername={server}&start=&end=` | `{userName, services, sessionsByDay, operationsByDay, summary, sessions...}`. `sessionsByDay` counts sessions by login day; `operationsByDay` is the **longest** operation started that day in seconds, not the total (11 of 11 days, Pulse 8.1.0). Both cover every instance |
| GET | `api/websheets?start=&end=` / `api/websheets/open` | Arrays; also `api/workbooks`, `api/workbooks/open`, `api/canvaslogs`, `api/canvaslogs/open` |
| GET | `api/system/alert/list-simple?servername={server}` | `{alerts}`; `api/system/alert` (full) and `api/system/alert/type/list` also exist |
| GET | `api/pulse/alert?servername={server}` | `{repeatInterval, pulseServerAlerts}` |
| GET | `api/systemsummaryreport/?serviceName={service}&servername={server}` | `{reportSettings}` |

Single-item variants (not run): `api/websheet`, `api/canvaslog`
(`servername`, `path`, `start`, `end`); `api/elements/{service}/{dimension}?servername=`;
`api/dashboard[?profileName=]`. CSV downloads exist for most lists (e.g.
`api/sessions/usersessions.csv`, `api/processhistory/processeshistory.csv`).

### Excel workbooks (verified November 2026, Pulse 8.0.1, in `workbook-flow-diagram`)

| Method | URL | Notes |
|---|---|---|
| GET | `api/workbooks?start=&end=` | Every environment's workbooks opened in the period: `[{serverName, path, openCount, lastOpened, lastOpenedBy, sheets, tm1Sheets, logVersion...}]`. Without dates Pulse uses its report window. Any range is accepted through Arc (`start=2000-01-01` lists them all); the 31-day `MaxReportDaySpan` limit applies only to Pulse's MCP tools. It does not say which TM1 instance a workbook reads |
| GET | `api/workbook?servername={server}&path={path}&logVersion={logVersion}&start=&end=` | `{worksheets, usage, openByDay, saveByDay...}`. Each worksheet has `name`, `sheetType` (e.g. `Slice`), `cubeName` and `TM1ServerName`; a sheet Pulse cannot tie to a server has `TM1ServerName: "Unknown"` and no `cubeName`. Pass the list's `logVersion` (2 for current add-ins) |

**`api/workbook` fails when the period holds no opening of the workbook.** It answers 200 with
`{"Failed": true, "Message": "Unable to get excel workbook..."}`, whether the period is one day or
several, although the worksheets themselves do not depend on the dates. Ask for the day the workbook
was last opened (the list's `lastOpened`, first 10 characters) through the day after. "Today only"
works on the day a workbook is opened and breaks the next day.

### Users and licences (verified December 2026, Pulse 8.1.0, in `user-activity`)

| Call | Answer |
|---|---|
| `GET _pulse/report/license?processnow=true&summarize=true&servername={env}&from=YYYY-MM-DD&to=YYYY-MM-DD` | 200, `{usersByMode, sessionByUser[], sessionByService, productSummary...}`. `sessionByUser` lists every user of the environment's TM1 instances, with or without sessions: `userName`, `displayName`, `services[]`, `sessions`, `totalTime`, `isAdmin`, `isReadOnly`, `lastLogin` (only when the user had a session in the range). Note: `report/`, not `api/`. Its `lastLogin` was an hour later than the same login in `api/sessions` and `api/user` (Pulse 8.1, Central European Time): prefer the session calls for times. |
| `GET _pulse/api/sessions?...&start=&end=` over several years | 200, as `api/sessions` above; the per-user `lastLogInTime` gives a user's last login before the period. `namedUsersByDay` has one entry per day of the range. Open sessions do not seem to be counted. |
| `GET _pulse/api/user?id={user}&servername={env}&start=&end=` | `sessions[].logInTime` per session: what a weekday x hour view of logins needs. There is no per-session list for all users (`api/sessions/usersessions.csv` is one line per user). |

#### Licence report response (verified December 2026, Pulse 8.1.0, in `license-optimization`)

`GET _pulse/report/license?processnow=true&summarize=true&servername={env}&from=&to=` answers for one
environment. The user lists hold **every active user of the environment's TM1 instances**, whether or not
they signed in during the period (101 rows on a test environment where 35 signed in).

| Field | Type | Meaning |
|---|---|---|
| `usersByMode` | object | Counts. `adminTotal`, `writeTotal`, `readOnlyTotal`, `total`: users with that licence. `adminActual`, `writeActual`, `readOnlyActual`, `totalActual`: those with a session in the period. `<mode>Heavy` / `Medium` / `Light` / `None` (mode `admin`, `write`, `readOnly`, `total`): by amount of use |
| `sessionByUser[]` | array | One row per user (the strongest licence over the environment's instances): `serverName`, `serviceName` (first instance), `services[]`, `adminServices[]`, `writeServices[]`, `readOnlyServices[]`, `userName`, `displayName`, `sessions`, `totalTime` (minutes), `timePerSession`, `isAdmin`, `isReadOnly`, `isTM1Web`, `context`, `product`, `products[]`, `lastLogin` |
| `sessionByService` | object | Instance name → rows as in `sessionByUser`, without the service lists |
| `productSummary[]` | array | By client product (`NA` = not identified, `NONE` = no session): `product`, `serverName`, `sessions`, `totalTime`, `lastLogin`, `userNames[]`, `serviceNames[]`, `displayNames[]` |
| `productSummaryByService` | object | Instance name → rows as in `productSummary` |
| `productSummaryByServiceByUser` | object | `<context>_<instance>_<user>` → one user's use of one product on one instance: `serverName`, `serviceName`, `userName`, `displayName`, `sessions`, `totalTime`, `isAdmin`, `isReadOnly`, `isTM1Web`, `context`, `product`, `lastLogin` |

- Licence of a row: `isAdmin` → Administrator, else `isReadOnly` → Read, else Write.
- `lastLogin` (`2026-12-18T05:25:43.820-0500`) is the last sign-in Pulse knows, **also before the
  period**; it is missing when the user never signed in (42 of 101 rows had one).
- `userName` can be a CAM id (`camid("cubewise:u:b25ce...")`), with the readable name in `displayName`
  (`CUBEWISE/Paul PL. Lim`, namespace first). The same person in two environments is two rows, one per
  report: match them on the name without domain or namespace.
- Without `summarize`, the answer is `concurrentUsersByDate[]` and `namedUsersByDate[]`
  (`serverName`, `serviceName`, `logDate`, `users`) and `sessions[]` (one row per user, without the
  service lists).

**Sending email.** Pulse has no call that sends an email of the caller's choosing: `api/config?to=`
sends only Pulse's fixed test email. To send from a plugin, open the user's email app with a
`mailto:` link (keep it under about 1,900 characters; put a longer body on the clipboard), as
`license-optimization` does.

## In the sanity check, not described above

These are in `pulse-api-sanity-check/requests.json`; run that plugin to see whether they
pass on your Pulse. Answer shapes are as the plugins that use them read them.

| Method | URL | Used by | Notes |
|---|---|---|---|
| GET | `api/system/server` | `tm1-fitness-score`, `tm1-weather-forecast` (pickers) | Every environment: `[{serverName, active, deleted, services: [{serviceName, TM1ServerName, active, deleted}]}]`. Drop `deleted` entries |
| GET | `api/system/alert?servername={server}` | `tm1-fitness-score` | Full alert definitions with email groups. `api/system/alert/list?servername=` gives `{alerts, alertTypes, emailGroups}` |
| GET | `api/processhistorysearch?servername=&service=&dayfrom=&dayto=&timefrom=&timeto=&chore=false` | `tm1-weather-forecast` | `chore` with **no** `name`: every process run (`chore=true`: every chore run). `{items}` or an array. A run started by the scheduler has `calledFrom` and `calledBy` = `System Thread`; one started by hand has the user's name (Pulse 8.1.0, TM1 v11, in `user-activity`). `service=$all$` answers 200 with no items: call once per service |
| GET | `relationship/{server}/{service}/{cube}` | `workbook-flow-diagram` | **Not under `api/`.** `[{id, name, type, edges: [{id, name, type}]}]`: the objects Pulse documented as linked to the cube |
| GET | `api/system/instance?servername={server}` | | Instance monitoring settings (user and wait limits, V12, cloud) |
| GET | `api/system/mcp` | | Pulse's MCP endpoint and tool categories |
| GET | `api/changes/history?servername=&service=&start=&end=` | | Paged change history `{count, pages, commits}` |
| GET | `api/repository?servername=&service=` | | Every file in the source repository with path, size, type and latest commit |
| GET | `api/workspace/version?servername={server}` | | Workspace environments only (Pulse 8.0.20261120 and later); other environments answer `Failed: ... is not a Workspace environment` |
| GET | `api/workspace/book/list?servername={server}` | `workspace-books` | `{books: [{assetId, ...}], lastRun, lastDocumented}` |
| GET | `api/workspace/book/detail?servername={server}&id={assetId}` | `workspace-books` | `{sheets, widgets, ...}` for one book |

The first four were added on 2026-12-10 after a check of the plugins' Pulse calls and had
not been run yet; move them to the **Verified** tables once the sanity check passes them.

## From Arc source, not run

| Method | URL | Used by in Arc | Why not run |
|---|---|---|---|
| POST | `login` with `Authorization` or `x-authorization` and `X-CSRF-Token` | `$pulse.loginWithStoredCredentials` | Changes the session. `x-authorization` is Arc-encrypted; the proxy decrypts it |
| POST | `login?logout=true` with `X-CSRF-Token` | `$pulse.logout` | Signs the user out |
| POST | `arclog?servername={server}` | `$pulse` change logging (`pulsetracking: true`) | Writes a tracked change; Arc adds an `id` hash in the proxy |
| POST | `api/package/create/start-items?server-name=&service-name=` | Migration | Body `{items: [{name, type}]...}`; creates a package |
| GET | `api/package/create/save?id={id}` | Migration | Polled: 202 while running |
| POST | `api/package/rollback?servername={server}` | Change diff, roll back | Creates a package |
| POST | `report/technical.pdf`, `report/validation.pdf?servername=` | Instance page reports | Form-encoded body Arc builds; answer is a PDF (`responseType: "arraybuffer"`) |
| POST | `report/diagram/generate?servername=&servicename=` | Flow diagram | Same |
| POST/PUT/DELETE | `api/arc/test/unit/{create,update,delete}`, `api/arc/test/package/...`, `api/arc/test/result/create`, `api/arc/test/coverage/{create,delete}` | Test Centre | Same shape as categories; `unit` calls also take `test-category-id=` |
| GET | `api/arc/test/{unit,package,result}/item?...&test-{unit,package,result}-id={id}` | Test Centre | Needs an existing id |
| WS | `notifications/connect` | Notifications | Websocket |

## Feature versions Arc checks

From `$pulse.js` (`getFeatureSupport`), against `api/system/status/check` `version`:

| Feature | Pulse version |
|---|---|
| Chore / Process History | 6.0.0.20201214 |
| Code Validation, Migration | 6.2.1.20230414 |
| Test Hub | 6.3.1.20231115 |
| Flow Diagram | 6.4.0.20240528 |
| Change Tracking API Update | 7.1.0.20250909, **exactly** (`==`): on that version `api/changes` takes `start`/`end` as `DD-MM-YYYY`; on every other version `yyyy-MM-dd` |
| TM1 Object Locking | 7.2.0.20251113 |

Use `$pulse.getFeatureSupport("Test Hub")` (resolves `{versionIncompatible, versionMessage}`)
before calling a feature that an older Pulse may not have.
