# EIGHTREE ET28N — Migration and validation report

**Initial report:** 25 November 2026. **Updated:** 27 November 2026. This is a record of one device, not a product certification or a step-by-step guide. The migration instructions are in [README.md](README.md). All network identifiers and credentials have been removed; no raw logs, screenshots, firmware or configuration backups are included.

## Scope and environment

- One EIGHTREE ET28N with ESP8685 / ESP32-C3 revision 0.4, 4 MB flash and BL0937 metering.
- Factory-installed Tasmota 14.1.0.3 (owner-confirmed), safeboot 13.4.0; migrated on 24 November 2026.
- Migration and stability tests: ESPHome 2026.11.0, ESP-IDF 5.5.6, Device Builder 1.28.1; Home Assistant 2026.11.2 at initial testing. Final functional check: ESPHome 2026.11.1, ESP-IDF 5.5.6, Home Assistant 2026.11.3.
- Test load: nominal 230 V, 60 W incandescent lamp. A multimeter was used for voltage comparison; no calibrated reference current/power meter was used.
- A refrigerator was used for an initial overnight deployment. It was returned to direct mains power for subsequent firmware updates and network testing.
- The tested YAML used German entity/option names and initially defaulted to Always off. The proposed public YAML translates names and defaults to Restore last state, with an initial off relay state. All three English configuration variants (minimal migration, normal operation, normal operation with diagnostics) passed ESPHome 2026.11.0 configuration validation on 25 November 2026 using locally supplied credentials. They have not yet been compiled or flashed on the reference device. The guide groups intermediate steps for readability rather than claiming every reordered build was performed verbatim.

## 1. Migration and flash layout

| Check | Observation | Result |
| --- | --- | --- |
| Tasmota configuration backup | Configuration downloaded and template/calibration recorded | Completed; not a full flash dump |
| Initial app | OTA file 787,952 B; running app reported 790,528 B | Direct-method size limit met |
| Tasmota file upgrade | Safeboot displayed successful upload; ESPHome connected | Passed |
| Direct partition migration | New ESPHome layout, two 1792 KiB app slots, NVS 448 KiB | Passed |
| Normal application OTA after migration | Application updates successful | Passed |
| Physical access | No enclosure opening or serial/JTAG flashing required | Confirmed |
| Flash chip warning | Resolved with `flash_chip: generic` on this unit | Resolved |
| Old bootloader warning | Resolved with ESP-IDF 5.5.6 bootloader via OTA | Resolved |
| OTA rollback | Supported reported after subsequent normal update | Capability confirmed; rollback on failure not deliberately exercised |
| Partition access | Disabled in final normal firmware | Configured and validated; no destructive rejection test |

The bootloader built for this unit was 20,752 bytes, with `CONFIG_BOOTLOADER_APP_ROLLBACK_ENABLE=y`. The local artifact checksum was verified before the OTA write, which completed successfully. The new bootloader reported the expected ESP-IDF version. The new partition layout was:

| Partition | Offset | Size |
| --- | --- | --- |
| otadata | 0x9000 | 8 KiB |
| phy_init | 0xb000 | 4 KiB |
| app0 | 0x10000 | 1792 KiB |
| app1 | 0x1d0000 | 1792 KiB |
| nvs | 0x390000 | 448 KiB |

## 2. Relay, LED, button and power-on behavior

The relay initially did not physically respond as expected after flashing. After a full power removal of approximately 30 seconds, it worked. The underlying cause was not established. Do not interpret this as a requirement to power-cycle during flashing.

| Check | Result |
| --- | --- |
| Relay control from Home Assistant and state feedback | Passed |
| Physical button toggle and HA state feedback | Passed |
| Status LED follows relay when enabled | Passed |
| LED enable setting persisted across power removal | Passed |
| Always off, starting from on | Passed |
| Always on, starting from off | Passed |
| Restore last state, starting from on | Passed |
| Restore last state, starting from off | Passed |

Power-on tests allowed at least 65 seconds for persistent storage before unplugging. Immediate power loss after changing a setting was not tested. For the refrigerator deployment, Always on was selected and later confirmed in Home Assistant. The GPIO itself initializes off, so uninterrupted load supply during reboot is not assured.

## 3. Metering and energy integration

| Measurement | Initial | After adjustment |
| --- | ---: | ---: |
| Voltage | 212.0 V | 223.9 V |
| Current | 0.244 A | 0.257 A |
| Power | 47.5 W | 57.7 W |

