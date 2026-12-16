# wget-rust -- the program behind `wget`

A port of **rayylee/mwget** (https://github.com/rayylee/mwget), a multi-threaded wget in Rust, as
a PseudoBSD package. The binary is `wget-rust` (the package and the ELF `build/wget-rust.elf`);
the command `wget` is the alias file `bin/wget` (`#!pseudobsd-multicall wget-rust`) plus the table
file `etc/commands.d/wget` (`commands.d/wget` here). The library crate keeps upstream's name,
`mwget`, and the program still prints `mwget` in its `--version` and help text. The pinned upstream
commit is in `UPSTREAM`. Findings and tests from the port: `docs/records/wget-202.md` in
pseudobsd/core-dev (#202).

This repo was split from `contrib/wget` of core-dev with its history (`git subtree split`, #266);
before that move the program was built inside the base repo as `mwget`.

## Build

psshd is a git submodule (`psshd`, the PS5 runtime). Cargo reads the `ps5-std-rt` manifest from it
even for a host build, so set it up first in every clone or worktree:

    tools/lane-setup.sh
    cargo build --release
    target/release/wget-rust URL

PS5 ELF and package, through psshd's package kit (`psshd/tools/package-kit/README.md`):

    make PS5_PAYLOAD_SDK=/path/to/ps5-payload-sdk                  # -> build/wget-rust.elf
    make PS5=1 PSEUDOBSD_PKG=/path/to/pseudobsd-pkg PS5_PAYLOAD_SDK=... package   # -> build/pkg-ps5/wget-rust-1.2.0.pkg

## Upstream

- Commit: `33d8f90e6c489b6c19dc47f5fa0cfcc4040da8df` (2026-09-20, "cargo: bump tokio to 1.53 and
  scraper to 0.27"), crate version 1.2.0. `src/` is that commit's `src/`, with the local changes below.
- Upstream's own manifest is kept as `Cargo.toml.orig`. Upstream has no `Cargo.lock`; `Cargo.lock` is seeded from psshd's (which resolved these versions on 2026-12-13) and trimmed by cargo.
- **License: GPL-3.0-only, following upstream's license text** (#259.13, 2026-12-15). Upstream at
  this commit ships `LICENSE` = the GNU GPL version 3 (kept here byte for byte; sha256 `3972dc97...`
  on both sides), and GitHub's license API reads it as GPL-3.0; only upstream's `Cargo.toml` says
  `license = "LGPL-3.0-only"` (kept as such in `Cargo.toml.orig`), and no upstream source file carries a
  header. The shipped text is what grants the license, and nothing upstream says "or any later
  version", so this `Cargo.toml` says `GPL-3.0-only` (the conservative reading), as the table file does. GPL-3 obligations cover LGPL-3's, so the
  stricter reading is safe either way; if upstream settles on LGPL-3.0-only, change the two lines.
- Source read before building (2026-12-13): no `build.rs` anywhere in the tree; no `unsafe`; no
  `std::process`; no self-update, telemetry or other network address than the URL given; its only
  file writes are the output file (and parent directories for `-r`/`-P`).

## Local changes (every source one is marked `psshd #202`)

1. `Cargo.toml`: package and `[[bin]]` renamed `wget-rust` (#266; the library stays `mwget`); a
   standalone crate with its own `[profile.release]` (copied from psshd's); the `ps5-std-rt` link on the PS5 target, from the `psshd` submodule; tokio features `rt-multi-thread net io-util
   time macros sync` (psshd's own set) instead of `full` (psshd's own set; it was trimmed so the base workspace's feature unification would not change psshd's tokio). **TLS:** upstream's reqwest feature `rustls`
   means aws-lc-rs plus the platform certificate store in reqwest 0.13. aws-lc-sys does not
   compile for the PS5 (`getentropy` undeclared in the SDK headers), and the console may have no
   CA file. Replaced by `rustls-no-provider` plus direct `rustls` 0.23 (`ring`, `std`, `tls12`)
   and `webpki-roots` 1 (Mozilla's roots, compiled in).
2. `src/tls_roots.rs` (new): the `ring` provider and a rustls client config over the compiled-in
   roots, HTTP/1.1 ALPN. `src/lib.rs`: one `pub mod` line.
3. `src/http.rs`: unless `--no-check-certificate`, `tls_backend_preconfigured(tls_roots::client_config())`.
4. `src/main.rs`: install the ring provider first; `use ps5_std_rt as _` on the PS5 target.
5. `src/progress.rs`: `terminal::window_size()` (ioctl only) in place of `terminal::size()`, which
   without a terminal runs `tput` as a child process; a console program must not start one.

6. `src/recursive.rs`: the final `if ... { return false; } true` of the link filter written as one
   boolean expression (the workspace clippy gate, `tools/clippy-all.sh`, fails on the original).

Certificates are verified by default; `--no-check-certificate` (upstream's flag) turns the check
off. Roots: only the compiled-in set; there is no `SSL_CERT_FILE` or `--ca-certificate`.
