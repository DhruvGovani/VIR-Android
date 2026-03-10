# VIR Product – Feature list with confidence & requirements

---

## 1. Device registration

| Item | Detail |
|------|--------|
| **Confidence** | **95%** – App code is clear; only backend behavior is unknown. |
| **APIs** | **1** – `registerDevice` |
| **To reach 100%** | Backend returns `error_code`, `error_msg`, and `result` (message to show). No Android code changes. |

---

## 2. Device verification

| Item | Detail |
|------|--------|
| **Confidence** | **95%** – Same as above. |
| **APIs** | **1** – `verifyDevice` |
| **To reach 100%** | Backend returns standard envelope + `result`: `"1"` (success), `"2"` (server error), `"3"` (code in use), `"4"` (failed). No Android changes. |

---

## 3. Login & session

| Item | Detail |
|------|--------|
| **Confidence** | **90%** – Session refresh (104 → re-login → retry) is implemented. |
| **APIs** | **1** – `pushLogin` |
| **To reach 100%** | Backend returns `sessionID` on success; returns `104` when session is invalid so app can re-login and retry. Ensure `apkversion` / `latestVersion` / `isLatest` / `isCritical` are returned where the app expects them (see API doc). No Android changes. |

---

## 4. Master sync (post-login / update flow)

| Item | Detail |
|------|--------|
| **Confidence** | **75%** – Response format is strict; backend must match exactly. |
| **APIs** | **1** – `MasterSyncRollout` |
| **To reach 100%** | Backend must return: `error_code`, `error_msg`, `sessionID`, `latestVersion`, and **`data`** (string = JSON array). Each element in `data`: **`action`** = `"insert"` or `"update"`. **Insert:** `TableName` + column names/values matching app DB (e.g. `Prefix_Master`, `Driver_Master`, etc.). **Update:** `TableName`, `MasterTableUniqueID`, `ColumnName`, `newValue`, `MasterTableUniqueName`. App uses this to update local SQLite per user. Document or reverse‑engineer DB schema for insert payloads. No Android code change if backend matches this. |

---

## 5. Prefix sync (pull & push)

| Item | Detail |
|------|--------|
| **Confidence** | **92%** – Request/response parsing is clear in app. |
| **APIs** | **2** – `pullPrefixDetail`, `pushPrefixDetail` |
| **To reach 100%** | Backend implements request/response as in API doc. No Android changes. |

---

## 6. Driver management (pull, add single, sync bulk)

| Item | Detail |
|------|--------|
| **Confidence** | **88%** – Pull and add single are clear; bulk sync response must include `service_status`, `response_status`, `data[]` with `driverID`, `serverID`, `driverName`. |
| **APIs** | **2** – `pullDriverDetail`, `addDriver` (used for both single add and bulk sync) |
| **To reach 100%** | For bulk sync after login, `addDriver` response must have `service_status`, `response_status` (booleans), and `data` array with `driverID`, `serverID`, `driverName` so `SyncDriverService.parseJSON` can update local driver IDs. No Android changes. |

---

## 7. Facility pull

| Item | Detail |
|------|--------|
| **Confidence** | **92%** – Parsing is clear. |
| **APIs** | **1** – `pullFacilityDetail` |
| **To reach 100%** | Backend returns `data[]` with `ID`, `Facility`, `Address`, `DateTime`. No Android changes. |

---

## 8. Gatekeeper: pull jobs & push gatekeeper data

| Item | Detail |
|------|--------|
| **Confidence** | **70%** – Pull is clear; push is built in decompiled/broken code (`PushGateKeeperDataService.doInBackground`). |
| **APIs** | **2** – `pullEstimatorJob`, `pushGateKeeperData` |
| **To reach 100%** | (1) Backend: implement request/response per API doc (including full gatekeeper payload from `GateKeeperService.generateJSON`). (2) **Android:** Revisit `PushGateKeeperDataService.doInBackground` (decompiled); fix any missing branches, error handling, or response parsing so success/failure and retries work. Optionally add `pushGatekeeperImage` if gatekeeper image upload is required. |

