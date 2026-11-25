# Rotating ESPHome API and OTA encryption keys

This is an optional maintenance procedure, independent of the ET28N migration. It applies to ESPHome 2026.11.0 with mandatory native OTA Noise encryption and an API key shared by OTA. For devices with independently managed OTA keys or API keys provisioned at runtime, follow the corresponding [official OTA documentation](https://esphome.io/components/ota/esphome/#changing-the-key).

> [!WARNING]
> Planned rotation over OTA assumes that the target device and local network can be trusted. Anyone who knows the old key and can impersonate the device at its network address could obtain the uploaded image, including the new key. If the key is suspected to have leaked, use a trusted isolated network or qualified serial recovery instead. Do not expose a mains-powered device for serial access. Never publish actual keys or firmware images.

## 1. Prepare the secrets

Generate a new unique key locally:

```bash
openssl rand -base64 32
```

In `secrets.yaml`, store the previous and new keys temporarily. The placeholders below are deliberately not valid keys.

```yaml
eightree_et28n_encryption_key_old: "PREVIOUS_BASE64_KEY"
eightree_et28n_encryption_key: "NEW_BASE64_KEY"
```

Do not replace the old key until you have safely retained a private copy. Keep the API and OTA identities consistent; this procedure assumes they previously used the same key.

## 2. Build the transitional configuration

Replace the API and OTA blocks with the following, preserving any unrelated API options (such as a selected reboot timeout):

```yaml
api:
  encryption:
    key: !secret eightree_et28n_encryption_key

ota:
  - platform: esphome
    encryption:
      key: !secret eightree_et28n_encryption_key
      old_key: !secret eightree_et28n_encryption_key_old
    allow_partition_access: false
```

Explicitly specifying the new key in the OTA encryption mapping was necessary for successful validation on the reference installation. A mapping containing only `old_key` produced a misleading base64 validation error. `old_key` is used by the uploader, not as a second accepted key in the new firmware.

Validate and install. The uploader first attempts the new key, then retries with the old key if the device rejects the first attempt. Warnings about this fallback are expected for this one update. Confirm the encrypted upload succeeds and the device boots. A subsequent successful API handshake using the new key confirms access to the running firmware.

## 3. Restore Home Assistant access

If Home Assistant does not reconnect automatically, update the API encryption key using the integration's reauthentication/reconfiguration flow or the documented key provisioning workflow. Do not delete the integration just to change the key. Verify fresh sensor values and local control, not simply cached states. On the reference device Home Assistant connected again without manual reconfiguration; this should not be assumed for every installation.

## 4. Remove the transitional configuration and verify

Restore the ordinary OTA block, retaining the new API key:

```yaml
ota:
  - platform: esphome
    encryption:
    allow_partition_access: false
```

Validate and install again. This update must work with the new key alone, with no `old_key` retry. Confirm a fresh encrypted API connection and `Encryption: required`. Only then delete the unused old secret (and any obsolete OTA password secret, provided no other configuration references it). Validate again; removing unreferenced secrets does not itself require flashing. Consider the handling of old backups and any previous firmware still residing in a rollback slot; a successful key change is not a secure erase of flash or backup files.

Reference: [ESPHome OTA encryption and key rotation](https://esphome.io/components/ota/esphome/#changing-the-key).
