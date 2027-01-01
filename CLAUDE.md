# Valetudo Fork — VacuumStreamer Integration

This fork adds camera streaming, text-to-speech, and safe multi-floor map management for a Dreame L10S Pro Ultra Heat. `MEMORY.md` is the compact project-state index; this file documents the architecture and operating practices.

## Repositories

- **Valetudo parent:** `Chorty/Valetudo`, branch `master`
- **Plugin submodule:** `Chorty/valetudo-vacuumstreamer-plugin`, branch `main`, mounted at `vacuumstreamer-plugin/`
- **Native companion:** `Chorty/vacuumstreamer`; contains the LD_PRELOAD capture shim, go2rtc support, HTTP bridge, and Home Assistant helpers
- **Upstream Valetudo:** `Hypfer/Valetudo`; merge into the fork only after reviewing and testing the integration points
- **Merged 2026-09-16:** the deployed runtime-switches work is on every default branch: native PRs #1 and #2, plugin PR #5, parent PR #10. The deployed upstream sync (`a959c53f`) merged as PR #11. `MEMORY.md` lists commits and open work.
- **Merged 2026-10-25 → 10-28:** plugin #9 and #10, parent #32–#36 (upstream 2026.10.0, Express 5, the camera-relay drop fix, the L10S overrides moved into the plugin, and the Chrome camera fix). All of it is deployed (`plugin1027`).
- **Merged and deployed 2026-11-05 (`sec1105`):** native #24 (bind the capture port to loopback, `tools/install_shim.sh`) and parent #56 (`body-parser` 2.4.0, `compression` 1.8.2). Native #25 (tool modes, nothing to deploy) followed.
- **Merged 2026-11-05, deployed 2026-11-06 (`lan1105`):** native #26 (LAN firewall switch, key-only SSH tool, go2rtc API on loopback).
- **Merged 2026-11-06, deployed 2026-11-08 (`urls1108`):** plugin #17 (`urls` route lists RTSP only), built from parent `32948cf5`.
- **Merged 2026-12-28, deployed 2026-12-31 (`rel1231`):** parent #68 (upstream through `45520007`, release 2026.12.0), built from parent `9460d1fb`. Plugin and native code are unchanged.

## Robot and Access

- Dreame L10S Pro Ultra Heat, model `r9302`, firmware 1574, aarch64
- Private-LAN address: `192.168.1.31`
- SSH: `ssh vacuum` (configured in `~/.ssh/config` with `~/.ssh/vacuum_rsa`). Key-only since `lan1105`: the firmware's `/mnt/misc/ssh_disable_passwords` switch runs dropbear with `-s`
- Valetudo watchdog: `/data/valetudo_watchdog.sh`, started by `/data/_root_postboot.sh`
- `blockExternalAccess=true` still permits private-LAN and localhost clients
- Browser access: `https://mattjoslin-valetudo.duckdns.org` with user `valetudo` and the Basic Auth password (keychain service `valetudo-basic-auth`). Caddy admits only HA (`192.168.1.106`), the owner's iPhone (`192.168.1.33`), the owner's Mac (`192.168.1.113`) and robot localhost; any other client gets 403. The allowlist is by IP, so keep the iPhone on a fixed IP (iOS Private Wi-Fi Address set to Fixed, plus a UniFi fixed IP) and the Mac on its UniFi fixed IP. Changing the list is a native deploy (`https_proxy.Caddyfile`). `http://192.168.1.31` no longer answers, because `LAN_FIREWALL=on` drops port 80 on `wlan0`

Never commit SSH keys, passwords, Home Assistant tokens, or MCP credentials. Credentials belong in the system keychain/password manager or the invoking process environment.

## Current Deployed Baseline

**2026-12-31 state (newest).** Valetudo `9460d1fb4eeb637477b9662bc41cd6aad9ae9d00` (release 2026.12.0, Node 26.13.1, plugin `6ddd572`), binary SHA-256 `e53070a0bc13d044166b61349068923aac1088d02569060c7162c9318c9292d4`, deploy `rel1231`; native files reinstalled unchanged from `4f9c945`, shim unchanged. It brings upstream's 2026.12.0 to the robot (PR #68). At the owner's request Claude Code ran the package, finishing at 23:24:46 EST; the binary gate and the 12/12 reboot gate passed. Checked afterwards: installed and running binary hashes match the artifact; capabilities, presets, map slots, state, all eight map layers and the map entities match the baseline; MQTT is ready with one connect and zero errors; all 52 web files load; a cold `live.mp4` wake gave its first byte in 1.24 s, 115 frames decoded at 864×480, and capture stopped after the 180 s idle timeout; the `lan1105` controls still hold; all 70 Home Assistant entities for the robot are present and none is newly unavailable. Not exercised: saving virtual walls or no-go zones (upstream now sends one command per type), the Camera and Floor Management pages in a browser, and memory during a cleaning or after long uptime. Sealed backup: `~/Documents/ValetudoBackups/valetudo_rel1231_20261231` (41 files). Rollback: `DEPLOY_COMMANDS.sh rollback` there; it hasn't run. See the [deployment record](docs/maintenance/2026-12-31-rel1231-build.md).

**2026-11-08 state (previous).** Valetudo `32948cf5c2195338ad8630214ac502858f859c88` (release 2026.10.0, plugin `6ddd572`), binary SHA-256 `3bbc71951c0853bbc7dc4924bb3231ded2ea0bb2731ce5d636697d5fd7dc5f47`, deploy `urls1108`; native files reinstalled unchanged from `4f9c945`, shim unchanged. The only runtime change is plugin #17: the `urls` route lists RTSP only, and the WebRTC URL MQTT property is gone. On 2026-11-08 the owner chose to ship it without waiting for upstream's next release, so the build has none of upstream's four newer commits. The owner ran the package on November 8, finishing at 10:22:14 EST; the binary gate and the 12/12 reboot gate passed. Checked afterwards: installed and running binary hashes match the artifact; `urls` returns only `rtsp`; capabilities, presets, map slots, state and all eight map layers match the baseline; MQTT is ready with one connect and zero errors; all 18 native files match the commit; the `lan1105` firewall, key-only SSH and port checks from the Mac are unchanged. The owner cleared the retained WebRTC sensor discovery topic in Home Assistant, after which 71 of the 72 baseline entities are present (only `sensor.valetudo_cleanusmaximus_webrtc_stream_url` is gone, as expected) and none is newly unavailable; HA's baseline is now 71. Sealed backup: `~/Documents/ValetudoBackups/valetudo_urls1108_20261108` (40 files). Rollback: `DEPLOY_COMMANDS.sh rollback` there; it hasn't run. See the [deployment record](docs/maintenance/2026-11-08-urls1108-build.md).

