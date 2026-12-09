# ST Mobile — Reliability and maintainability plan

Baseline reviewed: dev @ 2483d7b6c541c649b5676377295e840ae568f99a (2026-12-09).
Status: planning; static review, not a full build/device/security audit.

## Constraints
- Work directly on dev; no new branches, no changes to main.
- Small sequential commits, with regression tests alongside behavioral fixes.
- Defer SillyTavern authentication defaults, credentials and storage. Preserve existing authentication behavior.
- Preserve full/slim APK support, existing user data, upstream compatibility, and current UI behavior unless a defect requires change.
- Prefer small, testable boundaries over a wholesale rewrite or interfaces for their own sake.
- No release until CI and physical ARM64 validation are complete.

## Findings
P0 = potential user data loss or corruption; P1 = reliability/security; P2 = maintainability/quality.
"Confirmed" means the source contains the condition, not that a device reproduction has been performed.

| ID | Priority | Evidence | Finding |
|---|---|---|---|
| F01 | P0 | MainActivity.kt:270-280 | Confirmed: install ignores timeout waiting for STOPPED; restore checks it. |
| F02 | P0 | BackupManager.kt:433-491, 522-620 | Confirmed: recovery deletes rollback when data is nonempty, even if interrupted copy was incomplete; config and data lack a durable joint transaction marker. |
| F03 | P0 | PayloadManager.kt:234-291, 505-540 | Risk: st_old may be discarded before interrupted promotion is recovered; cleanup precedes config/link/stamp finalization. |
| F04 | P1 | StApplication.kt:60-62, MainActivity.kt:260-405 | Risk: asynchronous startup recovery, install, restore and server start lack a shared operation gate; cancellation clears UI busy state before worker cleanup. |
| F05 | P1 | NodeController.kt:197-240, 368-435; ForegroundService.kt:107-210 | Confirmed race windows: cancellation reset inside queued start, direct forceStop, old supervisor publishing state/callback after replacement, restart/service cleanup ownership. |
| F06 | P1 | ServerReadinessPoller.kt; PortResolver.kt | Confirmed weak readiness contract: any HTTP 200-499 accepted; port reservation is not retained until bind. |
| F07 | P1 | StWebView.kt:207-288; GenerationJavascriptBridge.kt; AppConfig.kt | Confirmed: host-only loopback navigation and frame-unrestricted native bridge; Safe Browsing disabled by default. Bridge has limited generation callbacks. |
| F08 | P1 | generation_hook.cjs; GenerationTracker.kt; GenerationIpcServer.kt; BackgroundTimeoutManager.kt | Risk: request close can precede response completion; IPC reconnection queues edges rather than current state; generation callbacks and cancelled timers may become stale. |
| F09 | P1 | StUserSettings.kt:254-285; SettingsScreen.kt:66-95 | Confirmed unsafe malformed-JSON fallback; risk of overwriting concurrent upstream settings with a remembered full document. |
| F10 | P1 | BackupManager.kt:623-651, exportToFile; PayloadManager.kt:308-467 | Risk: merge writes directly to destinations, live export consistency, archive resource exhaustion. Existing checksums and traversal protections must be retained. |
| F11 | P2 | DiagnosticsSnapshot.kt:160-220; NodeController.kt:174-180 | Confirmed unchecked diagnostic archive rename; log rotation and sensitive log contents need review. |
| F12 | P2 | SettingsScreen.kt, MainActivity.kt, BackupManager.kt, PayloadManager.kt | Mixed orchestration and presentation/persistence responsibilities; extract only useful seams after correctness work. |
| F13 | P2 | README.md, architecture.md, testing.md, technical-breakdown.md | Documentation drift: test counts/tasks, CI gates, full/slim distribution, overstated coverage and atomicity. |
| F14 | P1 | .github/workflows/build.yml; build.gradle.kts; ci/build_st_bundle.sh | CI changes committed (91d0694, 2483d7b), not yet green. Verify both variants, publish artifact paths, signing, pinning and reproducibility; latest URL vs APK manifest checksum contract needs review. |

All Kotlin paths above are under src/main/java/app/stmobile (except build files and src/main/assets/generation_hook.cjs).

## Ordered implementation
Each checkbox is a logical commit or small series of related commits. Do not mark complete until its acceptance tests are satisfied; if a check cannot run, record that explicitly.

### 0. Baseline verification
- [x] Add JVM tests and lint to workflow (91d0694).
- [x] Trigger dev and PR verification, isolate tag-only publishing permissions (2483d7b).
- [ ] Confirm actual workflow result; fix baseline failures without blanket lint/test suppression. Verify artifact download layout in publishing, signing policy and release-only write permissions.
- [ ] Record baseline test results, build outputs and existing failures for both variants.

