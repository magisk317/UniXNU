# fuxiCore

Core half of the fuxiOS project: the build driver, the component catalog, OS
profiles, the XNU patch pipeline with the iPhone 17 (V57AP) prelink fixtures
and re-anchoring tooling, the UEFI firmware integration surface, and the
bilingual VitePress documentation site in `docs/`. The Xiaomi 13 (fuxi) board
half lives in `magisk317/fuxiOS`, checked out next to this repository.

- Contribution rules, repository split, branch model, commit prefixes and the
  documentation workflow: see `CONTRIBUTING.md`.
- Guides live in `docs/` (English) with Simplified Chinese mirrors under
  `docs/zh/`; per-device engineering records live in `docs/devices/`.
- Kernel patch procedure: `docs/xnu/source-and-patches.md`, then register the
  patch in the owning series in dependency order.
- Prelink fixture data (`fileset-*.json`) and their verifier scripts live under
  `.github/fuxi/` and `.github/scripts/` in this repository; the board
  profiles reference them through these paths.
- Never commit proprietary binaries: IPSW files, kernelcaches, disk images,
  trust caches, Data seeds or vendor firmware.