The voltage reference was 222.9 V during the initial comparison. The voltage divider was increased from 1570 to 1650.72, with an intermediate result around 223.4 V. Current and power multipliers were set to 1.050 and 1.146 based on an estimate from the lamp rating, not an independent current or power measurement. The nominal load estimate was about 57.3 W and 0.256 A. These values are illustrative, not traceable calibration results. Do not assume the same coefficients or accuracy for other units or inductive loads.

A ten-minute energy integration test recorded 63 history entries:

| Quantity | Result |
| --- | ---: |
| Energy counter increment | 0.009512 kWh |
| Expected at 57.7 W for ten minutes | 0.009617 kWh |
| Difference from constant-power estimate | approximately −1.1% |
| Mean measured power | approximately 57.1 W |

The comparison checks internal plausibility, not absolute energy-meter accuracy. The energy sensor uses trapezoidal integration and reports kWh.

## 4. Protected energy reset and persistence

| Test | Observed result |
| --- | --- |
| Reset pressed without authorization | Rejected |
| Authorization left enabled for 30 seconds | Automatically disabled |
| Authorized reset | Counter dropped from approximately 0.0182 kWh to zero and then continued increasing |
| Reset authorization after use | Disabled immediately |
| Power loss while armed | Authorization cleared |
| Energy retained after unplug/replug | Approximately 0.0019 kWh before and after |

All six checks passed. Retention of every increment immediately before power loss was not established. Local counter reset does not erase historical HA long-term statistics.

## 5. Bluetooth, OTA security and key rotation

The proxy was configured for passive scanning (320 ms interval/window, continuous), with no active GATT connections. The scanner reported RUNNING. BTHome devices were reported as received during the initial overnight refrigerator deployment. A per-adapter packet-count capture was not retained, so this is a functional observation rather than a quantitative reception comparison.

Mandatory OTA encryption was enabled and the password removed. Normal encrypted OTA updates succeeded; partition access was disabled. The original encryption key was subsequently replaced. The first rotation upload retried using `old_key` and succeeded; the following update succeeded using only the new key. Home Assistant reported fresh values and a successful API connection. The previous OTA password and key secrets were removed. No actual key or firmware image is published. A rejected-old-key attack test and forced rollback were not performed.

## 6. Firmware size and runtime diagnostics

| Build | Image size (B) | Static RAM (B) |
| --- | ---: | ---: |
| Initial full build with BLE | 1,250,868 | 137,668 |
| Generic flash chip | 1,248,425 | 135,347 |
| Mandatory OTA encryption, no password | 1,247,031 | 135,315 |
| With diagnostics and network timeout changes | 1,254,633 | 135,739 |

The last build reports 68.4% application flash usage and 42.25% static DRAM usage. The combined change adds 7,602 B of image size and 424 B of static RAM. It includes both diagnostics and timeout changes, so it is not a controlled isolation of diagnostics overhead. The actual runtime heap is more useful than static RAM alone.

Initial runtime free heap: 108,500 B at about 12 seconds after startup. Reset reason was `software via esp_restart`, consistent with the OTA restart.

Twelve one-minute readings from 06:55 to 07:06 local time on 25 November were analyzed, with a final uptime of 1,505 seconds. The test was in the bench environment with zero measured load; BLE scanning and Wi-Fi were active.

| Metric | Observed range / result |
| --- | --- |
| Free heap | 115,468–115,636 B |
| Minimum free heap since boot | 97,368 B throughout |
| Largest free block | 102,400 B throughout |
| Fragmentation | 11.3–11.4% |
| Loop time | 20–25 ms |
| Uptime | 845–1,505 s, increasing normally |
| Voltage | 223.2–226.3 V |
| Energy | 0.2441 kWh, unchanged at zero load |
| WLAN signal | −44 dBm on recorded roam check |

There was no sustained decline in free heap or unexpected reboot in this sample. The maximum observed heap variation was 168 B. This is a short baseline, not a long-term stress test.

## 7. API outage test

Both `api.reboot_timeout` and `wifi.reboot_timeout` were set to `0s` before the test. The screenshots from before and after the controlled API outage show:

| Metric | Before | After |
| --- | ---: | ---: |
| Relay state | On | On |
| Power-on behavior | Always on | Always on |
| Uptime | 1,745 s | 3,305 s |
| Energy | 0.2446 kWh | 0.2704 kWh |
| Power | 57.8 W | 58.2 W |
| Voltage | 224.0 V | 225.1 V |
| Current | 0.000 A (possibly stale) | 0.258 A |
| Free heap | 114,628 B | 117,388 B |
| Minimum free heap | 97,368 B | 97,368 B |
| Largest free block | 102,400 B | 102,400 B |
| Fragmentation | 10.7% | 12.8% |
| Loop time | 22 ms | 19 ms |

