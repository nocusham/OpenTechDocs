# EIGHTREE ET28N: Wireless migration from Tasmota to ESPHome

This guide describes how an EIGHTREE ET28N smart plug running Tasmota can be converted to ESPHome over Wi-Fi, without opening the enclosure. The resulting device provides local relay control, power and energy monitoring, configurable power-on behavior, a protected energy reset and a passive Bluetooth proxy for Home Assistant.

The procedure is based on a migration performed on 24–25 November 2026, followed by a completed stability trial and final functional check on 27 November. See the separate [test report](TEST-REPORT.md) for measurements, observed problems and limitations. Optional troubleshooting sensors are described in [Diagnostics](DIAGNOSTICS.md). [API and OTA key rotation](API-OTA-KEY-ROTATION.md) is a separate procedure, not a requirement for a fresh installation.

> [!WARNING]
> This is a mains-powered appliance. Disconnect all loads during firmware migration and use a stable power supply. Do not open or connect serial equipment to an energized plug. A wrong image, incompatible flash layout, interrupted partition-table or bootloader write can leave the plug unable to boot; recovery may require qualified service or isolated serial access. A Tasmota configuration backup is not a full flash backup and is not a guaranteed way back to Tasmota. Do not use this procedure unless you accept the risk of losing the device.

## 1. Compatibility and prerequisites

| Item | Reference device |
| --- | --- |
| Model | EIGHTREE ET28N |
| MCU | ESP8685 / ESP32-C3, revision 0.4, single core |
| Flash | 4 MB |
| Starting firmware | Factory-installed Tasmota 14.1.0.3 on the reference unit |
| Safeboot | Tasmota 13.4.0 |
| ESPHome | 2026.11.0 (migration and stability tests); 2026.11.1 (final functional check) |
| Framework | ESP-IDF 5.5.6 |
| Energy monitor | BL0937 |

Only this hardware/firmware combination has been exercised. The model name alone is not proof of identical hardware; check the chip, flash size, installed firmware and GPIO mapping before continuing. This is not a procedure for the original vendor/cloud firmware or for BK7231-based variants. The reference unit was supplied with Tasmota preinstalled, as confirmed by its owner. This does not establish that every ET28N is sold with Tasmota. The guide assumes that the plug already runs Tasmota and is accessible on the local network.

You need ESPHome Device Builder or a working ESPHome CLI installation, access to the Tasmota web interface, the plug's current IP address, working 2.4 GHz Wi-Fi, and a trusted local network. Use the same ESPHome version for the build and CLI; later versions may change the interface or image sizes. Home Assistant is used for operation, but the firmware itself works locally.

Files:

- [migration-minimal.yaml](migration-minimal.yaml): small, temporary migration firmware.
- [eightree-et28n.yaml](eightree-et28n.yaml): complete normal operating configuration.
- [diagnostics.yaml](diagnostics.yaml): optional monitoring package, not included in the standard operating YAML; entities disabled by default.

No precompiled firmware is supplied. ESPHome binaries contain your credentials. Build them locally and never publish them.

## 2. Back up Tasmota and identify the device

In the Tasmota web UI, download a configuration backup (Configuration → Backup Configuration). Save the device's information page, IP, firmware version, flash size, module/template and calibration values privately. In the Tasmota console, query `Template`, `PowerCal`, `VoltageCal` and `CurrentCal` without changing their values. Do not share raw backups or logs containing credentials.

Reference template:

```json
{"NAME":"EIGHTREE","GPIO":[0,0,0,2720,2624,32,224,2656,0,0,0,0,0,0,0,0,0,0,0,0,320,7648],"FLAG":0,"BASE":1}
```

| Signal | GPIO | Polarity / use |
| --- | --- | --- |
| BL0937 CF | GPIO3 | Power pulses |
| BL0937 SEL | GPIO4 | Inverted |
| Push button | GPIO5 | Active low, internal pull-up |
| Relay | GPIO6 | Active high |
| BL0937 CF1 | GPIO7 | Alternating voltage/current pulses |
| Status LED | GPIO20 | Active low |