**2026-11-06 state (previous).** Native files from `4f9c9454362f97b3172f2710db05257d488a23af` (PR #26), deploy `lan1105`. The Valetudo binary and capture shim are unchanged from the 2026-11-05 state below. go2rtc's API now binds `127.0.0.1:1984` while RTSP stays on the LAN; `LAN_FIREWALL=on` drops inbound IPv4 on `wlan0` for TCP 80 and UDP 54321 and turns IPv6 off on `wlan0`; SSH is key-only; Caddy also allows the Mac. See Security Review Status. The owner cleared Home Assistant's still image URL, set a new root password, and ran the package on November 6, finishing at 08:09:43 EST with the 12/12 reboot gate passed. Checked afterwards: all 17 native files match the commit; from the Mac, ports 80 and 1984 are closed, SSH offers only `publickey`, and HTTPS gives a verified login prompt instead of 403. The robot is docked and idle at 100%; capabilities, presets, map slots, state and all eight map layers match the baseline. MQTT is ready with one connect and zero errors. Home Assistant's certificate check returned 0, and all 72 baseline entities are present with none newly unavailable. The owner confirmed the Camera page and the HA camera card both play. Capture started once 11 s after boot with a client whose identity wasn't established, probably HA, and stopped after the normal 180 s; it then stayed stopped for over three hours until the owner's test. Later that day the firewall's re-apply passed an owner-approved test flush, with the rules back in 20 s; the firmware's real network change hasn't run with them. Neither rollback has run on the robot, which the owner accepted after all 20 preserved files matched the sealed manifest. The firmware's next nightly reboot (04:53 UTC on 2026-11-07) had no camera wake in the 250 s a read-only observer sampled, so the owner closed the boot-time wake as not recurring; its client remains unnamed. The next Valetudo build, with plugin #17, waits for upstream's next release (owner's decision, 2026-11-07). Sealed backup: `~/Documents/ValetudoBackups/valetudo_lan1105_20261105` (35 files). Rollback: `DEPLOY_COMMANDS.sh rollback` there. See the [deployment record](docs/maintenance/2026-11-05-lan1105-build.md).

**2026-11-05 state (previous).** Valetudo `566357b75f42dc282e21be827a4968a732fc0f51` (release 2026.10.0, plugin `5ccddae`), binary SHA-256 `f1705a24466b2150cb442d7197da5aa5a73af82cd30f7c0a25b0f30468aecda8`, deploy `sec1105`; native files from `9b8386e`, whose runtime scripts are unchanged, and capture shim SHA-256 `2c541c63071f81ea85fdc9b1f2d4a198bbc26d0449e79ad355a8515ac2f6646e`. This is the first deploy to replace the shim. It binds the capture port to loopback and updates `body-parser` and `compression`; see Security Review Status. The owner ran it on November 5, finishing at 18:03:16 EST. The combined script stopped after the native stage because `tools/install_shim.sh` wasn't executable (fixed in native #25), so the owner ran that stage with `bash`, then the reboot stage. The binary gate and the 12/12 reboot gate passed. Installed and running binary hashes match the artifact. During a cold camera wake the capture port listened on `0100007F:1B39` with go2rtc's connection as its only client, the first `live.mp4` byte came in 1.23 s at 864×480, a three-second macOS decode passed, and capture stopped 181 s after the viewer closed. The robot is docked and idle at 100%; capabilities, presets, map slots, state and all eight map layers match the pre-deploy baseline. MQTT is ready with one connect and zero errors. Robot-local HTTPS, the watchdog override and the native files checked out. The owner ran the read-only Home Assistant comparison later that evening: all 72 baseline entities are present and none is newly unavailable; the same four optional camera-event helpers remain unavailable. Sealed backup: `~/Documents/ValetudoBackups/valetudo_sec1105_20261105` (42 files). Rollback: `DEPLOY_COMMANDS.sh rollback` there, or `rollback-shim` for the shim alone; neither has run on the robot. See the [deployment record](docs/maintenance/2026-11-05-sec1105-build.md).

**2026-11-04 state (previous).** Valetudo `db6adc042f4fe926db98f78c3b1823c645aec003` (release 2026.10.0, plugin `5ccddae`), binary SHA-256 `3284a8d1361454818638ce2941c24d0cf8e5642f860046cb65794e1421e2c46b`, deploy `miio1103`; native files reinstalled unchanged from `ac4645f`. It adds the miIO local-socket fix (PR #52) and the plugin bounds on map import and `play_file` (plugin #16); see Security Review Status. The owner ran the binary, native and reboot stages on November 4, finishing at 20:08:57 EST; the binary gate and the 12/12 reboot gate passed. Installed and running binary hashes match the artifact, and Valetudo's local miIO socket is now bound to `127.0.0.1` (`0100007F` in `/proc/net/udp`; it was `0.0.0.0`). The robot is docked and idle at 100%; all 52 capabilities and preset 3 are present, all eight map layers match the pre-deploy geometry, and the active slot is unchanged. MQTT is ready with zero errors. Robot-local HTTPS, the watchdog override and the native files checked out. A cold `live.mp4` wake gave its first byte in 1.3 s at 864×480 and a three-second macOS decode passed. Home Assistant was checked read-only later that evening: all 72 baseline entity states are present and none is newly unavailable, the vacuum is docked, and the same four optional camera-event helpers remain unavailable. Sealed backup: `~/Documents/ValetudoBackups/valetudo_miio1103_20261103` (38 files). Rollback: `/data/valetudo.predeploy_miio1103` (`c0fe6c1b`, SHA-256 `1353cd8a…`) and the matching native `.predeploy_miio1103` files, then reboot. See the [deployment record](docs/maintenance/2026-11-04-miio-socket-fix.md).

**2026-11-01 state (previous).** Valetudo `c0fe6c1b858b2f9098c51301324b8c400539f4de` (release 2026.10.0, plugin `179b4ed`), binary SHA-256 `1353cd8ac17b4c513a3944f0b5d439bbf26ca2cbe6069c06464e45d0a1810d94`, deploy `sync1101`; native files installed from `ac4645f` (identical to the previous `3ea10b4` runtime). This deploy adds upstream through `06cfc72d` (PR #49). The owner ran the binary, native and reboot stages on November 1, finishing at 20:34 EST; the binary gate and 12/12 reboot gate passed. Installed and running binary hashes match the artifact. The robot is docked/idle at 100%, all 52 capabilities and preset 3 remain present, and all eight map layers match the predeploy geometry. MQTT is ready with zero reconnects/errors since boot. Verified HTTPS, watchdog and native files passed; `VALETUDO_SLOW_REQUEST_MS=500` and owner configuration are preserved. HA's vacuum and camera entities are available; four optional camera-event helpers were already unavailable before this deploy. A bounded `live.mp4` sample produced 864×480 video and passed a three-second macOS decode. The camera then stopped capture after its normal 180-second no-viewer timeout. Sealed backup: `~/Documents/ValetudoBackups/valetudo_sync1101_20261101` (37 files; original seal preserved). Rollback: `/data/valetudo.predeploy_sync1101` (`eb8e6336`, SHA-256 `62b8f226…`) and matching native `.predeploy_sync1101` files, then reboot. See the [deployment record](docs/maintenance/2026-11-01-upstream-sync.md). Wi-Fi changes remain deferred by the owner.

**2026-10-31 state (previous).** Valetudo `eb8e6336` (release 2026.10.0, plugin `179b4ed`), binary SHA-256 `62b8f22659c057d3491fadc7c52cf1da3b41f52c974136704861e7f29b2d1be1`, deploy `followup1031`; native runtime from native `master` `3ea10b4`. It adds the dot-directory static-asset fix (plugin #14), the frontend-before-tests build order (native #20), and the camera cold-start fix (native #21): `camera_wake.sh` now records the wake time before starting `video_monitor`, so the idle supervisor can no longer stop a camera that is still starting. Caddy also allows the owner's iPhone (`192.168.1.33`). The owner ran all three stages: the 60 s binary gate and the 12/12 reboot gate passed. Afterwards the robot was docked and idle, the map was loaded, MQTT was ready with zero errors, all 52 capabilities were present including preset 3, and a cold camera wake through `live.mp4` delivered its first byte in 1.2 s with no early idle stop. `QuirksCapability` was then added to the MQTT `optionalExposedCapabilities`, which created the Quirks controls in Home Assistant. Edge Extension: Frequency reads `unknown` there because firmware 1574 does not report `ExtrFreq`; the plugin guard returns null by design. **Verified on the owner's iPhone 2026-11-01:** Safari logs in over HTTPS from `192.168.1.33`, and the camera log shows cold wakes at 17:45 and 18:44 UTC, each viewed for about a minute before the 180 s idle stop. Sealed backup `~/Documents/ValetudoBackups/valetudo_followups_20261031` (robot files re-backed up at 08:32 after a pause, hardware and SSH included). Rollback: `/data/valetudo.predeploy_followup1031` (`eb183cb9`) plus the matching `.predeploy_followup1031` native files, then reboot; the pre-change MQTT config is in `~/Documents/ValetudoBackups/maintenance_20261031/mqtt-config-before-quirks.json`.

**2026-10-31 Wi-Fi outage.** The robot was unreachable from 10:13 to about 10:52 EDT while UniFi still showed it associated, and its own `wifi.log` recorded no disconnect. After it returned, round trips to the gateway were 0.5–4 s, and the Bambu printer on the same U6 Pro (2.4 GHz channel 11) averaged 3.2 s, so the access point's radio was at fault, not the robot. Restarting the U6 Pro brought both under 30 ms. The owner then moved the robot to the Rear AC Mesh (channel 6, −50 dBm): 120/120 pings, 29.5 ms average. If the drops return, look at the U6 Pro's 2.4 GHz channel before suspecting Valetudo. **2026-11-01:** the move did not hold. Nothing locks the robot to an access point, so it roamed back to the U6 Pro (channel 11, −44 dBm) at 08:04 UTC, and round trips to the gateway were again 12–819 ms (202 ms average, no loss). Locking the robot to the Rear AC Mesh in UniFi, or moving the U6 Pro's 2.4 GHz radio off channel 11, is still to do. **2026-11-05:** the robot was on BSSID `7e:8a:20:21:16:4c`, channel 6, −51 dBm at 13:04 EST, with 20/20 gateway pings and 3–150 ms (26 ms average). MQTT had logged keepalive and connack timeouts at 11:24, 12:01 and 12:12 EST that day. Which access point that BSSID belongs to wasn't checked, and no network settings were changed. After the `sec1105` reboot the robot was back on the U6 Pro (`b6:8b:a9:3e:51:8e`, channel 11, −42 dBm), and it was there again on 2026-11-06 after `lan1105` (−38 dBm).

**2026-10-29 state.** Valetudo `eb183cb9` (release 2026.10.0, plugin `e488617`), binary SHA-256 `569e7478116cb3daacadb642fd8f874fe55bbbc5c6f43ef584b36df4a1af872b`, deploy `fdiff1029`; native runtime files reinstalled unchanged from `dde1fb6`. It adds step 2 of shrinking the fork's diff (PRs #39–#43, plugin #11–#13): the voice-pack URL guard and the `ExtrFreq` quirk guard, the slow-request telemetry and the precompressed `/static/` assets now live in the plugin; the frontend API interfaces left `types.ts` and `App.tsx` is upstream's; `mcp-server` has its own lockfile; `generate_build_metadata.js` is upstream's. Robot behavior is unchanged. It passed the 60 s binary gate and the 12/12 reboot gate. Afterwards: docked and idle, map loaded, MQTT ready, 52 capabilities including preset 3, Quirks and all five plugin capabilities, response headers identical to `plugin1027` apart from the new bundle hash. Sealed backup `~/Documents/ValetudoBackups/valetudo_eb183cb9_20261029`; rollback `/data/valetudo.predeploy_fdiff1029` (`00e5e628`).

**2026-10-28 state.** Valetudo `00e5e628` (release 2026.10.0, plugin `8f26931`), binary SHA-256 `dde5cdff24a536075b81f487f6a5a846bf3192cc9e15b1f3daf1c2fcdac8910f`, deploy `plugin1027`; native runtime files unchanged at `dde1fb6`. It contains upstream through `69c60625` (PR #33), upstream's Express 5 (PR #34), the camera-relay drop fix (plugin #9 via PR #32), the L10S preset-3 and V1 mop-extension overrides and the Quirks/mop-dock MQTT handles moved into the plugin (plugin #10, PR #35), and the Camera page format fix for Chrome (PR #36). It replaced `bd4c47ef` (`2a08c218…`, deploy `sync1025`, 2026-10-26), which replaced `261bf1ff`. Both deploys passed the 60 s binary gate and the 12/12 reboot gate. Afterwards: docked and idle, map loaded, MQTT connected, 52 capabilities including preset 3, Quirks and all five plugin capabilities. After `sync1025`, Home Assistant reported `2026.10.0` with all 53 device entities available, and the MQTT settings page had no Home Assistant/Homie toggles (upstream `31bbc50c` removed them; `$homie` topics are now always published). Sealed backups: `~/Documents/ValetudoBackups/valetudo_bd4c47ef_20261025` and `valetudo_00e5e628_20261027`. **On-device rollback binaries were pruned on 2026-10-28** (`/data` 650 MB → 300 MB used). Only `/data/valetudo.predeploy_plugin1027` (`bd4c47ef`) and `/data/valetudo.predeploy_sync1025` (`261bf1ff`) remain, plus the older `valetudo.bak`. Rollback paths named elsewhere in this file no longer exist, but every pruned binary is in the 2026-10-27 package's archive.

**2026-09-26 state.** Valetudo `261bf1ff` (fork `master`: `fcdd2a85` plus PR #21, which re-adds the L10S `VACUUM_THEN_MOP` preset 3), binary SHA-256 `7e6e059748d7ed37d07c32f0fa92f6a50eded48dbf6959afa04e393f29c8689c`, deploy `preset0924`. Native commit `b6fb8bb` (merged in native PR #13) deployed as `httpssrc0925` after `gatefix0925`; the latest sealed backup is `valetudo_261bf1ff_20260925_https_src`, with `.predeploy_httpssrc0925` rollback copies. The pinned Caddy v2.11.4 binary and source-checking certificate installer are deployed; the robot-only certificate is installed and `HTTPS_PROXY=on` passed the 12/12 reboot gate. Home Assistant now uses verified HTTPS for its 25 REST commands and 16 REST sensors; all 16 sensors were available after Core restart. The separate Let's Encrypt app checks renewal daily at 02:00, and HA attempts certificate installation at 03:00 with a failure notification. The Mac-side fixes merged on 2026-09-28 (native #15, parent #24) stop the Mac deploy tools, MCP and the profiler from sending Basic Auth over LAN HTTP. `HTTP_BRIDGE=off` and port 6971 remains closed. **Valetudo Basic Auth is on**: user `valetudo`, password in the Mac keychain (service `valetudo-basic-auth`, which the native deploy tools read) and in Home Assistant `secrets.yaml`; every request needs it, including ones from the robot itself. `npm run profile_vacuum_resources` reads that login from the keychain since PR #24. Preset 3 passed a docked check (the firmware stores and reports mode 3) and was verified in a user-started cleaning on 2026-10-03 (below).

**Rollout decision 2026-09-26:** The owner chose to proceed without the supervised preset-3 cleaning test. Preset 3 remains enabled, but a vacuum pass followed by a mop pass has not been verified. Do not treat the docked mode-store check as evidence of cleaning behavior; revisit the preset if a user-started cleaning shows the wrong sequence.

**Verified 2026-10-03 in a user-started cleaning.** The owner ran `vacuum_then_mop` on area 1 (segment 1) at 01:12 EDT, with max suction, max water and 75% battery. The robot vacuumed and returned to the dock. With the job still active, the dock washed the mop (01:28). It then went back out and mopped for about 24 minutes (01:30–01:54), docked at 01:55 at 47%, and the dock ran its end-of-job wash. The owner confirmed area 1 was damp afterwards. A read-only observer logged the state changes; it missed 01:23–01:28 when its SSH session dropped (uptime showed no reboot). The robot was left in `vacuum_then_mop`, the mode it last ran.

**Deployed 2026-09-28 as `certtx0928`** (native-only, binary unchanged). Native `dde1fb6` (PR #15) is on the robot, and HA has the new sync helper, the `valetudo_https_cert_check` shell command, and the 30-minute `valetudo_robot_certificate_monitor` automation. The reboot gate passed 12/12. Through HA, the check and the unchanged-pair install both returned 0, and Caddy was not reloaded (same PID). HA entities match the pre-deploy baseline. Backup and record: `~/Documents/ValetudoBackups/valetudo_261bf1ff_20260928_certtx` (`DEPLOY_RECORD.txt`). Rollback: `.predeploy_certtx0928` files on the robot, `*.pre_certtx0928` on HA. **First real renewal verified 2026-12-26:** Let's Encrypt issued the new certificate on 2026-11-25, and that day's 03:00 EST job installed it (robot files switched at 08:00:01 UTC). Caddy serves it with a trusted chain, valid to 2027-02-23; `credentials/https-current` points into `https-generations/`, and `https-pending` is absent. HA's four certificate automations are on and ran on 2026-12-26, and HA's system log shows no certificate errors. HA's notification list wasn't read. The next renewal is due around 2027-01-24.

**Source state 2026-09-28:** Native `master` `dde1fb6` (PR #15) replaces the certificate installer with one locked, bounded `install` transaction: the robot checks the served leaf, HA verifies it and sends `commit`, and anything else rolls back. An unchanged pair is not reloaded, and a 30-minute HA monitor is added. The robot scripts and HA files were deployed together the same evening (above). Parent `master` `3ef26086` (PR #24) requires verified HTTPS or a robot-terminated SSH tunnel for MCP and the profiler. The [2026-09-28 handoff](docs/maintenance/2026-09-28-next-session-handoff.md) records the plan and the result.

**Documentation source state 2026-09-26:** Parent docs PR #22 merged as `aa881436`. Native `master` includes docs-only PR #14 (`6ecf58f`) after the runtime files deployed from `b6fb8bb`; all 16 robot runtime files still match. The parent submodule now points to plugin docs merge `b02e72e` (PR #7). The running Valetudo binary was built with plugin `6665f1d`; the intervening plugin changes are README and planning notes only. The three local default branches were clean and matched their tracking refs at handoff; fetch before claiming they are still current. The [2026-09-28 handoff](docs/maintenance/2026-09-28-next-session-handoff.md) supersedes that page's remaining priorities.

Historical 2026-09-23 baseline: the robot then ran Valetudo `fcdd2a85` (release 2026.08.0), built with `tools/build_valetudo.sh` from a clean detached clone. It is fork `master` `fcdd2a85` (the `a959c53f` upstream sync plus documentation and the plugin bump), plugin `6665f1d` (adds `MicrophoneGainCapability` and `RecorderQualityCapability`), binary SHA-256 `26365b9e0e6a44b771ba52a3626f393f64d36cbfa7f6150fe805afeb1c2cb4a7`. The native runtime is native `master` `9892d68` since the 2026-09-24 native-only deploy `native0924` (mic round-on-set, `high` recorder profile at the native 864x480, and `tools/deploy_keep_binary.sh`; backup and record `valetudo_fcdd2a85_20260924_native`, rollback `.predeploy_native0924` files). Before that it was `ca57f153`, deploy `micquality0923`. Backup and record: `/Users/mattjoslin/Documents/ValetudoBackups/valetudo_fcdd2a85_20260923` (`DEPLOY_RECORD.txt` has the verification and findings); rollback: `/data/valetudo.predeploy_micquality0923` for the binary (`dbe799c1...`), the matching `.predeploy_micquality0923` files on the robot for the native scripts and boot script. The previous baseline `a959c53f` (fork `master` `31480f89` with upstream `190816db`, plugin `eaf1551`, native `cd71f8b`, deploy `sync0916`/`nicefix2_0916`, backup `valetudo_a959c53f_20260916`) is listed in `MEMORY.md`. Deploys between 2026-09-13 and this one are listed in `MEMORY.md`.

After any binary-only Valetudo restart while the robot is docked, the map stays empty until the robot boots or its map changes. The Dreame firmware re-uploads its I-frame only on those events, so a reboot, not a rollback, is the fix.

### 2026-11-01 maintenance recheck

At about 19:34 EST (2026-11-02 00:34 UTC), the robot was still associated with the previously identified U6 Pro BSSID `b6:8b:a9:3e:51:8e`, 2462 MHz (channel 11), signal −39 dBm. A robot-to-gateway check received 30/30 replies with 0% loss and min/avg/max 2.379/44.652/230.181 ms. This short sample meets the under-50-ms average and no-loss target, but does not establish sustained stability or close the recurring AP issue. No network settings were changed. The owner still needs to choose whether to lock the robot to the Rear AC Mesh or change the U6 Pro's 2.4 GHz channel, then repeat the check.

All three repositories were fetched and clean before this documentation update: parent `9f502b46` matched `fork/master`, plugin checkout `179b4ed` matched `origin/main`, and native `ac4645f` matched `origin/master`. GitHub showed no open PRs in any of the three. Upstream now has three commits beyond the fork: `50de90ab`, `209049bb`, and `06cfc72d`; no merge or build was attempted in this recheck. The latest Claude transcript remained `13ef4cf2-2ba8-4acc-92d0-36f65ee46b11`, including its November 1 follow-up; no intervening Codex maintenance work was found. No deployment or security scan was performed.

### 2026-10-31 deployment follow-up

Chrome verified the GUI and map, Floor Management (10 saved slots, active `6 rooms 071826`), and advancing 864×480 camera playback after a cold-start retry. No maps or robot settings were changed. The two obsolete build clones were removed after their binaries matched the sealed backup copies. Plugin #14 fixes compressed asset serving below dot-directories and native #20 builds the frontend before tests; both were merged and deployed as `followup1031` (see the 2026-10-31 state above). The [follow-up record](docs/maintenance/2026-10-31-deploy-follow-up.md) records checks and remaining caveats. On 2026-10-31 the owner authorized the follow-up recommendation: retain environment redaction and move only the Quirks documentation (plugin #15).

### 2026-09-13 runtime-switches deployment

- Valetudo: `feature/vacuumstreamer-switches` at `b589bd6d2a3c8d006dd6859aa910677e199e6e47`, plugin `20545a8c27f9422612bb514b3780f65a31d6e074`; the runtime reports that commit
- Active ARM64 binary SHA-256: `94b6beb6a8b26d288faaa2345e53b43523bd478c8307d07b16f6b9061bdca1ff`, built from a clean detached clone with the `manual_build.yml` steps
- Native VacuumStreamer: `feature/runtime-switches` at `6b60354dafcba5dd6e23b6ad3e07ea0a054b382c`; every runtime script, `vacuumstreamer.conf`, `go2rtc.yaml` and `/data/_root_postboot.sh` on the robot matches that commit
- Backup package: `/Users/mattjoslin/Documents/ValetudoBackups/valetudo_b589bd6d_20260913`, sealed with `SHA256SUMS.txt`. It holds the `/data`, `/mnt/private` and `/mnt/misc` archive verified file by file, raw images of every partition except `UDISK`, the U-Boot environment, the factory identity in the decrypted private partition, SSH keys, and the artifact. `DEPLOY_RECORD.txt` records the stages, fixes and profiles. The package contains device secrets and SSH keys; keep it private
- On-device rollback files: `/data/valetudo.predeploy_b589bd6d` (the `f1e5a157` binary `6d9f1ed543a37c261a8ffd2da675c2a47c3e073775c9852b0a5d4b82ac7d74a5`), `/data/_root_postboot.sh.predeploy_b589bd6d` and `/data/vacuumstreamer/go2rtc.yaml.predeploy_b589bd6d`. To roll back, copy them over the originals and reboot
- Older rollback binaries remain in `/data`, including `predeploy_f1e5a157` and `predeploy_6a8829ea`

The deployment passed an on-robot 60-second health gate, a reboot gate of 12 consecutive checks with automatic rollback armed, and runtime commit verification. On the robot the camera stops capturing after 180 s without a viewer, wakes to H.264 stream info in about 3.6 s, pauses and resumes through the Valetudo API, recovers from a `video_monitor` crash in under 1.2 s, and recovers from a frozen `video_monitor` in about 27 s by escalating to KILL. Home Assistant was re-verified with a token on 2026-09-15; see MQTT and Home Assistant.

### Previous baseline

`f1e5a157` (PR #8, merge commit `f1e5a1575df4e472aa98ade4ade4cde7d5b50fb0`), binary `6d9f1ed543a37c261a8ffd2da675c2a47c3e073775c9852b0a5d4b82ac7d74a5` from exact-merge Actions run `30062082320`, backup `/Users/mattjoslin/Documents/ValetudoBackups/valetudo_f1e5a157_20260723_224321` (archive `0ae1689204a0d9b4e95203fdc127d23952f984fe58b167461d1401895aaf37f8`). It passed the candidate checksum and rollback gate, twelve root/API health checks, runtime commit verification, compressed static-asset headers, MQTT, MCP read-only checks, map management, the state SSE stream, joystick zero-motion and disable fail-safes, AVA priority, authenticated Home Assistant checks, video stop/start/HLS, and a user-started cleaning. PR #9 (`eafdf8e8259c9824dc8c94e5b060a998e9b217a7`) merged documentation and source but was never deployed on its own.

## Safe Build and Deployment

Build deployment artifacts from a clean clone checked out detached at the exact commit. `util/generate_build_metadata.js` (upstream's, since PR 5 of the fork-diff plan) records the commit only from a detached or `master` checkout: a feature-branch build reports the literal `ref: refs/heads/<branch>` and a worktree build `unknown`. `tools/build_valetudo.sh` stops if the metadata doesn't name the requested commit. The plugin commit must be reachable, for example by pointing the submodule URL at the local plugin repository.

```bash
git clone --no-checkout /Users/mattjoslin/Documents/GitHub/Valetudo build-clone
cd build-clone
git checkout --detach <commit>
git submodule update --init
npm ci
npm run build_openapi_schema
npm run lint_all
npm run ts-check_all
npm run build --workspace=frontend
npm test --workspace=backend
npm run build_aarch64 --workspace=backend
```

`build_openapi_schema` is required: without `backend/lib/res/valetudo.openapi.schema.json`, Valetudo logs a warning and turns off API payload validation. Confirm that `backend/lib/res/build_metadata.json` names the commit and that pkg printed no warnings. A fresh checkout also needs `npm run generate_midea_protobufs --workspace=backend` before lint or type checks; the ARM64 build runs it itself. CI uploads the uncompressed aarch64 binary, not the `.upx` copy.

Before deployment:

1. Record the source commit and built artifact SHA-256.
2. Create and integrity-check a timestamped local backup of `/data`, `/mnt/private`, and `/mnt/misc`, verifying every file against an on-robot SHA-256 manifest.
3. Back up what a full reload would need: raw images of the named partitions except `UDISK`, the decrypted `/dev/mapper/private` view (the mounted `/mnt/private` is VacuumStreamer's bind-mounted copy), the U-Boot environment, the Mac SSH key and config, and the robot's dropbear host keys and `authorized_keys`.
4. Preserve the active binary on the robot, and the boot script and `go2rtc.yaml` when they change.
5. Upload the new binary under a candidate filename and verify its remote checksum.
6. Activate it through the on-robot 60-second HTTP health gate with automatic rollback.
7. When the boot path changes, reboot and gate again with rollback of the binary, boot script and `go2rtc.yaml`.
8. Verify root and API HTTP 200 responses, MQTT/Home Assistant availability, watchdog stability, map management, joystick stop behavior, and camera wake, pause and resume.

Do not replace `/data/valetudo` directly without a fresh backup, candidate checksum verification, and rollback path.

When `vacuumstreamer.c` changed, run `tools/install_shim.sh` between the native stage and the reboot gate, and wake the camera after the gate, because the gate doesn't. The native `tools/README.md` has the build and comparison steps under "Capture shim".

### Robot shell notes

- BusyBox 1.36 `flock` has no `-w`; poll `flock -n` instead. `killall` accepts `-SIGNAL` and fails when nothing matches. `jq`, `nc` and `socat` are absent.
- The robot boots with its clock at 1970 and syncs later, so time runtime state from `/proc/uptime`.
- A remote command that searches `ps` output must not contain the literal name it searches for, or it matches and can kill its own shell. Use a bracket pattern such as `[c]amera_supervisor[.]sh`.
- `/proc/net/tcp` lists IPv4 sockets and `/proc/net/tcp6` IPv6 sockets; go2rtc listens on IPv6 and `video_monitor` on IPv4.
- Valetudo state attributes place `"metaData":{}` between `__class` and `value`; parse the JSON instead of matching text.
- Test stubs for robot commands must reject options BusyBox lacks.

## GUI Resource Profiling

Run the dependency-free profiler on this Mac; it only reads fixed process counters over SSH and sends bounded HTTP requests to Valetudo:

```bash
npm run profile_vacuum_resources -- --label docked-video-off --duration 600
```

Defaults are SSH host `vacuum`, HTTP base `https://mattjoslin-valetudo.duckdns.org`, a five-second interval, a ten-minute duration, and output below `~/Documents/ValetudoProfiles`. Override them with `--ssh-host`, `--http-base`, `--interval`, `--duration`, `--timeout`, and `--output`. The SSH value must be a host alias or IP address, not an option. The HTTP value must be a credential-free origin with no path, query, or fragment, and must use verified HTTPS; plain HTTP is accepted only for literal loopback (`127.0.0.1` or `[::1]`), meaning an SSH tunnel that terminates on the robot. Duration is limited to 5–86400 seconds, interval to 1–3600 seconds, timeout to 100–120000 milliseconds, and a run to 10000 samples. **Authentication (PR #24, 2026-09-28):** the profiler reads Basic Auth from the Mac keychain service `valetudo-basic-auth` (override with `VALETUDO_AUTH_SERVICE`, or supply `VALETUDO_USERNAME` and `VALETUDO_PASSWORD` together). It checks the root document and an authenticated API request before sampling and stops on failure. A run with any HTTP or SSH failure is written but reported `FAILED` with exit code 1 (`summary.valid`). Caddy has allowed the Mac since `lan1105`, so the direct HTTPS default works; the native `tools/profiles.sh` still opens `ssh -L 127.0.0.1:<port>:127.0.0.1:80 vacuum` and passes `--http-base http://127.0.0.1:<port>`. Tunnelled latency includes SSH encryption and dropbear CPU on the robot, so it is not directly comparable with the pre-2026-09-24 direct-LAN baselines; see the tunnelled docked baseline below.

Each run receives a unique private mode-`0700` directory containing exclusively created mode-`0600` `samples.csv`, `summary.json`, and `metadata.json`. The summary reports HTTP failures and latency percentiles, process CPU/RSS peaks, load, and minimum available memory. SSH output and HTTP bodies are size-bounded, every operation has an absolute deadline, and the measured JavaScript bundle must be an exact same-origin hashed main asset. The profiler never reads process arguments, environment variables, authorization headers, request queries, bodies, or robot logs.

### Tunnelled docked baseline (2026-09-28)

Since 2026-09-28 `tools/profiles.sh` sends its HTTP requests and RTSP viewer through an SSH tunnel that ends on the robot. That keeps the Basic Auth header and camera credentials off the LAN, but it adds dropbear CPU and latency. These three runs on `261bf1ff` with native `dde1fb6` (deploy `certtx0928`) are the new default baselines in `compare_profiles.py` (native PR #19). Compare against the July runs only with `--base-on`/`--base-off`, and remember the transport differs.

The robot was docked and idle, 53–74 minutes after boot. Each run has 120 samples with zero HTTP or SSH failures and is marked `valid`.

| Scenario | `root_isolated_ms` p50/p95/max | Burst `root_ms` p95 | Minimum available | AVA / Valetudo avg CPU |
|---|---|---|---|---|
| Camera idle | 40.2/**139.2**/244.7 ms | 209.0 ms | 539336 KB | 43.3% / 4.2% |
| RTSP viewer watching | 33.2/**126.4**/269.0 ms | 197.1 ms | 531108 KB | 45.1% / 3.8% |
| `CAMERA_MODE=always`, nobody watching | 32.6/**121.4**/295.5 ms | 196.6 ms | 531880 KB | 44.1% / 3.7% |

All three pass the absolute 150 ms docked gate. Against the direct-LAN July runs, watched and always passed every regression gate (burst +18%). The idle burst `root_ms` read +32%, which is tunnel overhead: isolated p95 passed and Valetudo CPU fell 5%. The cold wake through the tunnel took 3.82 s to H.264. Profiles: `~/Documents/ValetudoProfiles/2026-09-29T02-05-41-201Z_certtx0928-docked-camera-idle_D54gC6`, `...T02-15-43-456Z_certtx0928-docked-camera-watched_dCsEC0`, `...T02-25-51-693Z_certtx0928-docked-camera-always_kWTEWB`.

### The two root-latency metrics

Each sample measures the root document twice, and the two numbers answer different questions. Do not compare them to each other or to a single threshold.

- **`root_isolated_ms` — GUI responsiveness.** Issued alone, before anything else in the sample, so nothing of the profiler's own competes with it. This is the number a user experiences, and the one the acceptance targets were always meant to express.
- **`root_ms` — latency under the profiler's concurrent burst.** Issued inside the same `Promise.all` as the SSH `/proc` scan, the state and video requests, and, on extended samples, the map and JavaScript bundle. It measures the robot serving three to five of our own simultaneous requests.

`samples.csv` also records `extended`, `map_ms`, and `javascript_ms` so the burst shape is visible in the recorded data rather than inferable from row position.

### Acceptance criteria

Capture ten minutes each while docked with video off/on and during two user-started normal cleanings with video off/on. Never start cleaning or send movement commands for a benchmark. Compare like-for-like scenarios and roll back a candidate if HTTP fails, available memory falls below 150 MB, AVA or the watchdog reports errors, or CPU/RSS regresses by more than 20%.

Latency gates apply per metric:

- `root_isolated_ms` p95 must be at or below **150 ms docked** and **500 ms cleaning**. This is an absolute gate.
- `root_ms` has **no absolute target**. Gate it on regression only — more than 20% against the recorded baseline for the same scenario — because its value is dominated by how much load the profiler itself applies.

### Historical results, recorded before the metric was split

Every latency figure in this subsection is `root_ms` under the profiler's own burst. Read them alongside the explanation that follows.

The first post-deployment docked/video-on acceptance run that captured every required process is stored at `/Users/mattjoslin/Documents/ValetudoProfiles/2026-07-24T03-34-33-541Z_after-f1e5a157-docked-video-on-maploader-fix_AcWD9N`. It contains 120 samples with zero HTTP failures. Root p50/p95/max were 158.3/232.6/272.9 ms, state p95 was 209.6 ms, minimum available memory was 484036 KB, and peak one-minute load was 6.73.

Three shortened profiles completed on 2026-07-24:

- Docked/video off: `/Users/mattjoslin/Documents/ValetudoProfiles/2026-07-25T00-39-52-906Z_after-f1e5a157-docked-video-off-5min_wDWLQI`; 60 docked/idle samples, zero HTTP failures, root p50/p95/max 181.7/356.7/620.0 ms, and 444784 KB minimum available memory.
- Cleaning/video off: `/Users/mattjoslin/Documents/ValetudoProfiles/2026-07-25T00-27-17-801Z_after-f1e5a157-cleaning-video-off-5min_ru60LH`; 60 cleaning/segment samples, zero HTTP failures, root p50/p95/max 364.8/890.0/1208.9 ms, and 482408 KB minimum available memory.
- Cleaning/video on: `/Users/mattjoslin/Documents/ValetudoProfiles/2026-07-25T00-33-14-644Z_after-f1e5a157-cleaning-video-on-5min_eKYuWp`; zero HTTP failures, root p50/p95/max 548.4/1205.9/1531.9 ms, and 433824 KB minimum available memory. The first 52 samples were cleaning/segment and the final eight were the normal return-to-dock transition, so this is not a pure five-minute cleaning workload.

Across the matched 52-sample cleaning subsets, video-on coincided with about 9.6 aggregate CPU percentage points for `video_monitor`, 1.1 points for go2rtc, and about 30 MB of combined process RSS. Root p95 increased from 1069.7 ms with video off to 1369.6 ms with video on, about 28%. AVA and Valetudo CPU/RSS remained within 10%, every request succeeded, AVA stayed at nice 0, and Valetudo/video processes stayed at nice 10. These were sequential runs and do not establish that video caused the latency or load difference.

### Why the pre-2026-07-25 latency figures missed their targets

Every root latency above was recorded before the profiler measured an isolated probe, so all of them are `root_ms` — latency under the profiler's own concurrent burst. They do not indicate a GUI regression. Measured on 2026-07-25, docked with video on, using single `curl` requests spaced five seconds apart:

| Condition | root latency |
|---|---|
| root alone | 32–80 ms (p50 ≈48) |
| root + SSH `/proc` scan | 63–173 ms (p50 ≈87) |
| root + 2 concurrent API requests | 124–205 ms (p50 ≈166) |
| root + full extended burst (state, video, map, JS bundle, SSH) | 183–589 ms (p50 ≈240) |

The third row reproduces the recorded non-extended p50 of 155.9 ms and the fourth reproduces the recorded p95 of 232.6 ms, so the profiler's own concurrency accounts for the entire gap. Supporting evidence agrees: browser-like persistent connections gave a 30.4 ms root p95, on-vacuum localhost requests took 10–20 ms, and LAN ICMP averaged 24.9 ms. No 500 ms slow-request warnings appeared in the inspected Valetudo log, though those warnings are rate-limited, so their absence supports rather than proves the conclusion.

The three shortened runs therefore remain valid operational evidence — zero HTTP failures, healthy memory and CPU — whose latency figures are explained rather than anomalous. They are accepted with that explanation rather than re-measured, because re-running the cleaning scenarios would require starting two cleanings. The earlier two-sample smoke capture is still not a valid regression baseline.

### Corrected-metric acceptance runs (2026-07-25)

Docked/video on — `/Users/mattjoslin/Documents/ValetudoProfiles/2026-07-25T03-35-49-686Z_corrected-docked-video-on_lObcm0`. All 120 samples were docked with video active and there were zero HTTP failures on every endpoint.

- `root_isolated_ms` p50/p95/max 32.6/**81.9**/164.7 ms — passes the 150 ms docked gate
- `root_ms` p50/p95/max 116.1/166.5/244.7 ms; state p95 189.6 ms; video p95 179.7 ms
- Minimum available memory 554300 KB; peak one-minute load 8.85
- AVA averaged 41.4% CPU at 276508 KB peak RSS, Valetudo 4.4% at 72300 KB, `video_monitor` 3.6% at 8232 KB, maploader 0.028% at 4524 KB

Docked/video off — `/Users/mattjoslin/Documents/ValetudoProfiles/2026-07-25T03-49-39-677Z_corrected-docked-video-off_iLEV6V`. All 120 samples were docked with video inactive and there were zero HTTP failures on every endpoint.

- `root_isolated_ms` p50/p95/max 31.2/**88.8**/126.0 ms — passes the 150 ms docked gate
- `root_ms` p50/p95/max 70.7/158.8/270.5 ms; state p95 196.0 ms
- Minimum available memory 572748 KB; peak one-minute load 8.18
- AVA averaged 40.5% CPU at 276512 KB peak RSS, Valetudo 4.4% at 74840 KB, maploader 0.026% at 4524 KB

Both docked scenarios pass. Comparing them like for like, video-on costs about 3.6 CPU percentage points for `video_monitor`, roughly 18 MB of available memory, and 8% peak load. Isolated latency differs by under 8% in both directions and burst latency by under 5%, so the latency difference between video states is within noise and inside the 20% regression gate. This run was captured while the LAN was being reconfigured; it shows no contamination — zero HTTP failures, an isolated maximum of 126.0 ms, and no sample above 300 ms.

### Corrected-metric cleaning runs (2026-07-26)

The user accepted five-minute rather than ten-minute cleaning windows. Both runs contain 60 pure `cleaning`/`segment` samples at five-second intervals; neither includes a return-to-dock tail. This is useful operational evidence with an explicit shortened-duration caveat, not a waiver of the latency thresholds.

Cleaning/video on — `/Users/mattjoslin/Documents/ValetudoProfiles/2026-07-26T03-59-03-898Z_corrected-cleaning-video-on-5min_iNx4cH`. All 60 samples had video active and every measured endpoint had zero failures.

- `root_isolated_ms` p50/p95/max 146.0/**617.5**/806.1 ms; 9 of 60 samples exceeded 500 ms — fails the 500 ms cleaning gate
- `root_ms` p50/p95/max 362.7/1412.3/1896.2 ms
- Minimum available memory 420412 KB; peak one-minute load 20.15
- AVA averaged 249.6% CPU at 360436 KB peak RSS, Valetudo 45.3% at 91376 KB, and `video_monitor` 7.4% at 9172 KB

Cleaning/video off — `/Users/mattjoslin/Documents/ValetudoProfiles/2026-07-26T04-08-22-092Z_corrected-cleaning-video-off-5min_1XsvUn`. All 60 samples had video inactive and every measured endpoint had zero failures.

- `root_isolated_ms` p50/p95/max 106.5/**554.0**/1377.7 ms; 5 of 60 samples exceeded 500 ms — fails the 500 ms cleaning gate
- `root_ms` p50/p95/max 309.0/1193.1/1348.7 ms
- Minimum available memory 441160 KB; peak one-minute load 17.24
- AVA averaged 256.7% CPU at 360356 KB peak RSS and Valetudo 45.8% at 93784 KB

Video-on versus video-off increased isolated p95 by about 11.5%, burst p95 by 18.4%, peak load by 16.9%, and used about 20 MB more available memory. The video processes consumed about 7.4 aggregate CPU percentage points and 26 MB combined RSS. Video is therefore a measurable but secondary cost, not the primary cause of the cleaning latency.

For a pure-cleaning regression comparison, the first 52 samples of the new runs were matched against the first 52 historical cleaning samples. Burst p95 increased 7.0% with video on (1369.6 to 1465.6 ms) and 12.7% with video off (1069.7 to 1205.0 ms), both inside the 20% regression gate. AVA and Valetudo CPU/RSS remained within 15%. Maploader/video-on and `dmr_player` RSS exceeded 20% proportionally, but only by about 1.7 MB and 2 MB respectively; there was no runtime deployment change between captures. Valetudo and AVA PIDs and the watchdog remained stable, available memory stayed far above 150 MB, and video was restored on after the second run.

The operational checks and burst-regression gates pass, but both cleaning scenarios fail the absolute isolated-latency gate. Four-scenario acceptance is therefore complete in coverage but does not pass cleaning latency.

Uptime caveat: the robot rebooted at about 03:10 UTC on 2026-07-25. The cause is stock Dreame firmware maintenance, not Valetudo, the LAN work, or a fault: `/etc/crontabs/root` runs `/usr/bin/check_restart_ava.sh` at 03:00 UTC daily, which sleeps a random 0–7200 seconds, proceeds only if the robot reports idle, then issues `sys_reboot` and reports cloud code 203 ("early-morning reboot offline"). All three boots recorded in `/data/log/fds.log` fall inside that window — Jul 22 04:45, Jul 23 03:14, and Jul 25 03:11 UTC — and the robot was docked and idle each time. Creating `/data/initialize.sh` disables it, which has not been done. Two marker files the script touches were absent afterwards and no `record_common.log` was produced, so the timing fit is strong but not a closed loop. `/sys/fs/pstore` was empty, no kernel panic or OOM was recorded, and AVA, the watchdog, and `sys_monitor` all came back normally. Both corrected-metric docked runs were therefore captured 24 and 38 minutes after boot, whereas the historical runs had roughly two days of uptime. Absolute latency and memory figures are consequently measured on a fresher system and are not a like-for-like comparison against the historical numbers — available memory was 553–573 MB after the reboot versus 423 MB before it. The isolated-versus-burst separation is unaffected by this, because it is an intra-sample comparison: within the very same samples, isolated p50 was 32.6 ms against a burst p50 of 116.1 ms.

Linux truncates `/proc/<pid>/comm` to 15 characters, so this robot reports the maploader as `maploader-binar`. The profiler accepts both that deployed name and `maploader`; the corrected run measured maploader at 0.026% average CPU and 4400 KB peak RSS.

Set `VALETUDO_SLOW_REQUEST_MS=500` only during an acceptance deployment to log privacy-safe warnings for HTTP responses taking at least 500 ms. The variable defaults to `0` (disabled) and accepts `0` or an integer from 100 through 60000. Telemetry excludes SSE and log-content routes and never logs queries, bodies, headers, client addresses, or credentials.

### Runtime-switches profiles (2026-09-13)

Ten-minute docked profiles of the `b589bd6d` deployment, compared with the 2026-07-25 baselines:

| Scenario | Isolated p95 | Burst `root_ms` p95 | Gates |
|---|---|---|---|
| RTSP viewer watching | 96.2 ms | 193.5 vs 166.5 (+16%) | All pass |
| `CAMERA_MODE=always`, nobody watching | 119.4 ms | 163.4 vs 166.5 (−2%) | All pass |
| `on_demand`, nobody watching, original supervisor | 105.1 ms / 115.9 ms | +90% / +68% | Burst gate fails |
| Same, supervisor frozen | 108.4 ms | 160.4 vs 158.8 (+1%) | Burst gate passes |
| Same, builtin supervisor (`5ff77bc`, deployed) | 111.2 ms | 180.1 vs 158.8 (+13%) | Burst gate passes; Valetudo CPU gate fails, see below |

The original supervisor started about 20 processes every five seconds, which delayed Valetudo's HTTP handling. The builtin rewrite starts only two `pidof` processes per idle check and cut supervisor CPU from 3.03% to 1.35% of one core. Watching costs about 6.5% CPU for `video_monitor` and 2.4% for go2rtc.

Valetudo's own CPU rises with uptime while docked: about 4.5% for the first hour after boot, 6.3% after 3 hours, and 8.5–9.7% after 3.5 hours with the same PID and flat RSS. The `f1e5a157` build did the same, reaching 36–49% after about two days on 2026-07-25. The nightly Dreame reboot resets it. Because the 2026-07-25 baselines were captured 24–38 minutes after boot, compare CPU only at matched uptime. The cause has not been investigated. Profile directories are in `DEPLOY_RECORD.txt`.

### Foyer-scoped cleaning profiles (2026-09-16)

First `root_isolated_ms` pass of the 500 ms cleaning gate since it started failing on 2026-07-26 -- but on a single small room, not the whole-house/multi-room scope of the runs above, so treat this as real evidence, not a replacement for a full acceptance pass. Both runs cleaned segment 5 (Foyer) back to back on the `a959c53f` build (see Current Deployed Baseline).

| Scenario | Isolated p95 | Burst `root_ms` p95 | Gate |
|---|---|---|---|
| Video off | 155.6 ms | 578.8 ms | Passes (500 ms absolute) |
| Video on (automated RTSP viewer) | 318.4 ms | 736.2 ms | Passes (500 ms absolute) |

Zero HTTP failures either run. Valetudo CPU averaged 16.1%/16.4% (off/on) against a 45.8% pre-fix baseline on 2026-07-26 -- the forced-GC fix is holding. The video-off run has a known contamination caveat: the user browsed the Valetudo GUI during it, producing 3 outlier samples (max 2034 ms) that a percentile largely absorbs. The video-on run used an automated `ffmpeg` RTSP puller instead of GUI browsing, so it is not similarly contaminated.

**Root cause found and fixed 2026-09-16, not yet re-verified live.** video-on increased isolated p95 by 104.6% and burst p95 by 27.2% here, far more than the 11.5%/18.4% found in the whole-house 2026-07-26 comparison above, even though AVA and Valetudo CPU were nearly identical between the two Foyer runs (242.5%/241.6% and 16.1%/16.4%). That ruled out ordinary CPU contention as usually measured. The actual cause: scheduling priority. Valetudo deliberately self-lowers to nice 10 (`os.setPriority` in `Valetudo.js`) so it never competes with AVA's real-time control loop; `go2rtc`/`video_monitor` ran at the default nice 0 instead, tied with AVA and ahead of Valetudo. On this 4-core SoC, cleaning alone pushes load past 14-20, and at that point scheduling order -- not CPU percentage -- decides who gets a turn.

Fixed in native `vacuumstreamer` (`master` `cd71f8b`, PRs #4 and #5) and deployed to the robot the same day: `go2rtc`/`video_monitor` now run at nice 10 via `vs_exec_at_nice`, a helper that computes the adjustment needed to reach an absolute target regardless of the calling chain -- the first attempt used a plain relative `nice -n 10`, which worked for go2rtc but not video_monitor (spawned through go2rtc, itself already nice 10, landing at the nice 19 clamp instead of 10 -- caught by checking the live result on the robot). See `MEMORY.md` for the deploy id and rollback.

**Verified live 2026-09-16.** A third Foyer clean with the fix deployed: isolated p95 197.4 ms, down from the pre-fix 318.4 ms (-38.0%), now +26.9% over the video-off baseline (155.6 ms) instead of +104.6% -- close to the July whole-house figure of ~11.5%. One unrelated outlier (a single 4.3 s sample, with state/map/JS bundle also slow in the same batch but `root_ms` normal at 63 ms and no RSS/GC signature around it) points at Node's single-threaded event loop occasionally serializing CPU-bound response building under cleaning's concurrent load, not a priority issue; it doesn't affect p95 and is a separate, lower-priority item for later.

### Perimeter-scoped cleaning comparison (2026-09-18)

The user chose one vacuum-only perimeter run instead of two whole-house cleanings. The robot cleaned segments 1, 2, 3, 4, 6, and 7 once at low fan speed; interior Foyer segment 5 was excluded. The mop attachment remained installed, but operation mode stayed `vacuum`. Two consecutive five-minute windows were captured during the same cleaning: camera idle first, then one authenticated RTSP viewer. Both files contain 60/60 `cleaning`/`segment` samples and zero failures on every measured HTTP endpoint.

| Scenario | Isolated p50/p95/max | Burst `root_ms` p95 | Minimum available memory | Gate |
|---|---|---|---|---|
| Camera idle | 38.6/115.4/269.2 ms | 395.8 ms | 481396 KB | Passes |
| Camera watched | 68.2/221.1/608.3 ms | 824.2 ms | 471428 KB | Passes |

The watched window had one isolated sample above 500 ms, but its p95 was well below the 500 ms cleaning gate. Compared with idle, watched isolated p95 rose 91.6% and burst p95 rose 108.2%. These are sequential portions of one route, so the relative delta mixes camera cost with changing room/navigation load and is not a causal whole-house A/B result. The operational result is strong: the watched p95 is 64.2% below the July 2026 whole-house watched result and 12.0% above the post-fix Foyer watched result, all requests succeeded, minimum memory remained about 460 MiB, and AVA/Valetudo PIDs stayed stable. AVA average CPU rose 12.6%, Valetudo average CPU fell 1.4%, and the watched video processes ran at the intended nice 10.

Profiles:

- `/Users/mattjoslin/Documents/ValetudoProfiles/2026-09-18T04-13-48-393Z_perimeter-cleaning-camera-idle-5min_wG2xVQ`
- `/Users/mattjoslin/Documents/ValetudoProfiles/2026-09-18T04-21-33-780Z_perimeter-cleaning-camera-watched-5min_7aQyNu`

After capture, the viewer was stopped, the cleaning was stopped, the robot returned to its dock at 93% with no error flag, and its original max fan preset was restored. This closes the requested perimeter-scope comparison. It does not claim the stronger causal result that would require separate matched whole-house runs.

## Plugin Capabilities

| Capability | Purpose |
|---|---|
| `VideoStreamCapability` | Starts and pauses the camera through native `camera_ctl.sh` (on-demand capture) and reports stream status and URLs; installs without `camera_ctl.sh` start the binaries directly |
| `TextToSpeechCapability` | Speaks text, plays an approved local audio file, stops playback, and reports status |
| `MapManagementCapability` | Saves, restores, renames, imports, exports, and deletes local floor-map slots |
| `MicrophoneGainCapability` | Reads and sets the microphone gain (0-100) through native `mic_gain_ctl.sh`. Deployed 2026-09-23 |
| `RecorderQualityCapability` | Reads and sets the video encoder profile (`low`/`high`) through native `recorder_quality_ctl.sh`, which rewrites `recorder.cfg` and restarts `video_monitor` under `camera.lock`. Deployed 2026-09-23 |

Plugin backend code lives in `vacuumstreamer-plugin/backend/`. The parent repository supplies narrow registration hooks for capability exports, Dreame implementations, routers, robot registration, and MQTT mappings. Frontend map-management code remains in the parent because Valetudo's TypeScript capability enum and UI routing cannot be extended from the JavaScript submodule.

Since plugin #10 and parent #35, the plugin also carries fork changes that are not VacuumStreamer features. `backend/RobotOverrides.js` re-adds L10S preset 3 (`VACUUM_THEN_MOP`) and replaces upstream's V2 mop-extension control with V1, which firmware 1574 needs. No switch turns these off. The `MopDockCleanManualTrigger`, `MopDockDryManualTrigger` and `Quirks` MQTT handles live there too. `DreameL10SProUltraHeatValetudoRobot.js` and `mqtt/capabilities/index.js` are upstream's files apart from the plugin hooks. `frontend/public/joystick.html` and `Quirk.mqttExposed` stay in core on purpose (see PR #35). Since plugin #11 and #12 (parent #39 and #40, 2026-10-29) the plugin also holds the voice-pack URL guard (`GuardedVoicePackManagementCapabilityRouter`), the `ExtrFreq` quirk guard (in `RobotOverrides.js`), and `VacuumstreamerWebServer.js`, which `WebServer.js` calls for the slow-request telemetry and the precompressed `/static/` assets.

The removed video-quality selector changed only an in-memory label and restarted the pipeline; it never changed capture resolution, recorder settings, bitrate, or go2rtc output. `RecorderQualityCapability` is a different, real control: it edits camera 0's encoder settings in `recorder.cfg` and applies them by restarting `video_monitor`.

Both new capabilities register under the `CAMERA` switch. Their MQTT handles are `OPTIONAL = false`, like the other plugin handles: the parent's generated `optionalExposedCapabilities` enum cannot be extended from the plugin, so an `OPTIONAL = true` handle could never be enabled. The plugin's execFile helper is `dreame-capabilities/runNativeScript.js`; it removes `LD_PRELOAD` and the go2rtc credentials from the script environment.

## Custom Valetudo API

All paths are below `/api/v2/robot/capabilities`.

### Video stream

- `GET /VideoStreamCapability` — status: `active` when the stream can be watched, plus `capturing`, `paused`, `mode` and process IDs
- `GET /VideoStreamCapability/urls` — the RTSP URL only, since plugin #17 (deployed as `urls1108`). Earlier builds also listed WebRTC, HLS and go2rtc API URLs that other devices can't reach since `lan1105`
- `PUT /VideoStreamCapability` with `{"action":"start"}` or `{"action":"stop"}`; `stop` pauses the camera until `start` or a reboot, and a refused `start` returns the native script's reason
- `GET /VideoStreamCapability/live.mp4` (fragmented MP4) and `GET /VideoStreamCapability/live.m3u8` plus `hls/*` (fMP4 HLS for Safari and iOS) relay go2rtc's video through Valetudo's own login (plugin PR #8). go2rtc does not challenge robot-local clients, so browsers never need the camera credentials. Video only, so the microphone backchannel never starts. At most 2 live MP4 viewers. The upstream pull closes when the viewer leaves. Each viewer's 0.6–2 Mbps passes through Valetudo's Node process. The parent's **Camera** page (`/robot/video_stream_capability`) plays these and stops when the tab is hidden. It prefers fMP4 wherever Media Source Extensions exist and HLS only where they don't (iPhone Safari), falling back to the other format once (PR #36). Chrome 141+ reports native HLS support, but on 2026-10-27 Chrome 156 failed on go2rtc's HLS with `DEMUXER_ERROR_COULD_NOT_PARSE` while `live.mp4` played

### Text to speech

- `GET /TextToSpeechCapability` — playback status
- `PUT /TextToSpeechCapability` with `{"action":"speak","text":"Hello","language":"en"}`
- `PUT /TextToSpeechCapability` with `{"action":"play_file","filePath":"/tmp/audio.wav"}`. Since plugin #16 the file must be a regular `.wav` or `.mp3` of at most 50 MiB whose real path is under `/tmp` or `/data/vacuumstreamer/audio`; anything else is refused. The robot has `aplay` but neither `mpg123` nor `ffplay`, so use WAV
- `PUT /TextToSpeechCapability` with `{"action":"stop"}`

### Map management

- `GET /MapManagementCapability` — list floor slots
- `PUT /MapManagementCapability` — `save`, `load`, `delete`, or `rename`
- `GET /MapManagementCapability/export/:id` — export a slot
- `POST /MapManagementCapability/import` — import a slot archive

### Microphone gain and recorder quality (deployed 2026-09-23)

- `GET /MicrophoneGainCapability` returns `{"gain":N}`; `PUT` with `{"action":"set_gain","value":N}` for an integer 0-100. A value outside the range is rejected, not clamped (HTTP 500 from the capability's error path, 400 for a non-number). Set rounds to the nearest raw step (since 2026-09-24), so writing back the value GET reported leaves it unchanged
- `GET /RecorderQualityCapability` returns `{"profile","width","height","framerate","bitrate"}`; `PUT` with `{"action":"set_quality","profile":"low"|"high"}` returns the same object after the change. `low` is 864x480/15 fps/600 kbps and `high` is 864x480/15 fps/2 Mbps. Both keep the camera's native 864x480: at any other size `video_monitor` sends an 864x480 SPS with differently sized slices and every player shows a green smear, and the camera delivers 15 fps whatever is requested
- `GET .../properties` on each lists the range or the supported profiles

Map data is stored below `/data/maploader`; active robot map data includes `/data/ri`, `/data/map`, `/data/DivideMap`, and `/data/config/ava/mult_map.json`.

## MQTT and Home Assistant

**2026-09-26:** the last five bridge definitions were removed from Home Assistant on 2026-09-24 and `HTTP_BRIDGE=off`; port 6971 is closed. The 25 Valetudo REST commands and 16 REST sensors send Basic Auth from `secrets.yaml` over verified **HTTPS** to `mattjoslin-valetudo.duckdns.org` (`192.168.1.31`). The separate official Let's Encrypt app issued the robot-only certificate on 2026-09-25; HA holds it in `/ssl/`, the restricted SSH installer copied it to the robot, and Caddy serves it on port 443 only to HA and robot localhost, since `followup1031` (2026-10-31) also to the owner's iPhone (`192.168.1.33`), and since `lan1105` (2026-11-06) also to the owner's Mac (`192.168.1.113`). MQTT supplies statistics and the native mic and video-quality entities; the cleaning dashboard and automation guards no longer use the bridge. `input_select.vacuum_mode` offers `vacuum_then_mop`, verified in a user-started cleaning on 2026-10-03. Material writes on vendor map ID 221 passed a Foyer tile/restore test, and a supervised joystick test passed. See [the migration record](docs/maintenance/2026-09-17-home-assistant-bridge.md) and the native `tools/README.md` for the completed HTTPS rollout.

Since upstream 2026.10.0 (deployed 2026-10-26), Home Assistant autodiscovery and Homie can no longer be turned off: the MQTT settings page has no interface toggles, and the robot also publishes retained `$homie/...` topics, which Home Assistant ignores. The plugin adds:

- a TTS `notify` entity, speaking-state diagnostic sensor, and stop-audio button;
- a video-stream switch and a disabled-by-default RTSP URL sensor. The WebRTC URL sensor went with plugin #17 (`urls1108`), and its retained discovery topic was cleared in Home Assistant then;
- a `Microphone Gain` number entity and a `Recorder Quality` select entity (both config category; live since 2026-09-23, `number.valetudo_cleanusmaximus_microphone_gain` and `select.valetudo_cleanusmaximus_recorder_quality`), which replaced the last two port-6971 controls in Home Assistant on 2026-09-24. A change made over REST reaches these entities within about 30 s (Valetudo's periodic refresh).

**Home Assistant mic feedback loop (found 2026-09-23, removed 2026-09-24).** On 2026-09-24 both automations were repointed through the HA config API: the sync copies `number.valetudo_cleanusmaximus_microphone_gain` (not the bridge sensor) into the slider, and `Vacuum Mic Volume Changed` calls `number.set_value` on it only when the slider differs from the native value, so a sync-driven update writes nothing. Verified live: slider set to 60 wrote once (raw 18, both ALSA controls), settled at 58 and held for 3 minutes with no further writes. Backups (original and new JSON): `~/Documents/ValetudoBackups/ha_mic_repoint_20260924T012543Z`; to roll back, POST the `.original.json` files to `/api/config/automation/config/<id>`. `sensor.vacuum_mic_volume` and `rest_command.vacuum_set_mic_volume` were removed with the bridge later that day. The original loop: `sensor.vacuum_mic_volume` (a 60 s bridge poll) triggers `Vacuum Volume Sync on Startup`, which copies it into `input_number.vacuum_mic_volume`; that triggers `Vacuum Mic Volume Changed`, which writes it back through the bridge. Reads and writes both truncate, so every pass lowers the mic by one step (raw 19, the value the boot scripts set, drains 61% -> 58 -> 54 -> 51 -> ... -> 0 over about 20 minutes after each boot). Any mic change made by hand is drained the same way. Repointing Home Assistant at `number.valetudo_cleanusmaximus_microphone_gain` removes the loop.

The parent also exposes mop-dock cleaning and drying actions and supported robot quirks as Home Assistant buttons, switches, or selects. Camera media remains on go2rtc/RTSP; MQTT carries discovery, state, and commands rather than video. Since the 2026-09-13 deployment the video switch resumes or pauses the camera, and with on-demand capture it stays on while the camera waits for a viewer. On 2026-09-15, with the camera login on, Home Assistant was re-verified with a token. The Generic camera `camera.192_168_1_31_2` holds the go2rtc credentials and returned a still JPEG and an HLS stream. The video switch paused and resumed the camera, the URL sensors were present, TTS spoke, and mop drying, mop-dock cleaning and auto-empty each ran through HA buttons. The `dashboard-cleaning` camera card plays through Home Assistant (`live_provider: ha`), because a browser cannot send go2rtc credentials. **HA camera card verified 2026-10-03.** On `dashboard-cleaning` the owner pressed play and pause on the camera card (`live_provider: ha`). The robot showed a viewer connect at 01:58:57 with `video_monitor` at nice 10. The viewer disconnected at 01:59:59, and capture stopped 179 s later, on schedule for the 180 s idle timeout.

The authenticated 2026-07-24 live verification found MQTT, MQTT Vacuum Camera, and Valetudo configured without failed setup and attached to the same `Vacuum CleanusMaximus` device. The device exposed 52 entities, including maploader, dock actions, TTS, stop-audio, video, and robot-quirk controls; the RTSP and WebRTC URL sensors were the only disabled entities and are disabled by default. Home Assistant reflected the authorized API video stop/start, both video processes returned, the HLS master playlist returned HTTP 200, and a temporary encoded-stream sample measured approximately 15.02 FPS. HA-originated TTS, dock, maploader, and other state-changing entity commands were not exercised during this verification.

On 2026-07-25 the TTS and map-management capabilities were exercised directly against the Valetudo API, closing the gap left by the earlier verification. TTS `speak` returned HTTP 200 after awaiting the full download/convert/play pipeline, with request durations matching real playback (5.19 s for a one-line phrase) and matching `TTS: Speaking` entries in `/tmp/valetudo.log`. Because the route awaits playback, `speaking` is only observable by a concurrent reader; a concurrent poll during a longer phrase returned `speaking: true` with `currentText` populated, and `stop` cancelled the in-flight job after 10.2 s and returned the capability to `speaking: false`. Map management listed 11 slots, exported a non-active slot as a valid 215723-byte gzip archive containing `mult_map.json` and `DivideMap`, saved a new slot, and renamed it, all while the active slot and the docked/idle robot state were unchanged. `load` and `delete` were deliberately not exercised.

Two minor API-semantics observations: the 200-character TTS limit and an interrupted TTS job both surface as HTTP 500 rather than 400 and 200/409 respectively. Both guards work correctly; only the status codes are questionable, and neither was changed.

On 2026-07-26 the authorized Home Assistant → MQTT → Valetudo command path was exercised from the exact live HA entities:

- `switch.valetudo_cleanusmaximus_video_stream` changed Valetudo and HA feedback off, then on; `video_monitor` and go2rtc returned.
- `notify.valetudo_cleanusmaximus_speak` produced `speaking: true`; `button.valetudo_cleanusmaximus_stop_audio` returned it to false. Cancelling the in-flight MQTT setter produces the already-known MQTT error log for interrupted playback.
- Mop drying transitioned `idle → drying → idle`, mop-dock cleaning transitioned `idle → cleaning → idle`, and auto-empty transitioned `idle → emptying → idle`, all through HA buttons.
- `select.vacuum_cleanusmaximus_vacuum_maploader_map` published `main` to `valetudo/CleanusMaximus/maploader/map/set`. Maploader returned idle, the managed-map list remained at 11 slots, the active slot remained `6_rooms_071826_mrqdwbmr` ("6 rooms 071826"), and `/data/config/ava/mult_map.json` retained SHA-256 `1e2ffac9bdf310cedbaf039be05e572f929b34bfd12a9ef671c2d04149126124`.

The first mop-dock-cleaning attempt coincided with a Valetudo MQTT keepalive timeout. HA's service request timed out, the dock stayed idle, Valetudo reconnected and republished discovery automatically, and HA entities were unavailable for about three seconds. MQTT then remained `ready`; the mop-cleaning and drying retries passed. At final verification the robot was docked/idle at 100%, video was on, TTS was idle, Valetudo/AVA/video PIDs and the watchdog were healthy, MQTT was ready, and no map or slot state had changed.

The two vacuum-light automations and `Valetudo: Notifications` are enabled; the notification automation's latest inspected trace completed successfully. The automation named `Vacuum Nightly Front Room Vacuum 11:30` is enabled, but all four of its triggers are individually disabled, so it cannot start automatically until they are re-enabled. That is a Home Assistant configuration finding, not a Valetudo integration failure, and it was not changed automatically.

## MCP Server

`mcp-server/` is a local stdio Model Context Protocol server. It exposes 49 Valetudo tools without opening a network listener. It runs on this Mac and accepts only verified HTTPS or literal-loopback HTTP through an SSH tunnel that terminates on the robot; it never follows redirects (PR #24, 2026-09-28).

Environment variables:

| Variable | Requirement |
|---|---|
| `VALETUDO_URL` | Credential-free origin: `https://mattjoslin-valetudo.duckdns.org`, or `http://127.0.0.1:<port>` for the tunnel |
| `VALETUDO_HOST`, `VALETUDO_PORT` | Legacy alternative to the URL; HTTPS/443 by default, HTTP/80 only for `127.0.0.1` or `[::1]`. Do not mix with `VALETUDO_URL` |
| `VALETUDO_USERNAME` and `VALETUDO_PASSWORD` | Optional, but must be supplied together; take precedence over the keychain |
| `VALETUDO_AUTH_SERVICE` | Keychain service; defaults to `valetudo-basic-auth` on macOS, empty disables the lookup |
| `VALETUDO_TIMEOUT_MS` | Optional; defaults to `10000`, range 100–120000 ms |

Since `lan1105` the Mac can use the HTTPS address directly. A tunnel also still works: run `ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:8080:127.0.0.1:80 vacuum` and set `VALETUDO_URL=http://127.0.0.1:8080`. Do not tunnel through another LAN host to `192.168.1.31:80`, because that leaves the last hop and the Basic Auth header unencrypted. See `mcp-server/README.md` for configuration and tool inventory. Since PR 4 of the fork-diff plan (2026-10-29) `mcp-server/` has its own `package-lock.json` and is no longer a root npm workspace: install it once with `npm ci --prefix mcp-server` and test it with `npm test --prefix mcp-server`. The client command stays `node mcp-server/index.js`.

## Native VacuumStreamer

Required on the robot:

- `/data/vacuumstreamer/vacuumstreamer.so`, `video_monitor`, `go2rtc`, `go2rtc.yaml` and `ffmpeg`. `deploy_native.sh` doesn't install the shim, because `*.so` is gitignored; `tools/install_shim.sh` installs a pinned build (see "Capture shim" in the native `tools/README.md`)
- `/data/vacuumstreamer/tts_handler.sh`, present for the optional HTTP bridge; `HTTP_BRIDGE=off` means port 6971 has no listener
- Runtime scripts from native commit `4f9c945` (installed as `lan1105` on 2026-11-06, reinstalled unchanged as `urls1108` on 2026-11-08 and `rel1231` on 2026-12-31): `vacuumstreamer_lib.sh`, `vacuumstreamer_boot.sh`, `go2rtc_launch.sh`, `video_monitor_launch.sh`, `camera_wake.sh`, `camera_supervisor.sh`, `camera_ctl.sh`, `mic_gain_ctl.sh`, `recorder_quality_ctl.sh`, `http_bridge.sh`, `https_proxy.sh`, `https_cert_install.sh`, `https_cert_state.sh`, `lan_firewall.sh`, and `https_proxy.Caddyfile`. `tools/` in that repository holds the backup, build and gated deploy scripts
- `/data/vacuumstreamer/vacuumstreamer.conf`, installed once and never overwritten by later deployments

### Runtime switches

`vacuumstreamer.conf` holds `CAMERA`, `CAMERA_MODE` (`on_demand` or `always`), `CAMERA_IDLE_SECONDS` (default 180), `CAMERA_LOGIN` (default off), `TTS`, `MAP_MANAGEMENT`, `HTTP_BRIDGE`, `HTTP_BRIDGE_ALLOW` (default `any`), `HTTPS_PROXY` (default `off`), and `LAN_FIREWALL` (default `off`). The file is parsed, never executed. The boot script and the plugin both read it, and a switched-off capability is not registered. Reboot after changing a switch; `HTTP_BRIDGE_ALLOW` is read on every bridge request and needs no reboot. Deployed values as of 2026-11-06: `HTTP_BRIDGE=off` (bridge retired), `HTTPS_PROXY=on`, `LAN_FIREWALL=on`, `CAMERA_MODE=on_demand`, and `CAMERA_LOGIN=on`; `HTTP_BRIDGE_ALLOW=192.168.1.106` is kept but unused.

### Camera lifecycle

- go2rtc runs while the camera is on. Its video source is `echo:/data/vacuumstreamer/camera_wake.sh`, which starts `video_monitor` when a viewer connects and returns `tcp://127.0.0.1:6969`.
- `camera_supervisor.sh` checks every 5 s. It restarts go2rtc with backoff, stops `video_monitor` after `CAMERA_IDLE_SECONDS` without a viewer, keeps it running with `CAMERA_MODE=always`, and restarts it, escalating to KILL, when a connected stream receives no video for 20 s. An idle check starts only two `pidof` processes.
- `camera_ctl.sh start|stop|status` is what Valetudo calls. `stop` pauses the camera until `start` or a reboot, even while a viewer retries.
- Logs go to `/tmp/vacuumstreamer.log` and runtime state to `/tmp/vacuumstreamer/`.
- Run the script tests with `sh test/run_tests.sh dash` in the native repository.

### Camera login

`CAMERA_LOGIN=on` protects go2rtc's API and RTSP with credentials that go2rtc reads through `CREDENTIALS_DIRECTORY` from `/data/vacuumstreamer/credentials/GO2RTC_USERNAME` and `GO2RTC_PASSWORD`. The directory must be mode 700 and the files 600; values may use letters, digits, `.`, `_`, `~` and `-`, and the password needs at least 16 characters. Misconfigured credentials stop the camera instead of running it without a login. Requests from the robot itself are not challenged. The native README covers setup and client URLs.

### Duststreaming (upstream, unrelated)

Since the 2026-09-17 upstream sync, Valetudo Options shows a "Camera Streaming" toggle ("See what your robot sees"). This is upstream's own **Duststreaming** feature, added in `90dc810c`, and it shares no code with VacuumStreamer's camera:

| | VacuumStreamer's camera | Duststreaming |
|---|---|---|
| Capture | Dreame's own `video_monitor` vendor binary, intercepted via the `vacuumstreamer.so` LD_PRELOAD shim | A separate `duststreamer` binary (gstreamer, not included) reimplements capture from scratch, talking directly to the camera hardware per SoC platform (`dreame_mr813` among others, `LinuxDuststreamingCapability.js`) |
| Where it runs | Separate processes (`video_monitor`, `go2rtc`), isolated from Valetudo, both at Valetudo's own nice level since the fix above | `duststreamer` → UDP → straight into Valetudo's own Node process, which `res.write()`s every frame to every subscriber itself (`DuststreamingCapabilityRouter.js`) -- its video load is inseparable from Valetudo's own event-loop responsiveness |
| Output | go2rtc: RTSP, WebRTC, HLS, API | One raw MPEG-TS HTTP stream |
| Login | Dedicated go2rtc credentials (`CAMERA_LOGIN`) | None of its own -- rides entirely on Valetudo's Basic Auth, which is on on this robot |
| Enabling it | On by default, part of the product | Manual binary install plus a mandatory ethics/privacy warning dialog every time, and a one-way "delete the binary" killswitch |

Its driver can hard-lock the kernel on some platforms (`MEMORY.md` Open Work item 13), which is why the UI gates it behind that warning and manual install, and why this project leaves it off. Do not enable it, and do not confuse a question about "the camera" with this feature -- ask which one is meant if it's unclear.

## Security Review Status

The Codex Security Deep Scan started on 2026-08-08 against source commit `706d43ff0c41c34523488dac1e60abac3a11b83d` after its configuration preflight passed. The Python helper issue was resolved by setting `PYTHON = "/opt/homebrew/bin/python3"` in the Codex `shell_environment_policy.set` configuration.

The scan did **not** complete. Its repeated discovery command dispatched 17 independent discovery sessions; 10 results were accepted and seven sessions were canceled. The coordinator then terminated discovery after three consecutive workers hit the account usage limit. No successful terminal discovery handoff was accepted, and centralized validation, attack-path analysis, canonical draft recording, completion, and generated `report.md` never ran. Partial candidate artifacts are discovery evidence only: do not treat them as validated findings or as evidence that the repository has no findings.

The original logical scan is stopped and cannot be finalized as a canonical Deep Scan: its temporary scan directory was cleaned up and its coordinator state is lost.

Salvage recovery on 2026-08-13 found that one repository-wide discovery pass had completed its full 955-file, roughly 99,518-line coverage ledger and retained ten plausible candidates: secret-bearing log exposure, runtime environment disclosure, four voice-pack SSRF variants, VacuumStreamer TTS shell injection, MCP plaintext Basic Auth, MCP response-body resource exhaustion, and an updater trust/checksum weakness. None has been validated or assigned a severity.

A focused salvage-validation pass against `706d43ff` began the same day. It classifies each candidate by attacker-controlled source, reachable sink, missing control, product boundary, and impact, with bounded tests planned for the TTS command construction and MCP behaviors. It paused before writing any salvage artifact, validation receipt, or report.

On 2026-09-14 through -16 all ten candidates were assessed by hand against current source. That review is recorded in `/Users/mattjoslin/Documents/ValetudoBackups/valetudo_secrets_20260916/DEPLOY_RECORD.txt` and is not a canonical scan result:

- **Fixed and deployed:** the secret-bearing log exposure (`77efd541`; the miIO cloud and local secrets and the handshake token are no longer logged), the runtime environment disclosure (`4656a38e`; secret-shaped keys are redacted from `/runtime/info`), and the VacuumStreamer TTS shell injection (plugin `cd18818`, which runs TTS without a shell)
- **Fixed on the Mac only:** MCP response-body resource exhaustion (`b8e5cdd9`; bodies capped at 10 MiB)
- **Assessed, not changed:** the four voice-pack SSRF variants. The robot does fetch an admin-supplied URL, but on this flat LAN it gives an attacker no reach they lack already.
- **Fixed on the Mac 2026-09-28:** MCP plaintext Basic Auth, first assessed as documented design (PR #24: verified HTTPS or a robot-terminated tunnel only)
- **Assessed, not a bug:** the updater trust weakness (SHA-256 checked against a manifest from `api.github.com`; code signing is absent)

A new Standard or Deep Scan would give a canonical result. Since 2026-11-07 the owner treats that as optional: the scoped review below and its approved fixes are complete.

**2026-11-03 Standard scan, interrupted.** Codex thread `01a199ac…` started a Codex Security Standard scan (scan `3d9ec45a…`) against parent `b1f9291d` and plugin `179b4ed`; it stopped at the Codex usage limit with the plugin fully reviewed and the rest of the parent and the native companion not reviewed. Claude Code validated its three candidates:

- **miIO local socket (medium, fixed and deployed 2026-11-04 as `miio1103`).** Upstream `MiioValetudoRobot` bound the local miIO UDP socket on all interfaces (`0.0.0.0:40336` on the robot, no firewall), `MiioSocket` adopted every datagram's sender as its peer, and `Codec` accepts an empty bad-checksum packet as a new token. A LAN device could therefore take over the firmware connection and, with a reply id such as `__proto__`, throw an uncaught exception that shuts Valetudo down; Basic Auth and the Caddy allowlist do not cover it. The fork now binds that socket to `127.0.0.1` when the robot address is loopback, drops datagrams from any other peer, and matches pending requests by own keys only. These are marked "Fork change" in the two upstream files; drop them once upstream fixes the issue. On the robot the socket now shows as `0100007F` (127.0.0.1) in `/proc/net/udp`. On 2026-11-05 the owner decided not to post an upstream report for now; the final text is kept privately.
- **Map import memory (low, plugin #16, deployed in `miio1103`).** Imports unpacked up to 512 MiB into RAM-backed `/tmp`; now 64 MiB, unpacked under `/data`.
- **`play_file` path (low, plugin #16, deployed in `miio1103`).** Any existing path was played as root; now confined as described under Text to speech.

**2026-11-04 manual review, not a canonical scan.** Claude Code reviewed the native companion, the fork-specific parent code, and everything reachable from the LAN without Basic Auth, at parent `7424940e`, plugin `5ccddae`, native `ac4645f`. It used source tracing, disassembly of the deployed capture shim, and read-only robot checks; no exploit code or crafted traffic. Result: one high, two medium and five low confirmed findings, plus four unverified items, one of which needs an owner check on the router first. All eight confirmed findings have now had their approved fix deployed (below); the go2rtc one is partial by the owner's choice. Because this repository is public, the details of anything not yet fixed, including the unverified items and what remains in the capture shim and in go2rtc and dropbear, stay private in `~/Documents/ValetudoBackups/maintenance_20261104/security-review-20261104.md`. Move them here as each fix is deployed. The plugin and the items assessed above were not reopened. No canonical scan result exists; another full scan is optional.

- **Capture port (high, fixed and deployed 2026-11-05 as `sec1105`, native #24).** The capture shim listened on TCP 6969 on all interfaces with no login, and the robot's IPv4 firewall is empty. While `video_monitor` ran, any LAN device could read the raw video without go2rtc's login, Basic Auth or the Caddy allowlist, and a connected client counted as a viewer, so capture never reached its idle stop. It was IPv4 and video only, and couldn't start capture while the camera was idle. The shim now binds `127.0.0.1`, where go2rtc already connected. `/proc/net/tcp` on the robot shows `0100007F:1B39` during capture. Other shim issues, now reachable only from code already on the robot, are in the private review and were left as they are by the owner's decision.
- **`body-parser` (medium, deployed in `sec1105`, parent #56).** [GHSA-27r3-jxmh-p828](https://github.com/advisories/GHSA-27r3-jxmh-p828) covers versions before 2.4.0, and says neither authentication nor a matching route is needed. `express.json()` runs ahead of the external-access check and Basic Auth, so the advisory's outcome here was Valetudo shutting down. The watchdog restarts it, but a docked robot then has no map until a reboot. Now 2.4.0. It wasn't exercised, by the owner's decision; this is verified by installed version and the existing tests.
- **`compression` (low, deployed in `sec1105`, parent #56).** [GHSA-vc2v-76pw-4v95](https://github.com/advisories/GHSA-vc2v-76pw-4v95): aborted compressed responses leak zlib memory. Now 1.8.2.
- **go2rtc API (medium, partly fixed, deployed 2026-11-06 as `lan1105`, native #26).** go2rtc's login is HTTP Basic with no TLS, Home Assistant sent it across the LAN, and with it go2rtc's API can run commands as root on the robot. The API now binds loopback, where the robot's own callers already were, and HA's still image URL was removed. RTSP stays on the LAN and the password still crosses it, by the owner's choice, so a captured password gives video but no longer root.
- **SSH password login (low to medium, deployed in `lan1105`).** Dropbear offered root password login. It now runs with `-s` through the firmware's own switch; a standard client sees only `publickey`, and HA's key still works.
- **Port 80 and the Caddy allowlist (low, deployed in `lan1105`).** Valetudo also answered on port 80 to the whole LAN, so a client refused by Caddy could reach the same login unencrypted, and the allowlist wasn't a real boundary. `LAN_FIREWALL=on` drops TCP 80 on `wlan0`. Caddy and SSH tunnels use loopback and aren't affected.
- **UDP 54321 (low, firmware, deployed in `lan1105`).** The firmware's `miio_client` listens on all interfaces, outside Basic Auth and Caddy, and accepts commands encrypted with the device token. `LAN_FIREWALL=on` drops it on `wlan0`; Valetudo reaches it over loopback.
- **IPv6 (deployed in `lan1105`).** This kernel can't filter IPv6, so `LAN_FIREWALL=on` turns IPv6 off on `wlan0`, which removes that path to every listener whatever the router does.
- **`deploy_binary.sh` (low, fixed on the Mac in native #26).** An artifact whose path wasn't in the package's seal skipped the comparison. Its path and hash must now both be in the seal.

### Exposures found 2026-09-13

These are confirmed from source and configuration, separate from the scan candidates above. The first two have been mitigated on the robot:

- **Mitigated 2026-09-15 by `CAMERA_LOGIN=on`.** While `CAMERA_LOGIN=off`, go2rtc's API on port 1984 is open to the LAN. `POST /api/config` rewrites go2rtc's configuration, which can add command-running sources, and `/api/restart` applies it, so any device on the network could run commands as root on the robot. The login was verified against a local go2rtc 1.9.9 build: 401 without or with wrong credentials, 200 with them, and no secret in `/api/config` or process arguments.
- **Closed 2026-09-24 by `HTTP_BRIDGE=off`** (nothing listens on 6971). Earlier: **Partly mitigated 2026-09-14 by `HTTP_BRIDGE_ALLOW=192.168.1.106`; other clients get 403.** The port 6971 HTTP bridge (`tts_handler.sh`) has no authentication and can drive the robot, start cleaning and reset consumables. `HTTP_BRIDGE=off` disables it once Home Assistant no longer needs it (MEMORY.md Open Work).
- **Closed 2026-09-24:** Valetudo Basic Auth is enabled (see Current Deployed Baseline).

## Agent Session History

Work on this repository has happened in Codex threads in VS Code and, since 2026-09-13, in Claude Code. Before continuing earlier work, find the newest session rather than assuming these docs are current:

- Codex transcripts: `~/.codex/sessions/YYYY/MM/DD/rollout-<timestamp>-<session-id>.jsonl`
- Codex thread names: `~/.codex/session_index.jsonl`
- Claude Code transcripts: `~/.claude/projects/-Users-mattjoslin-Documents-GitHub-Valetudo/`

Find relevant sessions by searching transcripts for this repository path, then order them by file modification time. A resumed Codex thread keeps its original date directory, so the directory date is not its last-activity date, and some threads are opened in this workspace without any messages. As of 2026-11-08 the latest working session is Claude Code `9a8097f9-e30d-4e46-ad55-767923c7eda3`: it read the boot observer's results, reconciled these docs with the newer sessions, then built and sealed `urls1108` and verified the deployment the owner ran. Before it, Codex thread `01a1b345-65f2-7462-9179-da8cf9cc1bd9` ("Valetudo Review post-deploy items") rechecked the `lan1105` items read-only, wrote to the private review only, and produced the continuation prompt. Before that, Claude Code `055d82c9-55af-462b-8807-ad14f0d26d80` worked the `lan1105` open items (firewall test flush, rollback file check, plugin #17, boot-wake observer). Before it, Claude Code `57a576df-83cd-4cf3-9b02-7c93d9f8391a` finished the three owner-approved security fixes (native #24, parent #56), built and sealed the `sec1105` package, verified the deployment the owner ran that evening, fixed the tool mode that interrupted it (native #25), built and sealed the `lan1105` package (native #26), then verified the deployment the owner ran on November 6. It took over from Codex thread `01a1a9e7-752b-7043-8ded-55c4718bac4e` ("Valetudo Fix approved security findings"), which stopped at the usage limit on 2026-11-05 at 04:15 UTC after the owner approved its Docker build; its image and uncommitted lockfile edits were checked and kept. Before it, Claude Code `d2ad6d8e-456b-4714-9c60-7d3f573ca588` checked the upstream miIO report against upstream master, ran the manual security review of the native companion and the parent, and prepared the read-only Home Assistant comparison for `miio1103`. Before it, Claude Code `0e037cab-8f07-47fb-a513-bbc06a5e9e9a` resumed Codex thread `01a199ac-4742-7662-9ce9-c476c3b760aa` ("Valetudo Continue fork maintenance") after its Standard security scan stopped at the usage limit, validated and fixed the three candidates (plugin #16, parent #52), built `db6adc04`, sealed the backup, verified the owner-run `miio1103` deployment, and drafted the upstream miIO report. That Codex thread had earlier merged upstream sync PR #49, built `c0fe6c1b`, sealed the backup, and verified the owner-run `sync1101` deployment. It follows Claude Code session `13ef4cf2-2ba8-4acc-92d0-36f65ee46b11`, which resumed Codex thread `01a19068-93c3-7881-87f8-a485ce249f5e` ("Valetudo Mammotion Check robot pages"), which stopped twice at the usage limit, merged native #22, diagnosed the U6 Pro Wi-Fi outage, checked the `followup1031` deploy the owner ran, and enabled the Quirks MQTT controls. Before it, the Codex thread verified the GUI in Chrome, merged plugin #14 and #15, native #20 and #21 and parent #45, built `eb8e6336`, sealed the backup, and installed the Home Assistant renewal-acceptance check. Its security scan never finished. Earlier, Claude Code session `60b8ac1a-9fbb-4dc4-94e5-d813cda59aa9` was the latest working session. It checked the `sync1025` deploy, found and fixed the Chrome camera bug (PR #36), merged plugin #10 and parent #35 and #36, and built and backed up `plugin1027`. The owner ran the deploys and the pruning. Before it, Claude Code session `f8cfc925-1796-4fa6-a26a-e71d63a76ebc` ("Valetudo upstream code review", 2026-10-24 → 10-25) merged plugin #9 and parent #32–#34 and opened plugin #10 and parent #35. Before that, Claude Code session `d3102980-8c62-48cd-9190-135d9078e749` (2026-09-28) resumed Codex thread `01a0e0b0-3272-7290-8551-d3c45198059d` ("Review HTTPS and auth paths"), which stopped at the 5-hour limit, and merged native #15 and parent #24 without deploying. Before those, Claude Code session `fd142e7e-a17c-4146-8a6f-87a6abd4e4a2` ("Merge plugin and native PRs", 2026-09-23 → 2026-09-25 UTC) merged native PRs #7-#11 and parent PR #21, deployed `native0924` and `preset0924`, repointed the HA mic and video-quality automations, retired the bridge, rotated the go2rtc password, and enabled Basic Auth. Before it, Claude Code session `1705630b-0612-4fa2-a5de-27d7c1f0f02f` (titled `Locate CLAUDE.md and MEMORY.md`, the same title as the Codex thread `01a0b13e-11be-7f41-9650-d172faf2e36c` that preceded it), which reviewed the Codex bridge-migration work, applied the Home Assistant polling cleanup, built and reviewed the mic-gain and recorder-quality replacements, and built the parent for deployment; two short Claude Code follow-ups (`592f661a-8b36-4b80-8305-42123929db32`, untitled, and `fd142e7e-a17c-4146-8a6f-87a6abd4e4a2`, "Merge plugin and native PRs") merged the PRs and checked deployment state. Titles are not unique across tools, so search by ID. `MEMORY.md` carries the handoff note and the deployment sequence.

## Development Rules

- Commit plugin changes first, then update and commit the parent submodule pointer.
- Keep parent integration hooks narrow and avoid copying plugin backend code into Valetudo core.
- Run plugin tests through the parent backend workspace because the plugin intentionally has no standalone package.
- Preserve safe filesystem allowlists and joystick zero-motion/disable fail-safes.
- Treat backup directories, firmware extracts, binaries, `.DS_Store`, keys, and credentials as local artifacts, not source files.
- Review `git status` in the parent, plugin, and native companion independently.
- Test robot shell scripts against BusyBox behavior, and run the native script tests under `dash`.
- Build deployment artifacts from a clean clone checked out detached at the deployed commit.
- A change to `vacuumstreamer.c` must update the pinned hash in the native `tools/install_shim.sh` in the same commit. Compare the rebuilt shim with the deployed one first: `NEEDED`, required `GLIBC` versions and disassembly, against a rebuild of the unchanged source.
- A new native runtime script must also be added to `NATIVE_SCRIPTS` in the native repository's `tools/lib.sh`, or `deploy_native.sh` never installs it. `test/run_tests.sh` checks that the scripts the plugin calls are listed.
- Shell scripts run under BusyBox ash, and dash is the test stand-in: do not use `$((10#$x))` (unsupported), `sed -i` (its argument differs between BSD and GNU/BusyBox sed), or plain arithmetic on user-supplied digits (a leading zero reads as octal; use `vs_strip_leading_zeros`).

## Upstream Synchronization

**2026-11-01 sync deployed as `sync1101`:** [PR #49](https://github.com/Chorty/Valetudo/pull/49) merged upstream through `06cfc72d` without conflicts as `c0fe6c1b`. The three commits add a Z60 model ID (`50de90ab`), accept negative miIO device IDs and cast them to uint32 (`209049bb`), and remove an outdated Q7 Max NAND note (`06cfc72d`). The fork's `ForcedGcPolicy`, secret redaction and plugin `179b4ed` remain unchanged. Five synthetic device-ID vectors passed parsing/caching/header checks, and the robot's current positive uint32 ID is preserved. Full CI and the clean detached ARM64 build passed (271 tests, zero pkg warnings); artifact SHA-256 `1353cd8ac17b4c513a3944f0b5d439bbf26ca2cbe6069c06464e45d0a1810d94`. Package `~/Documents/ValetudoBackups/valetudo_sync1101_20261101` is sealed (37 files re-verified), including fresh SSH, robot and hardware backups, the artifact and owner-run `DEPLOY_COMMANDS.sh`. See the [build and deployment handoff](docs/maintenance/2026-11-01-upstream-sync.md). The owner ran all three stages; the binary gate and 12/12 reboot gate passed. Post-deploy verification passed; `sync1101` is the current baseline. The owner chose to leave UniFi settings unchanged for now, so Wi-Fi work is deferred.

```bash
git fetch origin
git merge origin/master
```

In this checkout, `origin` is Hypfer's upstream and `fork` is Chorty's fork. Re-run lint, type checks, tests, production frontend build, and ARM64 packaging after every upstream integration.

`sync/upstream-2026-09-16` (`a959c53f`, merged as PR #11) merges upstream through `190816db` onto `master` `31480f89` and is deployed. Two conflicts were resolved: `ValetudoAppBar.tsx` keeps both imports, and `Valetudo.js` keeps `ForcedGcPolicy` instead of upstream `40e767de`. Upstream estimates resident code RSS once after startup, but on the L10S executable pages become resident over hours, so that trigger can re-arm every 2.5 s with no backoff. The pre-merge checks and on-robot results are in the deploy record: floor-material `vendorMapId` from `curid` is 221, `provideMapData` was migrated away, and the status flag is `none` while docked. Leave upstream's Duststreaming off: its driver can hard-lock the kernel. At the time of that upstream sync, the L10S `VACUUM_THEN_MOP` preset was missing from both branches because upstream had removed it in `e42adcb7`. Fork PR #21 re-added it on 2026-09-24; the owner rolled it out before a supervised cleaning, and a user-started cleaning verified the vacuum-then-mop sequence on 2026-10-03.

`sync/upstream-2026-10-24` (PR #33, deployed 2026-10-26) merges upstream through `69c60625` (release 2026.10.0) with no conflicts. Its one behavior change here: upstream `31bbc50c` removed the MQTT `interfaces` config, so Home Assistant and Homie are always on and the config migration deletes `mqtt.interfaces`. PR #34 then returned the fork to upstream's Express 5. The fork had been on Express 4 only because a nested path-to-regexp skipped upstream's ICU patch. With Express 5, unknown URLs get Valetudo's own 404 page again. Since PR #35, preset 3 lives in the plugin's `RobotOverrides.js`, so upstream changes to the L10S robot file no longer conflict with it.

## Known Harmless Warnings

- `unknown water grade` during AVA restart
- `misc tunables` noise already present upstream
