# YutaGameBoostX
Android Gaming Performance Configuration &amp; Graphics Texture Configuration
# Yuta Game BoostX V2.1 - changelog (versionCode 65)

## Update: Texture Engine (No Root) compatibility warning, no more lock or flash abort
- The Texture Engine section is no longer locked or disabled by device compatibility. Everyone can open and view it.
- New warning dialog on every entry (Android 14+ intended, 12-13 not officially supported, no guarantee on 14+, risks, use at your own risk). Cancel leaves the section; I Understand / Continue enters it. Nothing is applied automatically. Starting Apply from Home shows the same warning first.
- The compatibility result is now a "Compatibility check" notice (and a SKIPPED line in the Apply log). Apply continues after the user's confirmation; every step is still verified by read-back and rolled back on failure. No device or system restriction is bypassed.
- customize.sh is a clean flash: no abort, no warnings and no SUPPORTED / NOT SUPPORTED messages. It only detects and prints the manager and the Android version (release and SDK).
- Wording updated in Settings (Compatibility notice), About and Yuta Bot. Cache-busting versions bumped so the WebView loads the new files.

## Critical bug fixes
- **Backup path mismatch**: the WebUI wrote /data/local/tmp/nexora/state.json while uninstall.sh read /data/local/tmp/YutaGameBoostX/state.json, so uninstall never found the backup. Both now use /data/local/tmp/YutaGameBoostX through one engine. V2 backups are migrated.
- **Uninstall left changes behind**: refresh rate, animation scale, Do Not Disturb, Battery Saver, FPS overlays, battery whitelist, fixed performance mode and games applied without a saved profile were never restored. All are recorded and restored now.
- **Uninstall at boot**: restore ran before Android services were up. It now waits for boot completion in the background and keeps the backup on failure.
- **Missing video assets / dead code**: removed initVideo, initHomeVideo, initHomeBanner and elements #vid, #homeVid, #vprog (pointed at a nonexistent assets/vid.mp4). Home video now pauses when you leave Home (two controllers used to fight and keep it playing); extra.js removed.
- **"CODM no-root texture" card did nothing**: no handlers existed. LIGHT / BLOCKY / MAX and APPLY + LAUNCH are now wired (Garena, global, CN, VN packages).
- **ORIGINAL preset applied LOD 1**: it now restores the original texture settings.
- **Duplicate execution**: only Apply had a guard. Every action now goes through one busy guard with disabled buttons and a spinner.
- **Concurrent engine deployment race** (found by testing) fixed with a shared in-flight promise.
- **Timed-out commands** left a missing callback behind (console errors on late replies); now a harmless stub.
- **ksu undefined** ReferenceError in app loading under AxManager fixed; hard-coded "Module V1.1" in Status now shows V2.1.
- Permissions: scripts get sane modes; no new permissions or dependencies.

## Universal backup and restore engine (ybx_engine.sh)
- First-write-wins capture of S (settings), P (props), D (device_config), G (game config), W (whitelist), F (fixed performance).
- Strict format validation (header, per-record regexes, count trailer); values restricted to a safe character set, so a backup can never carry shell metacharacters.
- Restore verifies by read-back, keeps only failed records for retry, refuses an invalid backup, handles missing backup, scoped restores (texture, refresh, fps, tweaks, anim, dnd, lp, fix, white), quarantine of bad backups.

## Smart Compatibility Lock (Blocky Texture Engine)
- Facts from one real probe: SDK, ANGLE package, ANGLE libraries and the texture feature strings inside them, Vulkan, GameManager, settings access.
- Locks: Unsupported Android Version / ANGLE Driver Not Available / Texture Feature Not Supported / Compatibility Verification Failed, with the exact reason and a checklist.
- Android 11-13 locked by default; range and minimum API configurable; Android version is never used as proof about ANGLE.
- All texture controls, presets, CODM card and every Apply entry point are disabled while locked. RESET TO ORIGINAL stays usable. Rechecked before every Apply.

## Texture engine, FPS and performance
- Strict config validation; exactly one LOD offset per override; unsafe strings refused.
- ANGLE lists kept aligned; failed Apply rolls back to the pre-Apply state.
- Refresh rate: only rates the display reports are enabled; read-back verified; original values backed up. No assumed 120/144.
- FPS cap: disabled above the display maximum and without GameManager; original overlay preserved.

## AI Helper
- Animation scale, DND, Battery Saver, fixed performance mode and whitelist: capture, verify, undo individually or all at once. Already-applied values are SKIPPED (no needless backups). Fixed performance mode is only attempted when the power service lists it.
- One-tap prep no longer cleans caches (not reversible); CLEAN CACHES remains a separate button.

## WebUI
- Apply logs with SUCCESS/FAILED/UNSUPPORTED/SKIPPED, applied configuration, failed command, error, compatibility and restoration status; persisted to apply.log; viewer in Settings.
- Toasts with success/failure styling; loading spinners; app list uses event delegation, debounced search and fewer re-renders.
- New Settings cards: Compatibility lock, Apply logs, Quarantine invalid backup.
- Visual design unchanged (new styles are additive in v21.css).

## Security
- Package names validated everywhere; all interpolated values single-quoted or whitelist-validated; the engine re-validates every argument.

## Known limitations
- GameManager downscale, fixed performance mode and am kill-all cannot be verified on most devices, so they are reported SKIPPED.
- ANGLE feature strings inside a compressed APK cannot be inspected: the engine stays locked with Compatibility Verification Failed.
- AxManager may not run uninstall.sh: use RESTORE ORIGINAL VALUES first.