---

## 9. Start estimation (gatekeeper → estimator)

| Item | Detail |
|------|--------|
| **Confidence** | **90%** – StartEstimation and response handling are readable; typo `stauts` is in app. |
| **APIs** | **1** – `startEstimation` |
| **To reach 100%** | Backend returns `stauts` (not `status`): `"1"` success, `"2"` already started (with `message`), `"-1"` error (with `message`). No Android change needed. |

---

## 10. Get rate / pull amount

| Item | Detail |
|------|--------|
| **Confidence** | **90%** – Request/response are in non-decompiled code. |
| **APIs** | **1** – `pullAmount` |
| **To reach 100%** | Backend returns `data[]` with `labourCost`, `repairTime`, `materialCost`, `rowCost`, `estimateID`. No Android changes. |

---

## 11. Account details (e.g. for print/email)

| Item | Detail |
|------|--------|
| **Confidence** | **60%** – `parseAccountDetailsJSON` is decompiled; exact response shape is uncertain. |
| **APIs** | **1** – `pullAccountDetail` |
| **To reach 100%** | (1) Backend: either reverse‑engineer from usage of `AccountModel` (setters used after parse) or align with original server response. (2) **Android:** If parse fails or model is incomplete, fix `EstimatorService.parseAccountDetailsJSON` (reimplement from `AccountModel` fields and usage). |

---

## 12. Estimator: push estimate data + image uploads

| Item | Detail |
|------|--------|
| **Confidence** | **65%** – `generateJSONPushEstimator` is decompiled; response parsing may be partial. |
| **APIs** | **2** – `pushEstimateData`, `multypalImageUpload` (with `jobID`, `estimateID`, `isType=0`) |
| **To reach 100%** | (1) Backend: build `pushEstimateData` to accept a large JSON with `data[]` (estimator survey items); infer keys from string resources `service_add_survey_*` and similar flows; return `data` with `serverID` per line so app can upload images. (2) **Android:** If push or parse fails, reimplement `EstimatorService.generateJSONPushEstimator` and `parseResponse` from DB/models and UI usage. |

---

## 13. Surveyor: job list, push surveyor detail, image uploads

| Item | Detail |
|------|--------|
| **Confidence** | **72%** – Surveyor list and upload flow are clear; push payload is from decompiled `generateJSONPushSurveyor`. |
| **APIs** | **4** – `pullSurveyorJobAllocateList`, `pullSurveyorEachJobList`, `pushSurveyorDetail`, `multypalImageUpload` (`isType=1`) |
| **To reach 100%** | (1) Backend: implement push request (same pattern as estimator) and response `data[]` with at least one object having `edit`/`add`/`delete` booleans for success. (2) **Android:** Only if payload is wrong, reimplement `EstimatorService.generateJSONPushSurveyor` from surveyor-specific fields. |

---

## 14. Mechanic: job list, push mechanic detail, image uploads

| Item | Detail |
|------|--------|
| **Confidence** | **72%** – Same as surveyor; push from decompiled `generateJSONPushMechanic`. |
| **APIs** | **4** – `pullMechanicJobAllocateList`, `pullMechanicEachJobList`, `pushMechanicDetail`, `multypalImageUpload` (`isType=2`) |
| **To reach 100%** | Same as Surveyor: backend response `data[0].edit/add/delete`; Android reimplement `generateJSONPushMechanic` only if needed. |

---

## 15. Driver image upload (add driver / sync)

| Item | Detail |
|------|--------|
| **Confidence** | **88%** – `WebService.uploadFile` with `Driver_ServerID` is clear. |
| **APIs** | **1** – `multypalImageUpload` (multipart: `file` + `Driver_ServerID`; no `jobID`/`estimateID`/`isType`) |
| **To reach 100%** | Backend accepts multipart with `file` and `Driver_ServerID`. Return a sensible success response. No Android changes. |