Uptime increased by 1,560 seconds (26 minutes); accumulated energy increased by 25.8 Wh. At about 58 W this is consistent with continued operation. The values provide evidence of no device reboot and continued metering. The operator subsequently confirmed that the lamp remained illuminated continuously and that all other API connections, including live logs, were closed during the outage. Home Assistant received fresh readings after reconnection. **Result: passed for the controlled API outage.** A subsequent Home Assistant activity export records the outlet entity becoming unavailable at **07:10:51.675 CET** and returning to `on` at **07:36:36.917 CET** on 25 November 2026 (06:10:51.675 and 06:36:36.917 UTC). The recorded unavailability interval is **25 minutes 45.242 seconds (1,545.242 s)**. This is the HA-observed interval, not a packet-level measurement of the exact TCP disconnection. The 26 minutes between uptime readings are a separate measurement. The recorded interval exceeded the former 15-minute timeout by 10 minutes 45.242 seconds.

## 8. English configuration validation

All three variants were checked using ESPHome 2026.11.0 and ESP-IDF 5.5.6. Credentials were supplied locally; no actual credentials or raw validation logs are published.

| Configuration | ESPHome validation | Compilation |
| --- | --- | --- |
| `migration-minimal.yaml` | Passed; expected temporary OTA password warning | Intentionally skipped |
| `eightree-et28n.yaml` | Passed without warnings | Intentionally skipped |
| `eightree-et28n.yaml` with `diagnostics.yaml` | Passed without warnings; all seven diagnostic entities present | Intentionally skipped |

Recompilation of the three English variants was intentionally skipped by the owner. Users must compile their own minimal firmware and verify its running image size before the direct partition migration. Validation alone does not establish that it fits the direct partition-migration limit or that the translated application behaves identically on hardware.

## 9. Controlled Wi-Fi outage

On 25 November 2026, a temporary diagnostic button executed a local script that waited two seconds, disabled Wi-Fi for 20 minutes and then enabled Wi-Fi. Both reboot timeouts were zero. The lamp was used instead of the refrigerator. The temporary button and script were removed after the test.

| Event (CET) | Observation |
| --- | --- |
| 08:58:19.938 | Test start logged |
| 08:58:21.891 | Wi-Fi disabling logged |
| 09:00:30.056 | HA outlet entity became unavailable |
| 09:18:21.891 | Expected local Wi-Fi enable time (not directly observed) |
| 09:18:33.687 | API reconnection observed in logs |
| 09:18:33.733 | HA outlet entity returned to on |

The interval from Wi-Fi disabling to observed API reconnection was 20 min 11.796 s; HA-recorded unavailability was 18 min 3.677 s. Neither is an exact measurement of radio association loss.

| Metric | Before | After |
| --- | ---: | ---: |
| Uptime (s) | 183 | 1,443 |
| Energy (kWh) | 0.2923 | 0.3125 |
| Power (W) | 57.4 | 57.6 |
| Free heap (B) | 115,660 | 115,420 |
| Minimum free heap (B) | 100,996 | 100,996 |
| Largest free block (B) | 106,496 | 102,400 |
| Fragmentation (%) | 7.9 | 11.3 |
| Loop time (ms) | 23 | 50 |

The operator confirmed that the lamp never went out. Uptime advanced normally, energy increased by 20.2 Wh and the API and BLE scanner recovered. **Result: passed for controlled Wi-Fi disable/enable.** Actual AP failure with repeated reconnection attempts was not tested. The temporary test build used 1,255,745 B of image space and 135,859 B of static RAM; removing the test code returned both figures to their previous values.

## 10. Refrigerator stability trial (ESPHome 2026.11.0)

The reference plug was deployed with Always on selected, both network reboot timeouts set to zero, passive BLE and all seven diagnostic entities enabled. The baseline screenshot was taken on 25 November at 09:34 CET; the final screenshot was taken on 27 November at approximately 11:17 CET. The observed uptime and difference between screenshots exceed 48 hours.

| Metric | Baseline | Final screenshot |
| --- | ---: | ---: |
| Uptime (s) | 423 | 179,404 |
| Energy (kWh) | 0.3172 | 1.2743 |
| Free heap (B) | 115,664 | 115,944 |
| Minimum free heap (B) | 86,048 | 77,876 |
| Largest free block (B) | 102,400 | 102,400 |
| Fragmentation (%) | 11.5 | 11.7 |
| Loop time (ms) | 23 | 21 |
| Reset reason | power-on event | power-on event |
| Relay | On | On |

