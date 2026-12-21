# Notice of modification

GTA VI Save Transfer is a modified version of **garlic-worker** by earthonion.

- Upstream: https://github.com/earthonion/garlic-worker
- Upstream commit: `c7f82e5ef5ea682d9defafdad012b208a3a9b410` (garlic-worker v1.7.10)
- Licence: GNU General Public License version 3 (see `LICENSE`). The upstream
  git history is kept in this repository.

## Changes, made by kerrdec97 on 19 December 2026

- Added `src/transfer/transfer_main.c`: a one-shot payload that copies GTA VI
  save data from PPSA38500 into the existing PPSA01547 save of the same user,
  using the garlic-worker save engine.
- `Makefile`: added the `transfer` target that builds `gta6-save-transfer.elf`
  from the new file and the garlic-worker PS5 save sources (`savedata.c`,
  `chives.c`, `chives_io.c`, `metadata_layout.c`, `pfs_rebuild.c`, `util.c`,
  `log.c`), with the log written to `/data/gta6-save-transfer/log.txt`.
- `.github/workflows/build.yml`: replaced with a build of the transfer payload
  on the pinned PS5 payload SDK v0.50, attaching the ELF to tagged releases.
- `README.md` replaced; the original is kept as `README.upstream.md`.
- Removed the prebuilt `garlic-worker-ps4.elf` and `garlic-worker-ps5.elf`
  binaries; they are not part of this project's releases.

- Added `third_party/sqlite/` (SQLite 3.55.0 amalgamation, public domain,
  unmodified) to update the console's save list database.

The garlic-worker sources under `src/` (other than `src/transfer/`) are unchanged.
