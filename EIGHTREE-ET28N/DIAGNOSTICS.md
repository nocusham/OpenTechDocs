# Optional runtime diagnostics

These diagnostics are intended for commissioning, troubleshooting and stability tests. They are deliberately excluded from the normal [EIGHTREE ET28N configuration](eightree-et28n.yaml). They do not control the relay or change the network timeouts.

## Enable diagnostics temporarily

Place [diagnostics.yaml](diagnostics.yaml) in the same local directory as the device YAML. Add the following top-level block to the operating configuration (if `packages:` already exists, add only the entry inside it):

```yaml
packages:
  et28n_diagnostics: !include diagnostics.yaml
```

Alternatively, copy the contents manually, appending the new sensor platforms to the existing `sensor:` list rather than defining a second `sensor:` key. Add `debug:` and `text_sensor:` at the top level (merge with existing sections if necessary). The package form is convenient for later removal; the reference test used the equivalent inline configuration.

Validate, build and install while using a harmless test load, not a refrigerator compressor. The package is designed for ESPHome 2026.11.0. Verify the resulting merged YAML and make sure the entities appear in Home Assistant. The new values update every 60 seconds.

| Entity | Interpretation |
| --- | --- |
| Free heap | Current available dynamic allocation memory, bytes |
| Minimum free heap | Lowest free heap since the last boot, bytes |
| Largest free heap block | Largest single allocatable block, bytes |
| Heap fragmentation | Relative fragmentation indicator, percent |
| Loop time | ESPHome loop timing metric, milliseconds |
| Uptime | Seconds since startup; a reset to a low value can reveal a reboot |
| Reset reason | Reason reported for the latest restart |

The build-time static RAM report is not the free heap during operation. Observe the trend, not just one value. Heap may vary with Wi-Fi, BLE traffic, connections and logs; a sustained fall, shrinking largest block, or unexpected reboot needs investigation. A minimum heap value is a historical low-water mark, not a current allocation. No universal pass threshold is asserted here.

## Record a stability baseline

Use Home Assistant History (export CSV if desired) to record uptime, the heap values and loop timing. Observe them with the intended load and Bluetooth environment. Also review relay state, power, cumulative energy and BTHome data availability. A gap in Home Assistant history during a network interruption does not by itself prove a device reboot. Physical observation of the load and the uptime after reconnecting help distinguish these cases.

## Remove diagnostics after testing

1. Export or save any results needed for future comparison. Keep raw logs private.
2. Remove the `et28n_diagnostics` package entry (and the empty `packages:` block if it has no other entries). If added inline, remove only the debug and uptime sensor entries, the `debug:` block and the debug reset-reason text sensor; do not remove the normal power/energy sensors or any unrelated entries.
3. Validate and reinstall the operating firmware with the appliance disconnected. Preserve the API key, device identity, relay behavior, energy integration and chosen network timeout settings.
4. Verify normal operation and encrypted OTA. If the removed entities remain listed as unavailable, remove only those stale diagnosis entities from the Home Assistant entity registry if desired. Do not delete the entire ESPHome integration. Export histories before any cleanup if they matter to you.

The results of the reference diagnosis are in [TEST-REPORT.md](TEST-REPORT.md). The removal procedure has not yet been performed on that unit.

References: [Debug component](https://esphome.io/components/debug/), [Uptime sensor](https://esphome.io/components/sensor/uptime/), [Packages](https://esphome.io/components/packages/).
