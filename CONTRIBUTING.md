# Contributing to fuxiCore

fuxiCore is the core half of the **fuxiOS** project: the build driver and packaging
chain, the XNU patch pipeline with the iPhone 17 (V57AP, 24C101) prelink fixtures and
re-anchoring tooling, the UEFI firmware integration surface, the component catalog, and
this documentation site. The board half — Xiaomi 13 (fuxi) board wiring, patch series,
glue and debug tooling — lives in [magisk317/fuxiOS](https://github.com/magisk317/fuxiOS).

Read the documentation in `docs/` (also published at <https://unixnu.com> for
project-wide guides) before changing the build driver, the kernel patches or a device
port.

## Repository split

| Repository | Responsibility |
| --- | --- |
| `fuxiCore` | Build driver, component catalog, OS profiles, kernel patch series and prelink fixtures, documentation site |
| [`magisk317/fuxiOS`](https://github.com/magisk317/fuxiOS) | fuxi board: `board.toml`, firmware inputs, board patch series, package sources, packaging, debug and recovery tooling |
| Component repositories (UniXNU org) | Shared drivers and libraries, pinned as submodules of this repository; send shared driver changes upstream |
| `uefi-<device>` | UEFI platform integration (kept outside these repositories) |

Board policy belongs in the device repository. Shared SoC operations belong in the SoC
repository. Reusable drivers and libraries belong in their component repositories.

## Branch model

One `main` branch per repository. Work on topic branches, open a pull request against
`main`.

## Development

Builds run locally through the device repository's packaging script; no CI service is
required or provided for private forks:

```sh
git clone --recursive https://github.com/magisk317/fuxiCore.git
git clone --recursive https://github.com/magisk317/fuxiOS.git   # next to fuxiCore
cd fuxiOS
./scripts/package.sh --check    # deps, preflight, patches; stops before building
./scripts/package.sh            # full build; outputs land in out/
```

Use `--local-module` or `--local` to test a module from a working directory without
committing it.

## Kernel patches

Follow [source and patches](https://unixnu.com/xnu/source-and-patches#procedure):

1. Build the selected kernel once to prepare `out/<device>/<os_profile>/<config>/tree/.cache/xnu-work`.
2. Copy the files to edit into a temporary Git directory with their XNU-relative paths and stage them.
3. Edit the copy and export the patch with `git diff`.
4. Add the patch to the owning series (ARM64, SoC, OS, device or component) in dependency order.
5. Check the order with `./unixnu status --json` and rebuild the kernel.

Fuxi board patches are registered in the device repository. Changing a patch that a
prelink fixture anchors on may require re-anchoring the fixture for the current
generation; the fixtures and their reviewers' records live in this repository under
`.github/fuxi/` and `.github/scripts/`.

## Device records

The device repository maintains `porting.toml`. Update the affected areas' findings or
evidence with each code change (`python3 scripts/pre-push-check.py` in the device
repository runs the structural checks, including
`scripts/porting-record.py check` from this repository).

## Private blobs

Do not commit Apple IPSW files, kernelcaches, disk images, trust caches, Data seeds,
vendor firmware or other proprietary binaries, and do not publish build outputs that
embed them. The device repository lists its inputs; the files stay out of the
repositories.

## Commit messages

| Prefix | Subject |
| --- | --- |
| `feat(<area>)` | New capability |
| `fix(<area>)` | Defect repair |
| `docs` | Documentation |
| `build(<area>)` | Build system |
| `chore` | Maintenance |

Commit messages describe changes and are ASCII-only English. Keep one subject per commit.

## Documentation

The site is a bilingual VitePress project in `docs/`.

| Locale | Path |
| --- | --- |
| English | `docs/` |
| Simplified Chinese | `docs/zh/` |

```sh
cd docs
npm install
npm run dev
npm run build
```

A page change updates both locales in the same pull request. Add a new page to both
sidebars in `docs/.vitepress/config.mts`. `npm run build` fails on a broken internal
link.

## Community

- [Telegram Group](https://t.me/+NR2QaQ4dlEgxYmNl)

## License

Contributions are licensed under BSD-2-Clause-Patent. The `LICENSE` file in each
directory applies to that directory.