### 1. Lifecycle and operation ownership
- [ ] Make start/stop/restart/cancellation/process exit a serialized lifecycle with session identities; do not reset cancellation on queued start. Route force-stop safely; stale exit callbacks cannot affect new sessions. Distinguish process alive from server ready.
- [ ] Coordinate foreground service restart, destruction, generation cleanup and state transitions. Test rapid start/stop, stop during readiness, repeated starts, stale exit, restart followed by stop, startup exception and failed termination.
- [ ] Introduce a narrow operation gate for startup recovery, install/update, restore, and server start. Require confirmed process termination before mutation; retain busy state until cancellation cleanup finishes; reject competing mutations; define export consistency.
- [ ] Test timeout/no mutation, concurrent commands, startup recovery barrier and cancelled install followed by retry.

### 2. Data integrity
- [ ] Make clean backup restore crash-recoverable with durable transaction phases, paired data/config rollback and explicit handling of previously absent targets. Do not delete ambiguous recovery evidence. Test failures at each transition and repeated recovery.
- [ ] Stage merge writes or use an explicit recovery strategy so interrupted merge cannot truncate existing files. Validate archive paths, sizes, limits, disk space, symlink handling and encrypted/legacy formats; preserve user data.
- [ ] Recover interrupted payload promotion before deleting old payload; retain rollback until config/link/version finalization succeeds. Use atomic same-filesystem moves where available, and define fallback behavior. Test fresh install, upgrade, cancellation, interruption and low space.
- [ ] Verify remote checksum requirements, pin payload URL to intended version, handle manifest mismatch and test full/slim/OTA/manual sources. Preserve unmodified upstream bundle policy.

### 3. Runtime and WebView security
- [ ] Establish instance-bound readiness contract (e.g. per-launch nonce via preload hook or authenticated IPC readiness) and check process/session liveness. Test impostor listener, cancellation and valid auth responses without changing SillyTavern auth.
- [ ] Restrict in-WebView navigation to exact active HTTP origin (scheme, host, port); reject unsafe schemes, stale origins and subframe bridge calls. Prefer an origin-scoped AndroidX WebKit message listener with feature detection and safe fallback. Keep external links, file chooser and state preservation functional.
- [ ] Enable Safe Browsing by default for new installations, respecting explicit existing user settings; test on supported devices. Do not change authentication.
- [ ] Repair generation lifecycle with response completion/abort semantics, session-scoped IPC state reconciliation, bounded queues and stale timer protection. Test streaming, concurrent requests, disconnect/reconnect, vector work, background/foreground and stop/restart.

### 4. Settings and diagnostics
- [ ] Reject malformed user settings without overwriting original; merge intended changes into latest on-disk document, preserve unknown keys, handle concurrent upstream updates and report save failures. Keep disk I/O off the UI thread where appropriate.
- [ ] Make diagnostic archive publication checked and atomic, preserve previous archive on failure, bound diagnostic reads and assess redaction/privacy for logs. Review rotation limits and document sharing risks.

### 5. Maintainability and docs
- [ ] Extract process launch spec construction and lifecycle reducer/test seams if not already separated in phase 1.
- [ ] Split archive planning, safe filesystem helpers and transaction logic only where responsibilities genuinely differ. Preserve existing test seams.
- [ ] Simplify SettingsScreen state/persistence and duplicated control wiring; review remaining UI, models, native and resource code for dead code and accessibility without redesign.
- [ ] Reconcile README, package docs, architecture and testing guide with actual code and verified tasks/results. Replace unsupported claims with explicit guarantees and limitations.

## Release admission checklist
- [ ] Full/slim JVM tests and lint green in GitHub Actions; APK artifact checks green.
- [ ] ARM64 physical device: fresh install (both flavors), start/stop/restart and rapid commands, WebView navigation/rotation, generation while backgrounded, timeout, notification/wake lock, recovery from process death.
- [ ] Test backup export/import (encrypted and plain), clean and merge, interruption recovery, payload update/repair/cancellation; verify user data and settings are preserved.
- [ ] Confirm remote payload integrity and correct release signing/artifact paths, and no auth behavior changes.
- [ ] Review diff and commit history on dev; owner approval before any merge to main.

## Review limits
Static targeted inspection of source, repository inventory, existing test names and build configuration. Not a line-by-line audit of every UI/resource/test file. No APK or device execution performed in this review. CI run 48412710099 was in progress at the verification step when checked. Suspected risks need reproduction or targeted tests before being treated as confirmed runtime failures.