---

## 16. Barcode scan for driver (add driver)

| Item | Detail |
|------|--------|
| **Confidence** | **40%** – Scanner is currently disabled in the app. |
| **APIs** | **0** – Barcode is entered or scanned on device; no extra API. |
| **To reach 100%** | **Android only:** (1) Re-enable ZXing: add ZXing dependency and `CaptureActivity` (or equivalent) back to manifest and intent filters. (2) In `AddDriverDetails`, replace the “Barcode scanner is disabled” Toast with a call to start the scanner and use the result to fill the barcode field. (3) Ensure camera/storage permissions if needed. Backend unchanged. |

---

## 17. Offline / local-only behavior

| Item | Detail |
|------|--------|
| **Confidence** | **N/A** – Depends on how much the app is used without network. |
| **APIs** | **0** – Local DB and UI only. |
| **To reach 100%** | App already uses SQLite; no extra APIs. Optional: improve offline UX (queuing, conflict handling, clear “offline” indicators) if you want robust offline support. |

---

# Summary table


## Updated summary table (with **dev hours**)

| # | Feature | APIs | Confidence | Main dependency for 100% | hours |
|---|---------|------|------------|---------------------------|-----------------------|
| 1 | Device registration | 1 | 95% | Backend response format | **2–4** |
| 2 | Device verification | 1 | 95% | Backend result codes | **2–4** |
| 3 | Login & session | 1 | 90% | Session + version fields | **6–12** |
| 4 | Master sync | 1 | 75% | Backend `data` format (insert/update) + DB mapping | **24–60** |
| 5 | Prefix sync | 2 | 92% | None | **8–16** |
| 6 | Driver management | 2 | 88% | Bulk sync response shape | **12–24** |
| 7 | Facility pull | 1 | 92% | None | **6–10** |
| 8 | Gatekeeper jobs + push | 2 | 70% | Fix decompiled `PushGateKeeperDataService` + backend acceptance | **24–50** |
| 9 | Start estimation | 1 | 90% | Backend `stauts` + message | **6–12** |
| 10 | Get rate / pull amount | 1 | 90% | None | **12–24** |
| 11 | Account details | 1 | 60% | Backend payload + fix `parseAccountDetailsJSON` if needed | **16–40** |
| 12 | Estimator push + images | 2 | 65% | Backend payload + fix `generateJSONPushEstimator/parseResponse` if needed | **40–90** |
| 13 | Surveyor flow | 4 | 72% | Backend payload + `generateJSONPushSurveyor` if needed | **32–70** |
| 14 | Mechanic flow | 4 | 72% | Backend payload + `generateJSONPushMechanic` if needed | **32–70** |
| 15 | Driver image upload | 1 | 88% | None | **6–12** |
| 16 | Barcode scan (driver) | 0 | 40% | Android: restore ZXing + manifest wiring + permissions | **10–24** |
| 17 | Offline / local-only | 0 | N/A | Optional UX improvements only | **0–40** |

**Total APIs to implement for full feature set:** **22** (excluding optional `pushGatekeeperImage` / `pushActionStatusDetail`).

**Android-side work for 100%:**  
- Fix/reimplement decompiled logic: **Master sync consumption** (if backend format is fixed, no change), **PushGateKeeperDataService**, **EstimatorService** (push estimators/surveyors/mechanics, parseResponse, parseAccountDetailsJSON) only where behavior is wrong or crashes.  
- **Barcode:** Re-enable scanner (ZXing + manifest + AddDriverDetails) and permissions.

## Summary of hours with Full UI reskin:

