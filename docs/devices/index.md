# Devices

Find device documentation and porting records by codename.

## Quick install

Devices following the standard packaging workflow (for example, [UniXNU/UniXNU-sheng](https://github.com/UniXNU/UniXNU-sheng)) can be built and installed through GitHub Actions with no required secrets:

1. **Fork and run CI**: Fork the device repository, open **Actions → `package` → Run workflow**, and select your options:

| Option | Notes |
| --- | --- |
| `os` | Target OS: `macos` (macOS 27.3), `27` (iPadOS 27), `26` (iPadOS 26), or `17` (iPadOS 17) |
| `page_size` | `16k` (default for `macos` / `27`) or `4k` (optional; `26` / `17` use `4k`) |
| `ram` | `all` (build every SKU), `8gb`, `12gb`, or `16gb` |
| `data_size_gib` | Optional Data image size in GiB for a new seed (empty: `board.toml` default) |
| `init_data` | Default `true`: create a new seed when uncached; preserve cached data otherwise |
| `unique_chip_id` | Optional 8-hex platform seed (empty: secret `UNIXNU_UNIQUE_CHIP_ID`, else `00000001`; macOS generates a per-device identity via `aks-data-identity=2`) |
| `UNIXNU_LAB_PASSWORD` | Optional secret for the `unixnu` account password (unset: `password`) |
| `data_seed_url` / `data_seed_sha256` | Optional existing `data.dbr` URL and required SHA-256 |

2. **Download artifacts**: Download `images-<os>-<page_size>-all` (or `-<ram>`) from the completed run and pick the image matching your RAM (`boot-8gb.img`, `boot-12gb.img`, or `boot-16gb.img`).
3. **Prepare partitions**: Set up the dual-system layout once by following [dual-system partition](/porting/dual-system-partition).
4. **Boot or flash**: Reboot into `fastboot` and run:

```sh
# Test boot without modifying the boot partition
fastboot boot boot-8gb.img

# Or flash to your active boot slot (replace boot_a with boot_b if needed)
fastboot flash boot_a boot-8gb.img
```

5. **First login**: Setup Assistant is skipped with auto-login as `unixnu` (default password `password` if unset). Change the password right after login.

For local builds and validation, see [Build and boot](/building), [porting steps](/porting/steps) and [log capture](/porting/log-capture).

## Community devices

| Device | Codename | SoC | Sources |
| --- | --- | --- | --- |
| [Xiaomi 13](/devices/models/fuxi) | fuxi | SM8550 | 22 |

## Maintain device records {#adding-a-device}

Publish device configuration and records using the [record guide](/porting/records#publishing-and-reuse).