Uptime at the final screenshot was 49 h 50 min 4 s; the difference between uptime readings was 49 h 43 min 1 s. The counter increased by 0.9571 kWh (approximately 19.25 W average over that difference). These are rounded screenshot values, not calibrated energy measurements.

The HA history export contains 46,481 rows from 25 November 10:00 to 27 November 11:18 CET. The export starts after the baseline screenshot. Statistics below describe recorded state changes, not uniformly spaced samples.

| Metric | Minimum | Median | Maximum |
| --- | ---: | ---: | ---: |
| Free heap (B) | 111,932 | 115,916 | 116,120 |
| Largest free block (B) | 98,304 | 102,400 | 102,400 |
| Fragmentation (%) | 8.52 | 11.66 | 13.35 |
| Loop time (ms) | 19 | 21 | 35 |

The daily median free heap was 115,916 B on all three calendar days. The minimum free heap had already reached 77,876 B at the start of the export and did not decrease further. The largest free block temporarily decreased to 98,304 B and recovered. The 2,959 uptime records had no backward step, with a maximum interval of 64.676 s. The 17,750 energy records had no backward step. The export contains no unknown/unavailable states and no recorded relay-off state. This does not exclude very brief disturbances between observations. Recorded power ranged from 2.07 to 202.74 W, voltage from 219.65 to 230.66 V and current reached 0.892 A. The 10-second metering interval cannot characterize compressor inrush. **Result: passed for observed stability, local operation and energy continuity; no progressive heap loss was detected in this trial.**

### BTHome reception and temperature

HA Bluetooth visualization identified this plug as a receiving adapter at the start and end of the trial. A separate history export contained 12,105 rows, covering 25 November 09:00 to 27 November 11:26 CET. There were 3,002 temperature and 8,976 humidity records, with no unknown/unavailable states.

| Metric | Minimum | Median | Maximum |
| --- | ---: | ---: | ---: |
| Temperature (°C) | 7.15 | 7.59 | 8.56 |
| Relative humidity (%) | 18.52 | 21.51 | 30.77 |
| Battery voltage (V) | 3.021 | 3.024 | 3.025 |

The longest interval between recorded temperature changes was 10 min 6 s and between humidity changes 2 min 45 s. State-change history cannot establish radio packet delivery rate. Other proxies may have contributed between the two adapter observations. No sustained warming suggestive of an outage was apparent; this is not a food-storage safety assessment. **Result: BTHome reception demonstrated at both endpoints and ongoing sensor history observed.**

## 11. Final operating firmware (ESPHome 2026.11.1)

On 27 November the seven diagnostic entities were changed to `disabled_by_default: true`. The German reference configuration validated successfully under both 2026.11.0 and 2026.11.1. The latter was compiled and installed via encrypted OTA using a harmless test load.

| Metric | Result |
| --- | --- |
| Image size | 1,254,633 B (68.4% application flash) |
| Static RAM | 135,739 B (42.25%) |
| Encrypted OTA total update duration | 14.25 s |
| Free heap at 11 s uptime | 107,876 B |
| Reset reason | Reboot request from esphome.ota |
| API / BLE | HA reconnected; passive scanner RUNNING |
| Bootloader rollback / partition layout | Support reported / unchanged |
| Energy after reboot | 1.2793 kWh |

Image size and static RAM were identical to the diagnostic 2026.11.0 build. Disabling entities by default is not a device-side resource optimization. The operator confirmed all seven final checks: HA relay control, plausible metering, continued energy accumulation, physical button, LED, Always on setting and live diagnostics. The operator subsequently disabled all seven existing diagnostic entities in HA. They remain in firmware and can be re-enabled without flashing. The 48-hour trial applies to 2026.11.0, not 2026.11.1. The final check on 2026.11.1 was a short functional regression test.

## 12. Remaining limitations

- Single reference unit; no product certification or general reliability guarantee.
- Real AP failure with ongoing reconnect attempts, forced OTA rollback and an exhaustive power-failure test were not performed.
- The plug initializes its relay off during boot; it is not an uninterrupted power source or a compressor protection device.
- The published English examples were validated before the final diagnostic default change, but were intentionally not compiled or flashed. The equivalent inline German configuration was validated, compiled and tested on 2026.11.1. The revised English package has not been separately validated with ESPHome.
- The reference firmware retains diagnostics; the optional removal procedure has not been exercised.
- No raw histories, network identifiers, credentials, screenshots or firmware binaries are included.
