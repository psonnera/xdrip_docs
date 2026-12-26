::: info Note
Important changes with links to features.  
*Most releases contain new Crowdin translations, not mentioned in comments.* 
:::

<br>

| Release date and link                                        | Notes, Added Feature, etc.                                   |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [22nd Dec 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.12.22) | Libre readings from the sensor's first hour ([warm-up](./use/startsensor)) no longer stored when read by NFC or Bluetooth bridge, a playing missed reading (or other non-glucose) alert no longer stopped when glucose alerts are cleared, crash fixed when an alert is raised again after its sound finished |
| [18th Dec 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.12.18) | Experimental [Use TLS connection](./use/sync#use-xdrip-cloud) option of xDrip Sync now uses a secure WebSocket, meter reading no longer added again as a calibration when the home screen is rebuilt or reopened from recent apps, Libre history readings with errors discarded, Tasker plugin commands accepted from MacroDroid and "VOLUME vibrate only" fixed, extended home screen widget refreshed with each new reading |
| [11th Dec 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.12.11) | **[Use xDrip Cloud](./use/sync#use-xdrip-cloud) enabled by default** on new installations, experimental TLS connection option for xDrip Sync, Nocturne upload fixes (no more re-sent readings, deleting a treatment removes all its boluses and basal injections), new Libre 2 and Libre 2 Plus sensor type recognized, voice and watch treatment commands only accepted from xDrip itself, data table no longer shows an empty raw value |
| [ 5th Dec 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.12.05) | Companion app glucose unit detected automatically (no longer needs to match xDrip), new SiSensing [companion](./install/companion) app, confirmation before [disabling alerts](./use/alarms#snooze-alert) indefinitely, time of last reading in the persistent notification, sync and calibration fixes |
| [30th Nov 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.11.30) | New Sinocare [companion](./install/companion) app supported, readings forwarded by [LinkUpConnect](./install/libre2patch#linkupconnect) (and other apps broadcasting LibreLink data without naming xDrip) no longer dropped |
| [25th Nov 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.11.25) | Settings screen rebuilt on androidx (same settings), Dexcom Share now verifies TLS certificates and no longer logs credentials, update page shows version dates as YYYY-MM-DD |
| [21st Nov 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.11.21) | **New [Li3](./install/li3) data source** (direct NFC + Bluetooth collection), confirmation asked before importing settings from a settings wizard QR code, sync key and Tidepool token no longer written to logs |
| [20th Nov 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.11.20) | **[Bubble](./install/libreBT) bridge support discontinued**, MiniMed Mobile (EU) [companion](./install/companion) IoB read in all app languages |
| [13th Nov 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.11.13) | G7/ONE+ transmitter low battery warning threshold lowered, Health Connect [Manage permissions](./use/interapp#google-health-connect) falls back to the Health Connect app on Android 14+ |
| [ 9th Nov 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.11.09) | Health Connect heart rate from the initial 24h read no longer lost |
| [ 3rd Nov 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.11.03) | New transmitter firmware version recognized, G7/ONE+ transmitters advertising as DX04 accepted |
| [23rd Oct 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.10.23) | Longer default notification sound for non-glucose alerts, Health Connect crash loop fix, watch keypad save tick visible on round watches |
| [16th Oct 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.10.16) | Warning when selecting the Vibrate only or Silent [alert volume profile](./use/alarms#alert-volume-profile), which mute alerts even with Override Silent Mode |
| [10th Oct 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.10.10) | New Dexcom transmitter firmware recognized, internal library updates |
| [ 9th Oct 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.10.09) | [Alert priority](./use/alarms#alert-priority) reordered (sensor expiry above BlueReader, bad value alerts and reminders), log entry when an alert is silenced by silent mode, Web follower and Aidex readings identified in broadcasts, sync device list shows charging state, crash fixes |
| [ 2nd Oct 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.10.02) | **Diabeloop DBLG2** [companion app](./install/companion), [Nocturne](./use/cloud#nocturne) upload recovers from a rejected token, more robust alert sound fallback |
| [25th Sep 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.09.25) | [Other alerts](./use/alarms#alert-preferences) set to the phone's default ringtone now play the soft notification sound instead of the glucose alarm, crash fix in delta display, remaining Parakeet strings removed |
| [18th Sep 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.09.18) | **Parakeet retired**: Parakeet map, menu items, `Parakeet and Extra test features` and `Sync Parakeet Geolocation` settings removed, data source renamed `Wifi Wixel`; `Use ongoing notification channel` setting removed (always on), Wifi Wixel status row fix |
| [ 9th Sep 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.09.09) | **[Alerts rework](./use/alarms#alert-priority)**: only four notification channels, xDrip plays sound and vibration itself, higher-priority alerts preempt lower ones, [Vibrate on alert](./use/alarms#alert-preferences) for Other and Extra alerts, xDrip built-in default sounds; **[sensor expiry notifications on followers](./use/alarms#sensor-expiry-notifications)**; [1-min Inter-app broadcast](./use/misc#1-min-inter-app-broadcast) setting renamed and no longer needs engineering mode |
| [ 4th Sep 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.09.04) | **"640G / EverSense" data source renamed "Inter-app broadcast"**, treatment time entry rejects invalid hours/minutes |
| [29th Aug 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.08.29) | [CareLink follower](./install/carelinkfollow) fix: reported app version updated to 3.8.0, internal Parakeet/GCM code cleanup |
| [26th Aug 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.08.26) | [Nocturne](./use/cloud#nocturne) upload authentication fix, OB1 fix for lost readings with special pairing workaround, treatment entry warns on invalid time |
| [19th Aug 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.08.19) | **[Nocturne](./use/cloud#nocturne) uploader** — upload to Nocturne, the Nightscout Foundation's successor to Nightscout |
| [14th Aug 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.08.14) | [Pebble Trend Clay](./smartwatch/pebble) crash fixes on Aplite and Gabbro/Round models, background service start guard |
| [ 8th Aug 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.08.08) | **[Pebble Trend Clay watchface](./smartwatch/pebble) now supports all Pebble models** (full color on newer watches), Wear OS crash loop fix, follower collector status fix |
| [ 5th Aug 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.08.05) | **GlucoRx Vixxa** companion app, Tidepool keeps session on transient network errors |
| [ 2nd Aug 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.08.02) | Internal cleanup: androidx PreferenceManager migration, OkHttp/Retrofit library updates |
| [19th Jul 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.07.19) | Nightscout follower status page tidy-up; insulin bolus profile fix |
| [15th Jul 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.07.15) | Notification channel fixes following Android 7 retirement    |
| [12th Jul 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.07.12) | **Android 7 (Nougat) support retired** — minimum is now Android 8.0; foreground collector and notification channels now always on, "large number icon" removed |
| [ 8th Jul 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.07.08) | OB1 transmitter MAC caching fix, new G5/G6 firmware version recognized |
| [ 3rd Jul 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.07.03) | Nightscout follower: self-healing skip after HTTP errors, Juggluco emulator compatibility fixes |
| [ 1st Jul 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.07.01) | **Nightscout follower rework**: uploader battery/charging status, pump battery priority, capped backfill |
| [24th Jun 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.06.24) | mg/dL to mmol/L conversion factor fix                        |
| [17th Jun 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.06.17) | Fix newly-started sensor row overwritten by stale stop ack   |
| [13th Jun 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.06.13) | **SiSensing Eco China** companion app, trust user-installed CA certificates, more accurate missed reading alert |
| [ 2nd Jun 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.06.02) | OB1 multi-threaded stability improvements for newer Android  |
| [27th May 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.05.27) | **Gradle 8 / Java 17 build update**                          |
| [ 6th May 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.05.06) | More prominent extra alerts, daily job runs on mobile too    |
| [29th Apr 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.04.29) | Contour Next meter: read only last measurement                |
| [22nd Apr 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.04.22) | Bluetooth cleanup                                             |
| [ 5th Apr 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.04.05b) | b - TxIdHelper UI improvements                                |
| [ 5th Apr 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.04.05) | **TxIdHelper** feature added, allow larger APK                |
| [ 1st Apr 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.04.01) | Dexcom Share migrated to Retrofit 2 / OkHttp3                |
| [27th Mar 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.03.27) | Improved backfill, home screen display with no sensor        |
| [25th Mar 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.03.25) | CareLinkFollow and other HTTP clients migrated to shared OkHttpClient |
| [19th Mar 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.03.19) | Continued OkHttp2 to OkHttp3 migration (SendFeedback, QR code, WixelReader, WebAppHelper) |
| [15th Mar 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.03.15b) | b - Manifest permission fix                                   |
| [15th Mar 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.03.15) | **AoD chip style notification**, shared OkHttpClient introduced |
| [ 6th Mar 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.03.06) | Detect Libre sensor type from extended patch info, new auto-update setting |
| [ 1st Mar 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.03.01) | **NightLite** feature, improved Libre 2/3 patch info detection |
| [25th Feb 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.02.25) | Status page cleanup, proximity margin respects sample period |
| [18th Feb 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.02.18) | Dex collection: add BLE manager, one-minute interval option   |
| [13th Feb 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.02.13) | Dex collection: alternate connection strategy, disallow future timestamps |
| [11th Feb 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.02.11) | **NovoPen** improvements                                       |
| [30th Jan 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.01.30) | Glucose colors on lock screen, hard reset UI improvements     |
| [25th Jan 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.01.25) | Extended home screen widget with previews                     |
| [18th Jan 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.01.18) | New G7 firmware support                                        |
| [ 9th Jan 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.01.09) | Notification file URI and number parsing fixes                |
| [ 7th Jan 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.01.07) | IoB from German MiniMed Mobile EU companion app                |
| [ 4th Jan 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.01.04) | OB1 update, Pebble SDK update                                  |
| [ 3rd Jan 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.01.03b) | b - Tidepool refresh token handling fixes                      |
| [ 3rd Jan 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.01.03) | Auto Y-axis pan                                                |
| [31st Dec 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.12.31) | Invalid BG value filtering, per-channel update check frequency |
| [29th Dec 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.12.29) | Amazfit library moved to local storage, GluPro ignore out-of-range values |
| [24th Dec 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.12.24) | Additional graph logging                                       |
| [22nd Dec 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.12.22) | Dream settings page fix                                        |
| [21st Dec 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.12.21) | Library updates                                                 |
| [20th Dec 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.12.20) | Y-panning merge revert/fix                                     |
| [19th Dec 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.12.19b) | b - Status null pointer fix                                    |
| [19th Dec 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.12.19) | **GluPro Glucose Profile SmartGuide** collector added           |
| [18th Dec 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.12.18) | Y axis auto range control                                      |
| [17th Dec 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.12.17) | **Smart 2 Brazil** support, MiniMed Mobile EU companion IoB, Bluetooth watchdog timer list |
| [13th Dec 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.12.13) | **Diaexpert sensor** support, forecasted low critical note font color option |
| [10th Dec 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.12.10) | G7 battery level and notification, 24-hour format support      |
| [ 7th Dec 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.12.07) | Fix Pebble watchface install                                    |
| [ 6th Dec 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.12.06) | Pebble connection check cleanup                                 |
| [ 2nd Dec 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.12.02) | Libre2 source info identifier added to OOP-processed readings  |
| [28th Nov 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.11.28) | Home screen start time window fix                               |
| [26th Nov 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.11.26) | **LinX Vista** sensor support                                   |
| [22nd Nov 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.11.22) | Edit Alert: handle invalid numbers better                        |
| [12th Nov 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.11.12) | **Glucotech companion app**, Pebble installer fix, Statistics customization |
| [ 5th Nov 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.11.05) | OB1 calibration state fix, Tidepool handling update              |
| [ 1st Nov 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.11.01) | Reminders null adapter fix, crash reporter update                |
| [29th Oct 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.10.29) | Tidepool uploader queue, reminders receiver fixes                |
| [15th Oct 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.10.15) | G7 raw log exclusions, string/translation improvements           |
| [ 4th Oct 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.10.04) | Companion app IoB reporting fix when CV is empty                 |
| [26th Sep 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.09.26) | **Vitatok companion app**, new Libre sensor support               |
| [19th Sep 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.09.19) | Font settings, improved alert edit strings, links to guides on main page |
| [ 5th Sep 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.09.05) | **Standalone Simplera CGM** support, wake workaround for Realme  |
| [29th Aug 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.08.29) | Statistics time period label, override silent mode fix           |
| [16th Aug 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.08.16) | **Equil G companion app**, Override Silent Mode                  |
| [ 8th Aug 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.08.08) | Compact persistent notification                                  |
| [25th Jul 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.07.25) | **OB1 Pair Keeper** feature added                                 |
| [16th Jul 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.07.16) | **Libre 2 Plus** sensor age, follower chime menu update           |
| [ 4th Jul 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.07.04) | Retired Parakeet alerts, Dex share 24-hour backfill               |
| [20th Jun 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.06.20) | xDrip Sync Follower Source Wizard                                 |
| [17th Jun 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.06.17) | Tidepool new authorization only, xDrip Sync Follower missed reading alert fix |
| [ 3rd Jun 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.06.03) | G7 txid handling improvements                                     |
| [23rd May 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.05.23) | Forecast low threshold setting                                    |
| [ 9th May 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.05.09) | Update-available notification                                     |
| [30th Apr 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.04.30) | Update mechanism load balancing                                   |
| [25th Apr 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.04.25) | Upload treatments to all configured sites                         |
| [15th Apr 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.04.15) | **CamAPS Canada** companion app, **G4/G5 retired**, iCan companion package update |
| [ 3rd Apr 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.04.03) | **iCan companion app**                                            |
| [26th Mar 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.03.26) | Consistent Nightscout upload failure notification/logging          |
| [23rd Mar 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.03.23) | Sensor session consistency fixes                                   |
| [12th Mar 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.03.12) | Standalone sensors moved to Cloud servers, OB1 persistence improvements |
| [11th Mar 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.03.11) | Missed readings alert sound                                        |
| [18th Feb 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.02.18b) | b - Pasta companion app fix                                        |
| [18th Feb 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.02.18) | **Pasta companion app**                                            |
| [14th Feb 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.02.14) | Carelink follow US fix                                       |
| [ 7th Feb 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.02.07) | Web follow fix                                               |
| [31st Jan 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.01.31) | Eversense 365 US Companion app, Libre 2 direct identified for AAPS |
| [28th Jan 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.01.28) | Fixed always on display center bottom                        |
| [24th Jan 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.01.24) | Fixed sensor start/age in status                             |
| [18th Jan 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.01.18) | Carelink follow fix                                          |
| [7th Jan 2025](https://github.com/NightscoutFoundation/xDrip/releases/tag/2025.01.07) | G6 broadcast typo                                            |
| [31st Dec 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.12.31) | Database cleanup fix, retire sensor location input           |
| [17th Dec 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.12.17) | Fix battery for followers, hide NS URL                       |
| [26th Nov 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.11.26) | Carelink follow fix                                          |
| [17th Nov 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.11.17) | dB size in status                                            |
| [15th Nov 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.11.15) | Switches short text, persistent high values check            |
| [8th Nov 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.11.08) | Interapps visual changes, companion **Aidex, Ottai Tag**, BlueJay updates |
| [3rd Nov 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.11.03) | Hide Sync key, silent Sync chunks upload in logs             |
| [29th Oct 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.10.29) | Cleanup, lower voltage B, **Ottai Sens** companion           |
| [11th Oct 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.10.11) | Persistent high alerts customizable, more companion G6 apps  |
| [27th Sep 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.09.27) | Companion fixes, remove restart for G7, 1+, Dex share cleanup |
| [19th Sep 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.09.19) | Carelink messages                                            |
| [17th Sep 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.09.17) | This is a latest **Release**                                 |
| [16th Sep 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.09.16) | Share button, Sync reconnect, NFC background enable          |
| [15th Sep 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.09.15c) | c - **[xDripCloud](./use/sync#use-xdrip-cloud)** for xDrip Sync |
| [15th Sep 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.09.15b) | b - xDripCloud                                               |
| [15th Sep 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.09.15) | xDripCloud, BlueJay                                          |
| [4th Sep 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.09.04) | GCM reworks                                                  |
| [31st Aug 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.08.31) | New Dex device/FW                                            |
| [30th Aug 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.08.30) | **Stelo** companion app                                      |
| [26th Aug 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.08.26) | Internal fixes                                               |
| [7th Aug 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.08.07) | OB1 provide BG with err 7, fix sensor expiry alert decimals  |
| [2nd Aug 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.08.02) | QR code from file, save logs                                 |
| [23rd Jul 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.07.23) | **xDrip Sync rework** for GCM API shutdown                   |
| [17th Jul 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.07.17) | G7 backfill                                                  |
| [28th Jun 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.06.28) | Cleanup retired settings, Nightscout calibrations backfill   |
| [25th Jun 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.06.25) | Microtech **Aidex** companion app, Wear OS complications     |
| [11th Jun 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.06.11) | Add more Libre SN, remove stop G7                            |
| [ 1st Jun 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.06.01) | Removed G5, Cleanup                                          |
| [29th May 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.05.29) | Android 15 compatibility                                     |
| [28th May 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.05.28) | New G7 FW                                                    |
| [22nd May 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.05.22) | Wake workaround list update, BlueJay U updates               |
| [15th May 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.05.15) | Ascending volume fix, X axis scale with predictions          |
| [12th May 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.05.12) | Cleanup, BT disconnection detection fix, delete alert confirmation |
| [19th Apr 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.04.19) | Ascending volume limit to medium                             |
| [ 9th Apr 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.04.09) | Companion app for Dexcom One+                                |
| [ 7th Apr 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.04.07) | Smart alerting thresholds, Dex start time                    |
| [27th Mar 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.03.27) | Cleanup G7 status                                            |
| [10th Mar 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.03.10) | OB1 backfill beyond start, remove battery for G7             |
| [ 6th Mar 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.03.06) | **Simplera** as companion app, dot size                      |
| [ 5th Mar 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.03.05) | Download treatments only NSFollow, fix G7 identification     |
| [24th Feb 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.02.24) | No need to start G7, download NS treatments from xDrip       |
| [20th Feb 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.02.20) | Increase AAPS status line length                             |
| [17th Feb 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.02.17) | Stop G7 only in eng mode                                     |
| [15th Feb 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.02.15) | NFC scan fix Android 14                                      |
| [14th Feb 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.02.14) | Add ONE+                                                     |
| [ 7th Feb 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.02.07) | AOD improvements, no stop G7                                 |
| [16th Jan 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.01.16) | **Eversense**. Broadcast compatibility for older AAPS versions |
| [13th Jan 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.01.13b) | b - Eversense                                                |
| [13th Jan 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.01.13) | Add Eversense to Companion app. Improve broadcast compatibility |
| [ 10th Jan 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.01.10) | Plugin fix get intercept.                                    |
| [ 5th Jan 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.01.05) | Keep BT on for airplane mode.                                |
| [ 2nd Jan 2024](https://github.com/NightscoutFoundation/xDrip/releases/tag/2024.01.02) | Fix cal for native sensors stop                              |
| [23rd Dec 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.12.23) | Update status pages                                          |
| [16th Dec 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.12.16) | [Quick start guide](https://github.com/NightscoutFoundation/xDrip/blob/master/Documentation/Quick_Start.md). Adding **CareSens Air** |
| [15th Dec 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.12.15) | G7 fixes. Insulin list                                       |
| [11th Dec 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.12.11) | IPv6. Sync with upstream AndroidX                            |
| [ 7th Dec 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.12.07) | G7 data table, expiry. AndroidX migration                    |
| [ 5th Dec 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.12.05) | CareLink fixes. Notification channel fix                     |
| [29th Nov 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.11.29) | CareLink follower fix and optimization                       |
| [28th Nov 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.11.28) | History 1 min. G7 24h backfill. CareLink auth.               |
| [21st Nov 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.11.21) | G7: no initial calibration, warmup and firmware updates. Android lib 28 |
| [14th Nov 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.11.14) | Update Health Connect for Android 14                         |
| [ 7th Nov 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.11.07) | New G7 firmware                                              |
| [ 4th Nov 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.11.04) | New insulin types                                            |
| [24th Oct 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.10.24) | Companion app delay, backup options Wi-Fi only               |
| [17th Oct 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.10.17) | G6 raw timestamp block, Oppo in wake workaround list         |
| [ 8th Oct 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.10.08) | CareLink follow reCaptcha and token refresh                  |
| [ 6th Oct 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.10.06) | Mod TX hard reset                                            |
| [24th Sep 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.09.24) | Remove G5 setting, update toast message                      |
| [23rd Sep 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.09.23) | Companion app fixes, new Tidepool authentication             |
| [ 8th Sep 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.09.08) | Aidex broadcast fix                                          |
| [27th Aug 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.08.27) | Companion app filter improvement                             |
| [26th Aug 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.08.26) | Repeating values check                                       |
| [23rd Aug 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.08.23) | Companion app filter improvement                             |
| [19th Aug 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.08.19) | Carelink login error                                         |
| [18th Aug 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.08.18b) | b - Companion app filter improvement                         |
| [18th Aug 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.08.18) | Companion app additional packages                            |
| [10th Aug 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.08.10) | Emergency assist on lower value                              |
| [30th Jul 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.07.30) | Code cleanup                                                 |
| [16th Jul 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.07.16) | OB1 always enabled                                           |
| [13th Jul 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.07.13) | Omnipod companion app, Carelink follower new countries       |
| [ 8th Jul 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.07.08) | WebService http, mock data source                            |
| [ 6th Jul 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.07.06) | Companion Omnipod app support                                |
| [ 2nd Jul 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.07.02) | OB1 fix                                                      |
| [ 1st Jul 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.07.01) | OB1 fix, IoB in Pebble, TX days for mod TX                   |
| [29th Jun 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.06.29) | CareLink server authentication change                        |
| [28th Jun 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.06.28) | CareLink follow server change                                |
| [24th Jun 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.06.24) | Don't start G6 without connectivity                          |
| [17th Jun 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.06.17) | Silent NS upload notification, device status improvements    |
| [15th Jun 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.06.15) | Min SDK version 23                                           |
| [ 9th Jun 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.06.09) | Libre patched data source [smoothing options](./install/libre2patch#smoothing) |
| [ 8th Jun 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.06.08) | Libre filtering, NS upload error message clear               |
| [26th May 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.05.26) | Carelink follow updates                                      |
| [25th May 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.05.25) | Add newer Libre 2 EU (requires new OOP2)                     |
| [23rd May 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.05.23) |                                                              |
| [ 14th May 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.05.14) | Carelink follower update, large values filtering,            |
| [ 3rd May 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.05.03) |                                                              |
| [ 2nd May 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.05.02) | Import sounds default to off                                 |
| [24th Apr 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.04.24) | Fix glucose meter broken scanning                            |
| [23rd Apr 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.04.23) | Remove G4                                                    |
| [22nd Apr 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.04.22) | New G6 firmware, add G7                                      |
| [20th Apr 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.04.20) |                                                              |
| [17th Apr 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.04.17) |                                                              |
| [16th Apr 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.04.16) |                                                              |
| [13th Apr 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.04.13) | Filtering is default,                                        |
| [11th Apr 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.04.11) | Add insulin types                                            |
| [10th Apr 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.04.10) |                                                              |
| [ 8th Apr 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.04.08) | OB1 is default, linear ascending volume                      |
| [ 7th Apr 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.04.07) | Add Carelink pump status, Samsung workaround detection for more vendors |
| [28th Mar 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.03.28b) | b - Fix G6 Tx connected logic                                |
| [28th Mar 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.03.28) | IoB to WatchDrip+, don't start G6 if Tx not connected, QR codes handling update |
| [23rd Mar 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.03.23) | Removed old logs, set wake workaround for all brands         |
| [15th Mar 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.03.15) | Plugin interface and keks library                            |
| [ 6th Mar 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.03.06) | [Y axis manual scale](./use/display#y-axis) |
| [26th Feb 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.02.26) | Add support for MM using [OOP2 on wear app](./smartwatch/wear#standalone-collector-mode) |
| [23rd Feb 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.02.23) | Samsung workaround renamed                                   |
| [20th Feb 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.02.20) | Added NS SDK                                                 |
| [15th Feb 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.02.15) | 1 minute readings in engineering mode                        |
| [11th Feb 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.02.11) | Add [sensor expiry notification](./use/alarms#sensor-expiry-notifications) and limit BG to 400 |
| [ 8th Feb 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.02.08) | Oneplus as below                                             |
| [ 7th Feb 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.02.07) | MIUI 13+ android non-compatibility workaround                |
| [ 6th Feb 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.02.06) | [Wake screen](./use/alarms#wake-screen) and [flashlight](./use/alarms#use-camera-light) alerts |
| [ 2nd Feb 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.02.02) | Newer Libre 14 days US support (need new [OOP2](./use/OOP#oop2)) |
| [ 1st Feb 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.02.01) |                                                              |
| [28th Jan 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.01.28) | Add support for kotlin                                       |
| [27th Jan 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.01.27) |                                                              |
| [26th Jan 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.01.26) | Tidepool new authentication                                  |
| [18th Jan 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.01.18) | Database import fix                                          |
| [17th Jan 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.01.17) | Companion app extra info                                     |
| [16th Jan 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.01.16) |                                                              |
| [12th Jan 2023](https://github.com/NightscoutFoundation/xDrip/releases/tag/2023.01.12) | Plugin for new One                                           |
| [24th Dec 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.12.24) | Fix for devices without Google Play services                 |
| [ 9th Dec 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.12.09) | Iob display fix                                              |
| [ 5th Dec 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.12.05) | Minimed mobile [companion app](./install/companion)        |
| [27th Nov 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.11.27) | [Google Health Connect](./use/interapp#google-health-connect) |
| [16th Nov 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.11.16) | Aidex fix                                                    |
| [15th Nov 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.11.15) | Disable engineering mode sound and vibration warning         |
| [ 8th Nov 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.11.08) | Guardian [companion app](./install/companion)              |
| [ 5th Nov 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.11.05b) | b - Basal improvements                                       |
| [ 5th Nov 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.11.05) |                                                              |
| [ 4th Nov 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.11.04) | Companion app backfilling                                    |
| [ 3rd Nov 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.11.03) | Added Dex1 for ONE in menus                                  |
| [ 2nd Nov 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.11.02) | **[CareLink follower](./install/carelinkfollow)**           |
| [ 1st Nov 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.11.01) | Aidex improvements                                           |
| [31st Oct 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.10.31) | 720min (12h) snooze value                                    |
| [25th Oct 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.10.25) | Gradle update                                                |
| [15th Oct 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.10.15) | EGlucose added to companion app                              |
| [13th Oct 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.10.13) | Companion app [Bluetooth](./use/bluetooth) support         |
| [ 5th Oct 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.10.05) | CareLink and Aidex fixes, allow scan in Libre receiver       |
| [21st Sep 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.09.21) | Transmitter EOL handling                                     |
| [14th Sep 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.09.14) | CareLink fixes                                               |
| [ 8th Sep 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.09.08) | b - [Cloud backup](./troubleshoot/reinstall#cloud-backup)  |
| [ 8th Sep 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.09.08) | CareLink treatments, **[Aidex receiver](./install/aidex)**  |
| [ 6th Sep 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.09.06) | CareLink follower integration                                |
| [ 2nd Sep 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.09.02) | UI based limit raised to 405 mg/dl                           |
| [  1st Sep 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.09.01) | Alerts sounds picking fix                                    |
| [31st Aug 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.08.31) | Libre trend fix                                              |
| [25th Aug 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.08.25) | Decommission low fuzzer, custom sounds fix, UI based filtering |
| [24th Aug 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.08.24) | Custom audio files fix                                       |
| [20th Aug 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.08.20) | WatchDrip+ fix                                               |
| [19th Aug 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.08.19) | Filtering test                                               |
| [18th Aug 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.08.18) | Removed [NFC](./install/libreNFC#configure-nfc) warning, don't send Libre blocks in Sync, de-dupe cont'd, do not loop audio |
| [ 3rd Aug 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.08.03) | Cleanup (old NFC traces)                                     |
| [ 2nd Aug 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.08.02) | Smoothing cont'd                                             |
| [ 1st Aug 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.08.01b) | b - [Smoothing](./use/display#graph-smoothing) implementation start |
| [ 1st Aug 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.08.01) | De-duplicate preliminary                                     |
| [26th Jul 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.07.26) | Web follow refresh on fail, Expand data limit (Wear, Pebble), |
| [23rd Jul 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.07.23) | Sensor expiry default on, ensure web follow off, Libre block sync improvement  <br />show aged raw only if set |
| [21st Jul 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.07.21) | Expand data limit for shorter readings period                |
| [14th Jul 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.07.14) | Configurable BG [text and arrow colors](./use/display#colors-of-bg-readings-and-trend-arrows) for high/low BG |
| [13th Jul 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.07.13) | OB1 [special pairing workaround](./install/g6#special-pairing-workaround), virtual sensor auto-start |
| [11th Jul 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.07.11) | **Watch broadcast** ([WatchDrip+](https://bigdigital.home.blog/2022/06/16/watchdrip-a-new-application-for-xdrip-watch-integration)) |
| [ 6th Jul 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.07.06) | Settings export toast message fix                            |
| [ 5th Jul 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.07.05) | Add stats range, rename transmitter ID in system status, typo |
| [ 1st Jul 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.07.01) | Notify monthly [engineering mode](./use/misc#engineering-mode) is on |
| [28th Jun 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.06.28) | Multiple insulins treatment digits                           |
| [20th Jun 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.06.20b) | b - UI based arrow and slope calculation, age adjusted G6 raw values |
| [13th Jun 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.06.13) | [**Web Follower**](./install/webfollower)                   |
| [12th Jun 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.06.12) | OOP2 before 1.2 [not allowed](./use/OOP#oop2), moved AAPS import message to log |
| [ 9th Jun 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.06.09) | G6 improvements (Android 12, expiry highlight, start and stop) |
| [ 2nd Jun 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.06.02) | UI based [companion data source](./install/companion) (testing) |
| [ 1st Jun 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.06.01) | Reduce notifications, calibrations improvement               |
| [26th May 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.05.26) | **[NSClient absolute basal](./use/display#basal-information)** |
| [19th May 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.05.19) | G6v2 raw scaling fix                                         |
| [16th May 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.05.16) | OOP1 fix                                                     |
| [12th May 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.05.12) | [Version detail in status](./troubleshoot/systemstatus)    |
| [11th May 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.05.11) | Time lock, prefs search fix                                  |
| [10th May 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.05.10) | System status and code cleanup                               |
| [ 9th May 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.05.09) | TBR cap                                                      |
| [ 8th May 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.05.08) | Absolute basal preliminary                                   |
| [ 7th May 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.05.07) | [Visible alert notification](./use/alarms#visible-alert-notification) when bypassing silent mode |
| [ 6th May 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.05.06) | Fix "don't use for calibration"                              |
| [4th May 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.05.04) | **[Glucomen Aero](./use/glucometer#nfc-meter)** support    |
| [ 3rd May 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.05.03b) | b - Improvements: [NovoPen](./use/pens#novopen-insulin-pen), G6 start session |
| [ 3rd May 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.05.03) | cont'd: fix calibration transition                           |
| [ 2nd May 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.05.02) | [Libre 2 native calibration](./use/misc#oop2)              |
| [ 1st May 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.05.01b) | More profile import handling/sounds work                     |
| [ 1st May 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.05.01) | Update profile import timezone handling                      |
| [30th Apr 2022 ](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.04.30) | [Enable/disable AAPS import profile sounds](./use/interapp#receiving-from-nsclient) |
| [29th Apr 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.04.29) | Cleanup, Basal upload to [Tidepool](./use/cloud#tidepool)  |
| [28th Apr 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.04.28) | [Import profile from AAPS](./use/predictions#carb-ratio-and-insulin-sensitivity) |
| [27th Apr 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.04.27) | **Libre Pro support** (NFC and bridges)                      |
| [26th Apr 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.04.26) | New Crowdin updates                                          |
| [25th Apr 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.04.25) | Improve dynamic warmup time reporting                        |
| [22nd Apr 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.04.22) | G6 dynamic warm up periods                                   |
| [20th Apr 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.04.20) | Add option for [audio focus during alerts](./use/alarms#audio-focus) |
| [19th Apr 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.04.19) | Libre/Dex calibration leak fix                               |
| [15th Apr 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.04.15) | Menu display improvement moving into summary                 |
| [14th Apr 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.04.14) | Libre log cleanup, prefs cleanup                             |
| [12th Apr 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.04.12) | Alert sound player improvement                               |
| [11th Apr 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.04.11) | **[NovoPen support](./use/pens#novopen-insulin-pen)**, BG treatment to calibration leak fix |
| [ 6th Apr 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.04.06b) | b - Translation bug fix, BG treatment to calibration leak fix |
| [ 6th Apr 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.04.06) | Translation bug fix, [treatments](./use/display#treatments-and-predictions-curves) and [flair](./use/display#flair-colors) names changes |
| [ 5th Apr 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.04.05) | Bluejay with phone collector                                 |
| [ 4th Apr 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.04.04) | Min Android version 4.4, cleanup, media player fixes         |
| [ 3rd Apr 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.04.03) | Stack trace log                                              |
| [28th Mar 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.03.28) | Cleanup                                                      |
| [27th Mar 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.03.27) | [OOP2new](./use/misc#out-of-process-algorithm) native algorithm support |
| [26th Mar 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.03.26) | Reminders improvements, Java 11 compilation                  |
| [17th Mar 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.03.17) | [Reminders features improvements](./use/3dotsmenu#reminders) |
| [11th Mar 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.03.11) | Libre code cleanup                                           |
| [ 2nd Mar 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.03.02) | NFC L2 scan fix                                              |
| [25th Feb 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.02.25b) | b - Fixes bug below                                          |
| [25th Feb 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.02.25) | Build fixes, bug: do not use with Estonian language          |
| [15th Feb 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.02.15) | Gradle actions upgrade to V2, manual slot selection          |
| [ 9th Feb 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.02.09) | Dex share authentication, wrong detection of Wear on Android watches |
| [31st Jan 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.01.31) | Gradle, date, external status                                |
| [28th Jan 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.01.28) | Date parsing fix, G6 backfill for Wear                       |
| [27th Jan 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.01.27) | Make preferences translatable, add grams to carbs treatments |
| [25th Jan 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.01.25) | Code cleanup                                                 |
| [15th Jan 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.01.15) | Build mechanisms fixes, update Google truth                  |
| [14th Jan 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.01.14) | AAPS TBR fix, no backfill before sensor start (**required for AAPS 3.0**) |
| [ 8th Jan 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.01.08) | GitHub discussions (now deprecated use [these](https://github.com/NightscoutFoundation/xDrip/discussions)) |
| [ 4th Jan 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.01.04) | Libre code refactor, bugfix, typos                           |
| [ 3rd Jan 2022](https://github.com/NightscoutFoundation/xDrip/releases/tag/2022.01.03) | Translation improvements, update build Gradle, cleanup       |
| [24th Dec 2021](https://github.com/NightscoutFoundation/xDrip/releases/tag/2021.12.24) | [Time range lock](./use/mainUI#show-time-buttons), [default override silent mode and force speaker](./use/alarms#glucose-level-alerts-list), |
| [ 8th Dec 2021](https://github.com/NightscoutFoundation/xDrip/releases/tag/2021.12.08) | [Update channel dependencies](https://github.com/NightscoutFoundation/xDrip/pull/1888), basic http authentication |
| [ 2nd Dec 2021](https://github.com/NightscoutFoundation/xDrip/releases/tag/2021.12.02) | Enhance DexShareFollow service, trend arrow                  |
| [ 1st Dec 2021](https://github.com/NightscoutFoundation/xDrip/releases/tag/2021.12.01) | [No delay for the ascending volume profile](https://github.com/NightscoutFoundation/xDrip/pull/1834) |
| [23rd Nov 2021](https://github.com/NightscoutFoundation/xDrip/releases/tag/2021.11.23) |                                                              |
| [22nd Nov 2021](https://github.com/NightscoutFoundation/xDrip/releases/tag/2021.11.22) | Libre trend                                                  |
| [18th Nov 2021](https://github.com/NightscoutFoundation/xDrip/releases/tag/2021.11.18) | NumberWall                                                   |
| [17th Nov 2021](https://github.com/NightscoutFoundation/xDrip/releases/tag/2021.11.17) | Libre                                                        |
| [16th Nov 2021](https://github.com/NightscoutFoundation/xDrip/releases/tag/2021.11.16) |                                                              |