Reference Tasmota values were `PowerCal 9500`, `VoltageCal 1505`, `CurrentCal 3150`. These are recorded for reference; they are not ESPHome calibration parameters and cannot be copied directly into the ESPHome driver.

## 3. Prepare the small migration firmware

Copy [migration-minimal.yaml](migration-minimal.yaml) into your ESPHome configuration directory as `eightree-et28n.yaml`. Keep the same filename and device identity throughout the migration. The final configuration will replace this file later. Change names if necessary **before** the first build.

Create or extend your local `secrets.yaml` with the following entries (replace placeholders):

```yaml
wifi_ssid: "YOUR_WIFI_SSID"
wifi_password: "YOUR_WIFI_PASSWORD"
eightree_et28n_encryption_key: "YOUR_BASE64_32_BYTE_KEY"
eightree_et28n_migration_ota_password: "YOUR_TEMPORARY_OTA_PASSWORD"
```

Generate a unique API key with `openssl rand -base64 32`; use a separate strong random temporary OTA password. Keep the values private. The initial firmware uses the temporary OTA password and offers Noise encryption through the API key; mandatory OTA encryption is enabled after migration. The password warning in ESPHome 2026.11.0 is expected during this intermediate stage only.

Keep the firmware small: no relay, energy measurement, BLE, diagnostics, web server or fallback AP during this stage. Wi-Fi credentials are compiled in because moving NVS may discard credentials provisioned at runtime.

**Do not omit `allow_partition_access: true` in this first image.** The Tasmota safeboot layout cannot accept a normal ESPHome application update until the partition migration is completed.

Validate and compile:

```bash
esphome config eightree-et28n.yaml
esphome compile eightree-et28n.yaml
```

In Device Builder, choose Install → Manual download (or download firmware binary) → OTA format. Use the generated application file `firmware.ota.bin`, not the merged serial/factory image. This is the format used on the reference ET28N, even though the general ESPHome migration guide also describes a factory-format download.

## 4. Install ESPHome using Tasmota's web UI

Disconnect any appliance from the plug. Leave the plug itself powered. Open Tasmota → Firmware Upgrade → Upgrade by file upload, select the small OTA application file and start the upload. Do not interrupt power or initiate another update. Tasmota may enter its safeboot UI while processing the image. Wait for the successful upload and reboot.

The old Tasmota web page will no longer respond once ESPHome is running; this is normal because the minimal firmware does not have a web server. Find the device in Device Builder, the router's device list or by its hostname. Use its actual IP for the next commands. In examples below `192.168.1.100` is a placeholder.

Open logs from Device Builder or:

```bash
esphome logs eightree-et28n.yaml --device 192.168.1.100
```

Check the chip type, running firmware, partition layout, partition access and the running application's `Used size`. For the direct migration it must be at most **851,968 bytes (832 KiB)**. Do not use the final full-featured application at this stage. If the running size exceeds this limit, stop and follow the appropriate indirect procedure in the [official migration guide](https://esphome.io/guides/migrate_sonoff_tasmota/). A file-size estimate alone is not sufficient.

## 5. Replace the Tasmota partition table

> [!CAUTION]
> This writes flash metadata, not a normal OTA application. Verify the target device and the partition file before sending it. Do not disconnect the plug while writing. Normal application rollback cannot repair a corrupt partition table.

