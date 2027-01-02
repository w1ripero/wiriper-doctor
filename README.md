# WIRIPER Doctor

**Understand Everything. Protect Everything. Optimize Everything.**

WIRIPER Doctor is the PC intelligence, security, diagnostics, repair and performance companion to the WIRIPER Launcher and WIRIPER Download Manager — in the exact same design language (nebula glass, W mark, restrained white + warm-amber focus), with a beginner-friendly **Simple mode by default**, an **Advanced mode** with every technical detail, and **Persian (Farsi) + RTL** simple labels.

> ⚠️ **Status: release candidate 3.0.26 — NOT FINAL.** The real-PC test on the owner's Windows machine is still **pending**, so Windows-only collectors are honestly labeled **UNVERIFIED**. Builds are **unsigned** (SmartScreen warning expected); code signing is Planned. Only the project owner declares FINAL.

![Overview](docs/screenshots/overview.png)

## Download

Latest release: **[v3.0.26](https://github.com/w1ripero/wiriper-doctor/releases/tag/v3.0.26)** · [All releases](https://github.com/w1ripero/wiriper-doctor/releases)

Direct downloads (latest release): [Setup.exe](https://github.com/w1ripero/wiriper-doctor/releases/latest/download/WIRIPER-Doctor-3.0.26-Setup.exe) · [Portable.zip](https://github.com/w1ripero/wiriper-doctor/releases/latest/download/WIRIPER-Doctor-3.0.26-Portable.zip) · [SHA256SUMS](https://github.com/w1ripero/wiriper-doctor/releases/latest/download/SHA256SUMS)

| Asset | What it is |
|---|---|
| `WIRIPER-Doctor-<version>-Setup.exe` | Per-user installer (NSIS), **no admin needed**, Start-menu shortcut + uninstaller; Doctor data kept on uninstall by default |
| `WIRIPER-Doctor-<version>-Portable.zip` | Portable — unzip anywhere, run `WIRIPER-Doctor.exe`, no install |
| `SHA256SUMS` | SHA-256 hashes — verify before running (`Get-FileHash`) |

Both are self-contained Windows x64 (.NET 8 + Avalonia); no runtime install needed.

### In-app update (connected to this repo)

**Settings → Check for a newer version** asks GitHub for the latest release of this repository, shows version + release notes, and only after your approval downloads Setup or Portable, verifies SHA-256 against the release `SHA256SUMS`, and opens the installer for you to run yourself. If the GitHub API rate limit is hit, the check falls back to the releases page. Nothing downloads or installs silently. CLI: `--github-update-check`, `--github-update-download [--portable] --approve`.

## What it does (16 sections)

Overview · System Health · Security · Performance · Windows Repair · Drivers · Network · Storage · Memory · Crash Center · Hardware · Startup · AI Doctor · Recovery · History · Settings

- **Real data only** — every reading has a source; unmeasurable = **Unavailable**, never invented. No fake scans/FPS/"cleaned GB".
- **Security:** Defender/firewall/tamper/Secure Boot/BitLocker posture, scan history + threat detections, approval-only custom folder scan, file hash + Authenticode checker, quarantine (approval + hash-verified restore/remove), persistence/PUA heuristics labeled as heuristic, browser-extension/hosts/firewall-rule/remote-access/privacy audits (read-only).
- **Performance & gaming:** real micro-benchmarks, interference analyzer, PresentMon detection (FPS honestly Unavailable without capture), game-mode profiles with preview/backup/rollback, DNS benchmark + safe DNS change with rollback, latency history.
- **Repair:** documented Windows mechanisms only (SFC, DISM, Update troubleshooter, Flush DNS, Explorer restart) behind preview → risk → backup → **your approval** → verify → rollback.
- **Drivers / Windows Update:** official sources only, documented update-check previews, unsigned/conflict analysis, approval-only driver backup, failed-update history in plain words.
- **Storage/memory/startup:** large-file + duplicate finders (read-only, never auto-delete), browser-cache/upgrade-leftover analysis, leak suspects with evidence, boot-time breakdown.
- **Crash Center:** minidump metadata, reliability timeline, repeated-crash grouping, BSOD codes + faulting modules in plain words, stability score.
- **Hardware:** CPU/GPU/display refresh & HDR/audio/Bluetooth/USB audits, problem-device codes in plain words, NV UEFI/GOP readiness + VBIOS backup (analysis/backup only — **no firmware flashing**).
- **AI Doctor:** local evidence correlation with confidence, predictions labeled **ESTIMATE**, before/after repair comparison; never executes changes itself.
- **Beginner-first:** plain explanation per page, Good / Needs attention / Critical status, guided fix wizard, offline help search (EN/FA), onboarding tour, text scaling, WCAG-AA contrast, keyboard navigation.
- **PC-test guide (3.0.2):** in-app Persian 9-step PC-test guide (Settings, RTL) + one-click redacted return-bundle reminder (Overview/Settings); nothing uploads itself.
- **Beginner home:** Simple Overview starts with traffic-light status, a 3-step Start here card, and one next-step card for the most serious real issue.
- **Startup + scan cancellation (3.0.7):** strict stress (`--stress-startup-scan`): single-flight scan gate (50 parallel starts → exactly 1 check, honest busy message), prompt mid-flight cancellation, 20 rapid start/cancel cycles, clean-close session cycle. Fixed: auto-refresh timer + clean-close handler were hidden behind a comment (every startup falsely said "did not close cleanly", 60s refresh never ran); main scan is now cancellable (sidebar button becomes Stop) and can no longer overlap the Overview check.
- **Deep-repair safety audit (3.0.26):** unknown repair names are now refused — previously any typo fell through to the Windows Update troubleshooter and launched it mislabeled. Elevated tools (sfc / DISM / msdt / pnputil / PowerShell) run only from fixed absolute System32 paths, existence-checked, never by bare-name search order. The pre-repair restore point counts only on an explicit success marker; if Windows refuses it, Doctor says plainly "NO restore point was created" instead of implying a safety net. DISM/SFC exit 3010 reads as success-restart-required, not failure. The backup record is re-read and verified before anything runs, and a cross-window lock plus a still-running marker prevent concurrent or duplicate deep repairs. Audit `--deep-repair-audit` 8/8, self-test 438/438. Real-PC behaviour remains UNVERIFIED until the owner's retest.
- **Startup-manager safety audit (3.0.25):** protected startup entries (Defender / SecurityHealth / antivirus / Doctor itself) and empty/control names are now refused — previously any typed HKCU Run name was accepted while the UI claimed essential components are never touched, and an empty name targeted the Run key default value. Only String/ExpandString entries are disabled, with the raw unexpanded value + registry kind backed up and re-read/verified before delete (previously ExpandString was saved expanded and Binary/Multi/DWord values backed up as garbage yet still deleted). Value+kind are re-checked immediately before delete, the delete is verified after, and undo is now real: "Undo last startup change" restores the exact backup with approval, only from Doctor's own backup records, never overwriting a different entry. Audit `--startup-manager-audit` 8/8, self-test 430/430. Real-PC behaviour remains UNVERIFIED until the owner's retest.
- **Rollback-chain audit (3.0.24):** chained game-profile/DNS changes now keep the **earliest original** backup — previously a second change overwrote the rollback record with the intermediate state, so "put my old settings back" restored the first change instead of your original; a verified rollback consumes the record so the next change records a fresh original. Game-profile Apply refuses when your current power plan cannot be read (it previously recorded an unusable backup, then changed settings) and verifies power plan + Game Mode + Game Bar, not just the plan. DNS backup/verification are adapter-exact: another adapter's servers can no longer be restored onto yours, and `1.1.1.10` no longer substring-verifies `1.1.1.1`. Rollback GUID is strictly validated, adapter quotes are escaped (not stripped), and Apply/Rollback are serialized across Doctor windows by a lock file. Audit `--rollback-chain-audit` 8/8, self-test 422/422. Real-PC behaviour remains UNVERIFIED until the owner's retest.
- **Local-data growth + scan-bounds audit (3.0.23):** Doctor's own audit logs (repairs/startup/Defender/driver/game/DNS/VBIOS/quarantine actions) are now bounded at 2 MB keeping the newest 500 lines — previously only history/network logs were trimmed and the rest appended forever; trimming is byte-capped too (large lines can no longer stay past the cap) with a unique temp file so two windows cannot clobber each other. Timestamped backup records are unique per repair (same-second repairs no longer overwrite each other's record) and retained to the newest 20 per kind, while the fixed DNS/game rollback records are never pruned. Duplicate-file hashing is byte-budgeted (8 GB, largest first) and labeled partial when the budget runs out instead of reading terabytes, files that change during hashing are excluded, and the largest-files scan cap is reported instead of silently presenting a partial list as complete. Audit `--data-bounds-audit` 8/8, self-test 414/414. Real-PC behaviour remains UNVERIFIED until the owner's retest.
- **Support-bundle import audit (3.0.22):** analyzing a returned PC-test bundle no longer trusts the zip headers — the bundle file is size-capped before parsing, actual bytes read are capped while reading, the expansion guard is overflow-safe, duplicate entry names are refused instead of first-matched, self-check counts are cross-checked against the checks list (a forged all-passed bundle or negative counts are flagged, never read as passed), bundle-supplied strings are control-stripped and truncated, and traversal/script/.lnk/symlink entries are flagged and never opened. Every verdict is labeled self-reported, not independently verified. Nothing is extracted or executed. Audit `--bundle-import-audit` 8/8 with crafted bundles, self-test 406/406. Real-PC behaviour remains UNVERIFIED until the owner's retest.
- **Quarantine adversarial-path audit (3.0.21):** isolate is now single-pass copy+hash to a CreateNew temp and never overwrites — a pre-planted symlink at the `<hash>.quarantine` name is refused, not followed (previously the copy followed it and overwrote the link target); stored copies must be direct-child `<SHA256>.quarantine` real files, so link/nested/misnamed tampered index entries are refused for restore and remove; restore writes via a hash-verified temp + no-overwrite move and refuses existing or inside-quarantine targets; isolate is size-capped (1 GiB) and refuses symlinked sources; the index list is a bounded tail read with tampered entries filtered. Originals are never auto-destroyed, restore/remove still need your approval. Audit `--quarantine-audit` 8/8 (real symlinks in the VM), self-test 398/398. Windows reparse-point behaviour remains UNVERIFIED until the owner's retest.
- **State-recovery audit (3.0.20):** corrupt settings can no longer crash Doctor before it opens — a settings/prefs file holding JSON `null`, junk or nothing now loads as safe defaults; monitor interval/quiet-hours are normalized on load; toggling automatic check-ups no longer resets your interval/quiet hours; `--selftest` no longer overwrites your real settings or network history; and opening a second Doctor window is recognised as a second window (no fake "previous crash", no stolen lock, no duplicate auto-scan), while a genuinely unclean close is still reported. Audit `--state-recovery-audit` 8/8, self-test 390/390. Real-PC behaviour remains UNVERIFIED until the owner's retest.
- **Update-path audit (3.0.19):** the in-app updater now refuses same-version reinstalls and downgrades in its core (not just the UI), never picks a stray older-version asset attached to a newer release, rejects draft/prerelease/junk-tag releases, compares versions normalized (`3.0.18.0` == `3.0.18`, `-rc` older than release), caps the SHA256SUMS fetch at 1 MB, and — important on weak/filtered connections — an interrupted 42 MB download now **keeps its bytes and resumes** with an HTTP Range request instead of restarting from zero (append only on an exact 206 range match). Verified live against the v3.0.18 release; audit `--update-audit` 8/8, self-test 382/382. Real-PC update remains UNVERIFIED until the owner's retest.
- **Startup / idle overhead audit (3.0.18):** Doctor used to run a full check every 60 seconds forever, ignoring the Settings switch (automatic check-ups are off by default) and its own 15-minute idle budget — up to 1,440 full scans a day. Periodic checks now run only if you turned them on, never more often than every 15 minutes. The first check now starts 800 ms after the window opens so it never competes with first paint, the pre-scan status honestly says “Not checked yet” instead of “Good”, and each check sends 4 pings total instead of 5. Measured in the Linux VM (Windows cost UNVERIFIED): full check 1.9 s cold / 0.6 s warm, 65 MB RAM. Self-test: 376/376. Audit: `--startup-audit`.
- **Privacy / no-upload audit (3.0.17):** report exports (HTML/JSON) claimed redacted but wrote raw paths/IPs — now actually redacted; redaction also covers IPv6, MAC addresses, UNC shares, forward-slash and space-containing profile names; the log is redacted at write time. Help no longer says Doctor sends nothing: Security → “What Doctor sends over the network” lists it all honestly — no uploads ever, each check pings 1.1.1.1 + resolves example.com, DNS benchmark and GitHub update check only on your tap. Self-test: 368/368. Audit: `--privacy-audit`.
- **Data-honesty labels (3.0.16):** labels only claim what evidence supports. Unknown GitHub asset sizes say "size unknown" instead of the false "0 bytes" the rate-limit fallback produced, and the beginner status/wizard/next-step no longer say "Good / all set" when nothing was checked: empty evidence is "Not checked yet", all-unavailable is "Couldn't check", and mostly-unavailable is "Partly checked" with the real read count. Self-test: 359/359. Audit: `--honesty-audit`.
- **Strict self-test anywhere (3.0.15):** `--selftest` run from anywhere but the repo root (exactly how it runs on an installed PC) reported a false FAIL because the installer audit resolved its script relative to the current directory. Repo files are now located by walking up from the working/app directory, and with no source tree present the audit logic is verified against a synthetic launcher-shaped script instead of failing. Every audit/stress CLI mode was re-run green in the VM; the Windows exe itself could not be run under the VM's Wine (broken Wine, honestly UNVERIFIED). Self-test: 350/350 from any directory. Audit: `--selftest-anywhere-audit`.
- **Collector timeouts bounded (3.0.14):** a full check now has a 120 s collector budget instead of ~30 sequential 20 s PowerShell waits (worst case ~10 minutes that looked like "nothing works"); calls past the budget return an honest Unavailable instead of starting another wait. Process output reads are capped (256 KB) and the post-exit pipe wait is capped at 2 s, so a child process holding the pipe open can no longer hang a collector forever (same fix in Defender custom scan and VBIOS backup). DNS resolve is bounded at 3 s and temp-folder sizing is capped and labeled partial. Self-test: 344/344. Audit: `--collector-timeouts-audit`.
- **Repair safety gates hardened (3.0.13):** confirm dialogs are one-shot (a double-tap cannot start an approved repair twice); quarantine restore/remove only trust copies confined to Doctor's own quarantine folder and hash-verified (a tampered index entry can no longer copy over or delete an arbitrary file); game-profile rollback now restores Game Mode/Game Bar too, not just the power plan; DNS rollback is only reported done when the command succeeds and the re-read matches. Self-test: 336/336. Audit: `--repair-safety-audit`.
- **Persian beginner flow completed (3.0.12):** every Simple-mode button/card added since Phase 30 (privacy, deep security/performance/storage/memory/crash/hardware, update download, Windows self-diagnostic), plus scan/working/done/stop status, wizard, help and tour, now renders in Persian RTL instead of leftover English. Audit: `--fa-beginner-audit`.
- **Update download hardened (3.0.12):** in-app update streams the Setup/Portable (no whole-file RAM load), allows 10 minutes for slow/filtered connections instead of timing out at 30 s, checks the exact byte size and SHA-256 against the release `SHA256SUMS`, and renames any unverified file to `.unverified` so it cannot be run by accident. Self-test: 329/329. Audit: `--stress-update-download`.
- **Launcher-identical installer, hardened (3.0.12):** Setup follows the WIRIPER launcher installer (same NSIS structure, per-user no-admin install, Desktop + Start Menu shortcuts, uninstaller with keep/remove-data choice, version metadata), branded WIRIPER Doctor — plus Phase 69 guards: if Doctor is still running (e.g. in-app update), Setup asks and closes it before replacing locked files instead of half-installing; silent uninstall keeps your data by default; uninstall refuses an unexpected folder. Audit: `--installer-audit`.
- **Approval path + persistence (3.0.8):** strict stress (`--stress-confirm`): approved repairs (SFC/DISM, Defender custom scan, driver export, VBIOS backup, restore point) now run off the UI thread so the window never freezes, update downloads are truly awaited (no early "Done"), result cards never touch a closed window or the wrong page, settings are written atomically (crash mid-save cannot reset them), one corrupt quarantine line no longer hides the rest, and signature/lookup/Flush-DNS/Defender-scan process calls have real timeouts instead of hanging on ReadToEnd. Self-test 312/312.
- **Slow/failing Windows reads (3.0.6):** strict simulation (`--simulate-slow-ps`) of slow, failing, empty and multi-argument PowerShell/collector calls through the real process path: timeouts return promptly with an exact reason, non-zero exits surface the exact error (partial output is not success), multi-argument commands are no longer mangled, and a background scan finishing no longer wipes the result card or typed input you are looking at. Self-test 296/296.
- **Every button answers (3.0.5):** after the real-PC report "opens, nothing works", all 142 click handlers were audited (`--handler-audit`): 83 data buttons now run off the UI thread with a visible Working state and an exact-error card on failure, 17 approval actions show progress + exact errors, navigation/settings are error-guarded, zero empty handlers. No silent failure, no frozen window from a slow Windows read.

## Safety & privacy (hard limits)

- Never disables Defender, Firewall or Windows Update.
- No destructive auto actions, no auto-delete of user files, quarantine never auto-destroys originals.
- Every change: preview, risk, backup record, explicit approval, verification, rollback where possible, audit log.
- Least privilege: per-user install, no admin for normal use.
- No uploads ever (no file/report/hash/personal data leaves the PC); reputation is hash-only/preview-only; reports and PC-test bundles are redacted (best-effort — check before sharing) and stay on your PC until you send them. A check pings 1.1.1.1 and resolves example.com; DNS benchmark + GitHub update check run only on your tap (Security → “What Doctor sends over the network”).
- No third-party driver sites, no modified firmware, no signature bypass.

## Honest status

| Area | Status |
|---|---|
| UI, Simple/Advanced, Persian/RTL, help, wizard | Implemented + Tested (289 self-tests; screenshots of all 16 sections) |
| Cross-platform collectors (system/storage/memory/network/process) | Implemented + Tested |
| Windows collectors (WMI, Defender, firewall, drivers, events, SMART…) | Implemented, **UNVERIFIED** until real-PC test |
| Safe repairs / scans / DNS & profile changes | Implemented + Tested refusal/preview guards; Windows execution **UNVERIFIED** |
| FPS / frame-time / temperatures | Unavailable-labeled without PresentMon/sensors — Planned |
| Setup (NSIS) + Portable + in-app GitHub update | Implemented + Tested |
| Code signing, signed feed, OS toast, Windows service | Planned |
| FINAL | **Not final** — owner declares final after PC test |

Detail: [docs/FEATURE-MATRIX.md](docs/FEATURE-MATRIX.md) · [docs/PHASES.md](docs/PHASES.md) · [docs/RELEASE-CHECKLIST.md](docs/RELEASE-CHECKLIST.md)

## Screenshots

| Overview | Security | Performance | Settings |
|---|---|---|---|
| ![Overview](docs/screenshots/overview.png) | ![Security](docs/screenshots/security.png) | ![Performance](docs/screenshots/performance.png) | ![Settings](docs/screenshots/settings.png) |

All 16 sections in `docs/screenshots/`.

## Build from source

.NET 8 SDK; Windows x64 target, builds on Linux/macOS too.

```bash
dotnet build src/Wiriper.Doctor -c Release
dotnet src/Wiriper.Doctor/bin/Release/net8.0/WIRIPER-Doctor.dll --selftest
dotnet publish src/Wiriper.Doctor -c Release -r win-x64 --self-contained true -o dist/win-x64
makensis installer/wiriper-doctor.nsi   # Setup.exe (Inno alternative: installer/WIRIPER-Doctor.iss)
```

CLI: `--selftest --report --pc-test --pc-test-bundle --screenshot-all <dir> --github-update-check --help-search <q> --lang fa|en --ui-mode simple|advanced`

## Limitations

Real Windows PC test pending (Windows paths UNVERIFIED) · unsigned build (verify SHA-256) · Persian = Simple mode, Advanced detail English, no commercial font bundled (OS fallback) · FPS/temps need PresentMon/sensors.

---

<div dir="rtl" lang="fa">

# WIRIPER Doctor — راهنمای فارسی

**همه‌چیز را بفهم. از همه‌چیز محافظت کن. همه‌چیز را بهینه کن.**

WIRIPER Doctor همراه لانچر و دانلود منیجر WIRIPER است: برنامه کامل شناخت، امنیت، عیب‌یابی، تعمیر و بهینه‌سازی پی‌سی ویندوزی — با دقیقاً همان طراحی لانچر و دانلود منیجر، **حالت ساده برای مبتدی‌ها به‌صورت پیش‌فرض**، حالت پیشرفته با همه جزئیات فنی، و **رابط فارسی راست‌به‌چپ**.

> ⚠️ **وضعیت: نسخه کاندید انتشار ۳.۰.۱۶ — فاینال نیست.** تست روی پی‌سی واقعی صاحب پروژه هنوز انجام نشده، پس بخش‌های مخصوص ویندوز صادقانه **تأییدنشده (UNVERIFIED)** برچسب خورده‌اند. برنامه امضای دیجیتال ندارد (هشدار SmartScreen طبیعی است). فاینال را فقط صاحب پروژه اعلام می‌کند.

## دانلود

آخرین نسخه از **[Releases](https://github.com/w1ripero/wiriper-doctor/releases)**:

- **`WIRIPER-Doctor-<version>-Setup.exe`** — نصب‌کننده برای کاربر فعلی، **بدون ادمین**؛ میانبر منوی استارت و حذف‌کننده دارد و داده‌های Doctor هنگام حذف پیش‌فرض نگه داشته می‌شوند.
- **`WIRIPER-Doctor-<version>-Portable.zip`** — نسخه پرتابل؛ هرجا بازش کنید و `WIRIPER-Doctor.exe` را اجرا کنید، بدون نصب.
- **`SHA256SUMS`** — هش SHA-256 برای بررسی سلامت فایل قبل از اجرا.

هر دو مستقل‌اند (‎.NET 8 + Avalonia) و ران‌تایم جدا نمی‌خواهند.

### آپدیت داخل برنامه (متصل به همین مخزن)

**تنظیمات ← بررسی آپدیت در گیت‌هاب** آخرین ریلیز همین مخزن را نشان می‌دهد (نسخه + توضیحات) و فقط با تأیید شما Setup یا Portable را دانلود می‌کند، هش SHA-256 را با `SHA256SUMS` ریلیز بررسی می‌کند و نصب‌کننده را برای اجرای خودتان باز می‌کند. هیچ‌چیز بی‌صدا دانلود یا نصب نمی‌شود.

## چه کارهایی می‌کند؟ (۱۶ بخش)

نمای کلی · سلامت سیستم · امنیت · عملکرد · تعمیر ویندوز · درایورها · شبکه · فضای ذخیره‌سازی · حافظه · مرکز کرش · سخت‌افزار · استارت‌آپ · AI Doctor · بازیابی · تاریخچه · تنظیمات

- **فقط داده واقعی** — هر عدد منبع دارد؛ هرچه قابل اندازه‌گیری نباشد «در دسترس نیست» است، نه عدد ساختگی. اسکن الکی و FPS الکی وجود ندارد.
- **امنیت:** وضعیت Defender و فایروال و Secure Boot و BitLocker، تاریخچه اسکن و تهدیدها، اسکن پوشه دلخواه با تأیید شما، بررسی هش و امضای فایل، قرنطینه با تأیید و بررسی هش، تحلیل افزونه مرورگر، فایل hosts، قوانین فایروال، دسترسی راه دور و حریم خصوصی (فقط خواندنی).
- **عملکرد و گیمینگ:** بنچمارک واقعی، تحلیل برنامه‌های مزاحم بازی، پروفایل گیمینگ با پیش‌نمایش و بکاپ و برگشت، بنچمارک DNS و تغییر امن DNS با برگشت، تاریخچه پینگ؛ FPS بدون PresentMon صادقانه «در دسترس نیست».
- **تعمیر:** فقط روش‌های رسمی ویندوز (SFC، ‏DISM، عیب‌یاب آپدیت، Flush DNS) با پیش‌نمایش، ریسک، بکاپ، **تأیید شما**، بررسی و برگشت.
- **درایور و آپدیت ویندوز:** فقط منابع رسمی، بدون سایت درایور متفرقه؛ آپدیت‌های ناموفق به زبان ساده.
- **فضا/حافظه/استارت‌آپ:** فایل‌های بزرگ و تکراری (فقط خواندنی، حذف خودکار هرگز)، کش مرورگر، مشکوک‌های نشت حافظه با مدرک، زمان بوت.
- **مرکز کرش:** کدهای صفحه آبی و ماژول‌های مقصر به زبان ساده، امتیاز پایداری.
- **سخت‌افزار:** نمایشگر/رفرش/HDR، صدا، بلوتوث و USB، کد خطای دستگاه‌ها به زبان ساده، تحلیل UEFI/GOP انویدیا و بکاپ VBIOS (فقط تحلیل و بکاپ — **فلش فریمور انجام نمی‌شود**).
- **AI Doctor:** کنار هم گذاشتن مدرک‌ها با اطمینان، پیش‌بینی با برچسب «تخمین»، مقایسه قبل/بعد تعمیر؛ خودش هیچ تغییری اجرا نمی‌کند.
- **برای مبتدی‌ها:** توضیح ساده هر صفحه، وضعیت خوب/نیاز به توجه/بحرانی، ویزارد قدم‌به‌قدم، راهنمای داخل برنامه با جستجوی فارسی و انگلیسی، تور شروع، بزرگ‌کردن متن.

## ایمنی و حریم خصوصی

Defender و فایروال و آپدیت ویندوز هرگز خاموش نمی‌شوند · حذف خودکار و اقدام مخرب وجود ندارد · هر تغییر با پیش‌نمایش، بکاپ و تأیید صریح شما · نصب بدون ادمین و کمترین دسترسی · بدون رضایت شما هیچ آپلودی نیست و گزارش‌ها سانسورشده روی پی‌سی خودتان می‌مانند · بدون درایور متفرقه و فریمور دستکاری‌شده.

## وضعیت صادقانه

| بخش | وضعیت |
|---|---|
| رابط، حالت ساده/پیشرفته، فارسی/RTL، راهنما، ویزارد | پیاده‌سازی + تست (۳۱۵ تست داخلی، اسکرین هر ۱۶ بخش) |
| داده‌های عمومی سیستم/فضا/حافظه/شبکه | پیاده‌سازی + تست |
| بخش‌های مخصوص ویندوز | پیاده‌سازی، تا تست پی‌سی واقعی **تأییدنشده** |
| تعمیر امن/اسکن/تغییر DNS | گارد تأیید تست شده؛ اجرای ویندوزی **تأییدنشده** |
| FPS و دما | بدون PresentMon/سنسور «در دسترس نیست» |
| Setup و Portable و آپدیت گیت‌هاب داخل برنامه | پیاده‌سازی + تست |
| امضای دیجیتال و سرویس پس‌زمینه | در برنامه آینده |
| فاینال | **فاینال نیست** — بعد از تست پی‌سی، صاحب پروژه اعلام می‌کند |

## ساخت از سورس

نیازمند ‎.NET 8 SDK:

```bash
dotnet build src/Wiriper.Doctor -c Release
dotnet src/Wiriper.Doctor/bin/Release/net8.0/WIRIPER-Doctor.dll --selftest
dotnet publish src/Wiriper.Doctor -c Release -r win-x64 --self-contained true -o dist/win-x64
makensis installer/wiriper-doctor.nsi
```

## محدودیت‌ها

تست پی‌سی واقعی ویندوزی هنوز انجام نشده · بدون امضای دیجیتال (هش را بررسی کنید) · فارسی حالت ساده کامل است و جزئیات پیشرفته انگلیسی می‌ماند؛ فونت تجاری داخل برنامه نیست · FPS/دما نیازمند PresentMon/سنسور است.

</div>