| # | Feature | APIs | Confidence | Main dependency for 100% | hours | Full UI reskin (hrs) |
|---|---------|------|------------|---------------------------|-----------------------|----------------------|
| 1 | Device registration | 1 | 95% | Backend response format | 2–4 | **4** |
| 2 | Device verification | 1 | 95% | Backend result codes | 2–4 | **4** |
| 3 | Login & session | 1 | 90% | Session + version fields | 6–12 | **10** |
| 4 | Master sync | 1 | 75% | Backend `data` format (insert/update) + DB mapping | 24–60 | **20** |
| 5 | Prefix sync | 2 | 92% | None | 8–16 | **10** |
| 6 | Driver management | 2 | 88% | Bulk sync response shape | 12–24 | **20** |
| 7 | Facility pull | 1 | 92% | None | 6–10 | **10** |
| 8 | Gatekeeper jobs + push | 2 | 70% | Fix decompiled PushGateKeeperDataService + backend acceptance | 24–50 | **40** |
| 9 | Start estimation | 1 | 90% | Backend `stauts` + message | 6–12 | **16** |
| 10 | Get rate / pull amount | 1 | 90% | None | 12–24 | **20** |
| 11 | Account details | 1 | 60% | Backend payload + fix parse if needed | 16–40 | **20** |
| 12 | Estimator push + images | 2 | 65% | Backend payload + fix generateJSONPushEstimator/parseResponse if needed | 40–90 | **45** |
| 13 | Surveyor flow | 4 | 72% | Backend payload + generateJSONPushSurveyor if needed | 32–70 | **45** |
| 14 | Mechanic flow | 4 | 72% | Backend payload + generateJSONPushMechanic if needed | 32–70 | **45** |
| 15 | Driver image upload | 1 | 88% | None | 6–12 | **8** |
| 16 | Barcode scan (driver) | 0 | 40% | Android: restore ZXing + wiring + permissions | 10–24 | **12** |
| 17 | Offline / local-only | 0 | N/A | Optional UX improvements only | 0–40 | **24** |

**Total Full UI reskin (sum of column): 391 hours.**

---

## Project hours summary

| Category | Description | Total hours |
|----------|-------------|-------------|
| **Total hours of mobile (without reskin / revamp)** | Feature implementation, API integration, bug fixes, decompiled-code fixes, and testing for all 17 features. Sum of the column using midpoints of the ranges. This total may varry| **398** |
| **Total hours of mobile (with reskin / revamp)** | Above mobile work + full UI reskin/revamp (layouts, styles, drawables, flows, QA). Sum of midpoints (This total may varry) + “Full UI reskin” column.  | **789** |
| **Total hours of backend development and hosting** | Design and implement all APIs (auth, session, MasterSync payload, 22 endpoints), DB, business logic, tests; plus hosting setup (servers/containers, SSL, envs, deployment, basic monitoring). | **380** |
| **Total hours of other work to get the app running in the emulator** | Work already done: Gradle/build fixes, dependency exclusions, R/BuildConfig handling, iterator/cast and missing-return fixes, cursor init, SharedPreferences MODE fix, log directory creation, ZXing removal/stub, manifest and resource fixes so the app builds and runs in the emulator. | **40** |
| **Total hours of chore work to get the app on the app store** | Play Store readiness: targetSdk and compileSdk update and related fixes, HTTPS/cleartext and Network Security Config, IMEI/READ_PHONE_STATE removal or compliance, storage/runtime permissions cleanup, Privacy Policy and Data Safety form, signing and release build, store listing (text, graphics), device testing. | **44** |

---

### Hours roll-up

| Aggregate | Hours |
|-----------|--------|
| **Mobile only (no reskin)** | 398 |
| **Mobile + reskin** | 789 |
| **Backend + hosting** | 380 |
| **Already done (emulator-ready)** | 40 |
| **Store readiness (chore)** | 44 |
| **Grand total (mobile with reskin + backend + hosting + store)** | **1,213** |
| **Grand total (mobile without reskin + backend + hosting + store)** | **822** |