Download `partitions_esphome.bin` from the **Direct Method** section of the [official ESPHome Tasmota migration guide](https://esphome.io/guides/migrate_sonoff_tasmota/#direct-method). Use the 4 MB layout, not a table intended for other flash sizes. Keep the temporary migration YAML unchanged.

From a CLI with access to your YAML and secrets, run:

```bash
esphome upload --partition-table --file partitions_esphome.bin \
  --device 192.168.1.100 eightree-et28n.yaml
```

The plug reboots. Reconnect and check that the layout is now:

| Partition | Offset | Size |
| --- | --- | --- |
| otadata | 0x9000 | 8 KiB |
| phy_init | 0xb000 | 4 KiB |
| app0 | 0x10000 | 1792 KiB |
| app1 | 0x1d0000 | 1792 KiB |
| nvs | 0x390000 | 448 KiB |

The Tasmota safeboot partition is no longer present. The NVS location changes, so previously persisted settings may disappear. Do not assume that the original Tasmota settings or firmware are recoverable. Only now proceed with regular ESPHome OTA application builds.

## 6. Install an ESPHome-compatible bootloader (if required)

A migrated plug can still run the original Tasmota bootloader. If logs show an outdated bootloader or unsupported rollback, update it using the ESPHome build for this exact ESP32-C3 target. This was required on the reference device. It is not necessary to reflash a correctly functioning compatible bootloader.

> [!CAUTION]
> A failed or interrupted bootloader write may require serial recovery. Do not use a bootloader binary from another device, flash layout or architecture. Do not proceed if you cannot accept that risk.

Use the final [eightree-et28n.yaml](eightree-et28n.yaml) as your base. For this intermediate build keep the temporary OTA password and allow partition access (replace the entire OTA block):

```yaml
ota:
  - platform: esphome
    password: !secret eightree_et28n_migration_ota_password
    allow_partition_access: true
```

The final YAML already selects `flash_chip: generic` and `enable_ota_rollback: true`. The generic flash driver was chosen for this particular unit after the initial flash-chip warning; do not copy this setting to unrelated devices without checking. Keep the API key unchanged. Validate, compile and install the intermediate application via normal OTA. Confirm it boots and the correct layout is present. Leave the load disconnected.

Compile the same configuration through the CLI, with factory/bootloader output available. Locate the generated `build/bootloader/bootloader.bin` in the actual build directory reported by ESPHome (do not use a stale artifact). Verify that the target is ESP32-C3, the build has `CONFIG_BOOTLOADER_APP_ROLLBACK_ENABLE=y`, the bootloader is smaller than the available bootloader region and does not overlap the partition table at `0x8000` (for this layout, maximum 32 KiB). Record and verify a local checksum of the exact artifact before upload. A checksum checks file identity, not hardware compatibility.

```bash
esphome compile eightree-et28n.yaml
# Replace with the actual path shown by the build output:
BOOT=path/to/build/bootloader/bootloader.bin
ls -l "$BOOT"
sha256sum "$BOOT"
esphome upload --bootloader --file "$BOOT" \
  --device 192.168.1.100 eightree-et28n.yaml
```

Reconnect after the update and check the bootloader version, boot status and partition layout. Rollback support may initially be reported as unknown; check again after a regular OTA application update. Do not intentionally crash the device as part of the migration.

### Home Assistant OS CLI access

The reference installation used ESPHome Device Builder as a Home Assistant app. A standard HA terminal may not expose Docker or the ESPHome CLI. You can instead run a matching ESPHome CLI on another trusted computer with the same YAML/secrets. Advanced users using the Advanced SSH & Web Terminal app may temporarily need to disable its protection mode to access Docker. That grants powerful host access: restore protection mode immediately after the operation, and never expose the terminal externally.

Find the actual container with `docker ps`; the example name below is installation-specific. Use the real container name and paths. Copy the downloaded partition file into the container, then execute the CLI there:

```bash
docker cp partitions_esphome.bin app_5c53de3b_esphome:/tmp/partitions_esphome.bin
docker exec -it app_5c53de3b_esphome esphome upload \
  --partition-table --file /tmp/partitions_esphome.bin \
  --device 192.168.1.100 /config/esphome/eightree-et28n.yaml
```

For the bootloader, compile in that same container. In the reference installation a CLI build using an absolute configuration path produced artifacts under `/config/esphome/.esphome/build/eightree-et28n/build/`, while the Device Builder UI used `/data/build/`. Check the actual output rather than assuming either path. Use the CLI upload command above with `--bootloader` and the verified bootloader path instead of the partition-table file.

## 7. Install the final operating configuration

Replace the intermediate YAML with [eightree-et28n.yaml](eightree-et28n.yaml), retaining the original device name, secrets and API key. If your old ESPHome firmware has an OTA password, verify its log indicates encryption is offered before switching to required encryption; follow the [OTA encryption migration documentation](https://esphome.io/components/ota/esphome/) if not. The final OTA block requires Noise encryption and denies partition/bootloader access. Do not keep `allow_partition_access: true` enabled in normal operation.

Validate and install using normal wireless OTA. Confirm a successful boot, `Encryption: required`, `Noise encryption: YES`, and (after a normal OTA if necessary) `Bootloader rollback: supported`. Retain the temporary OTA password until a normal encrypted update is confirmed, then remove its unused secret. No new API key is needed. If you later want to rotate keys, see [the separate procedure](API-OTA-KEY-ROTATION.md).

In Home Assistant, add the discovered ESPHome device or enter its IP in Settings → Devices & services → Add integration → ESPHome. Enter its API encryption key if requested. Keep existing integration entries when updating the firmware.

## 8. Device operation

- **Outlet:** switches the relay; the physical button toggles the same relay locally. The status LED follows the relay when enabled. Its enable setting persists and does not affect the relay.
- **Power-on behavior:** choose Always on, Always off or Restore last state. The published example defaults to Restore last state, with an initial stored relay state of off. The GPIO relay itself initializes off and the boot automation applies the selected policy. Therefore even Always on may briefly interrupt power during a reboot. Changing the selection does not immediately switch the outlet.
- **Persistence:** relay state and the selected mode are saved using ESPHome preferences. A change immediately before a power failure may not have been written to flash; the default flush interval is normally 60 seconds. Allow time for persistence. This is not an uninterruptible power supply.
- **Energy reset:** enable the reset in Home Assistant and press Reset energy counter within 30 seconds. It disarms immediately before resetting, also disarms on timeout, and is disabled after reboot. The local kWh value resets; Home Assistant's existing long-term energy statistics are not erased.

## 9. Power monitoring and individual calibration

The BL0937 driver uses alternating current/voltage samples and a separate power pulse input. At 10-second updates and a mode change every four samples, the current or voltage shown can lag a load change; a stale zero-current reading is not necessarily a fault. `accuracy_decimals` controls display precision, not sensor accuracy.

The example uses the following unit-specific values:

| Setting | Initial example | Calibrated example |
| --- | ---: | ---: |
| current_resistor | 0.00126 Ω | 0.00126 Ω |
| voltage_divider | 1570 | 1650.72 |
| current multiplier | 1.0 | 1.050 |
| power multiplier | 1.0 | 1.146 |

These are **starting points**, not factory specifications. Use a safe plug-in reference power meter with known accuracy, and a stable resistive load within ratings. Do not probe exposed live mains or open the plug. Allow the voltage/current measurement cycles to settle. Adjust each coefficient using a reference-to-reported ratio: `new coefficient = old coefficient × reference / reported`. For current and power adjust the multiplier; for voltage adjust the divider. Repeat at representative loads, including the actual intended load. The reference unit's current and power correction was estimated using a nominal incandescent bulb, not a calibrated power meter. It is not a claim of metrological accuracy, particularly for motor loads.

The integration sensor integrates watts over hours and scales Wh to kWh. It restores its accumulated state across restarts, but the most recent unwritten increments may be lost. `total_increasing` is appropriate for Home Assistant's energy tracking, including counter resets. Energy measurements can be exported from Home Assistant for comparison with an independent meter.

## 10. Passive Bluetooth proxy

The final configuration includes `esp32_ble_tracker` with `active: false` and `bluetooth_proxy` with `active: false`. It receives advertising packets without requesting scan responses or establishing GATT connections. Home Assistant can use this for compatible BTHome temperature/humidity devices. It is not a proxy for devices requiring active scanning or connections. Bluetooth and Wi-Fi share the radio; reception and stability depend on placement, traffic and the devices being used. If BLE is not needed, both blocks can be removed before compiling the final application.

## 11. Network resilience and refrigerator use

The downloadable standard configuration leaves ESPHome's API and Wi-Fi reboot timers at their defaults (15 minutes). To prioritize uninterrupted local relay operation over recovery via network-triggered reboot, consider setting **both** timeouts to zero:

```yaml
api:
  encryption:
    key: !secret eightree_et28n_encryption_key
  reboot_timeout: 0s
wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  min_auth_mode: WPA2
  reboot_timeout: 0s
```

This disables the timeout-driven reboots, not every possible crash, watchdog reset, power failure or safe-mode reboot. Some network faults may then require manual recovery. The local relay/button and energy calculations do not depend on a connected HA client. HA cannot receive data while the network is unavailable; the cumulative energy counter is not a full offline time-series buffer.

For a refrigerator, consider Always on as the configured power-on behavior, and ensure that the plug is rated for the compressor's inductive load and starting current. Check the appliance manufacturer's restart requirements. Do not use a smart plug as the sole protection for temperature-sensitive contents, and avoid deliberate power interruptions to a compressor during testing or firmware updates. Use a harmless test load instead. The reference configuration does not implement a compressor restart delay or a failsafe bypass; a relay failure or safe mode may leave the load off. The controlled Wi-Fi disable/enable test and more than 48 hours of refrigerator operation passed on ESPHome 2026.11.0; the final functional check passed on 2026.11.1. See the [test report](TEST-REPORT.md) for observations and limits, including the distinction between disabling Wi-Fi and real AP failure.

## 12. Troubleshooting and optional diagnostics

| Observation | Action |
| --- | --- |
| Tasmota web UI is gone after successful upload | Find the ESPHome device in the network; the minimal firmware has no HTTP UI. |
| App does not fit the direct partition method | Use a suitable official indirect migration method; do not force the table. |
| Normal OTA fails before partition migration | Check the running minimal firmware permits partition access and complete the table migration first. |
| Device accepts OTA but relay initially fails to react | Verify GPIO mapping and firmware first. With the appliance disconnected, a complete unplug/replug resolved this on the reference unit. Never power-cycle during a flash write. |
| Old bootloader warning or rollback unsupported | Review section 6; do not flash a bootloader for another target. |
| OTA password warning | Use the temporary password only during the required intermediate steps, then enforce encryption. |
| Current is temporarily zero after switching on | Wait for a complete voltage/current measurement cycle before interpreting the value. |
| BLE sensors are missing | Check that the passive scanner runs, HA sees this proxy and the sensors broadcast compatible advertisements. |

If you want runtime heap measurements and reboot reasons, use the separate [optional diagnostics guide](DIAGNOSTICS.md). It is not necessary for ordinary operation. The reference device retains the optional diagnostics in firmware, with all seven entities disabled in Home Assistant by default or manually for existing registry entries. They can be re-enabled in HA without flashing.

## References

- [ESPHome: Migrating from Tasmota](https://esphome.io/guides/migrate_sonoff_tasmota/)
- [ESPHome: CLI](https://esphome.io/guides/cli/)
- [ESPHome: Native OTA, encryption, partition and bootloader updates](https://esphome.io/components/ota/esphome/)
- [ESPHome: HLW8012 / BL0937](https://esphome.io/components/sensor/hlw8012/)
- [ESPHome: Native API](https://esphome.io/components/api/)
- [ESPHome: Wi-Fi](https://esphome.io/components/wifi/)
- [ESPHome: Bluetooth proxy](https://esphome.io/components/bluetooth_proxy/)
- [ESPHome: Preferences](https://esphome.io/components/esphome/)
