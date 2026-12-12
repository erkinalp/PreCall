<!-- SPDX-License-Identifier: GPL-2.0-or-later -->
# Putting PreCall into the LiberNT tree

This directory is the drop-in piece. It is *not* built here — the LiberNT build
lives in its own checkout — so treat it as a reviewed patch to carry over, not
as something this repository proves.

## What goes where

| From here | To LiberNT | Notes |
|---|---|---|
| `modules/precall/CMakeLists.txt` | `modules/precall/CMakeLists.txt` | the build glue below |
| the whole crate workspace | `modules/precall/` | `Cargo.toml`, `Cargo.lock`, `crates/` — copy verbatim, drop `ai/`, `web/`, `deploy/`, `docker-compose.yml` |
| — | `modules/CMakeLists.txt` | add one line: `add_subdirectory(precall)` |

`modules/` is where LiberNT keeps third-party code, which is what PreCall is
until the project decides otherwise. If the maintainers prefer a first-party
service, `base/services/precall/` is the other honest home; nothing in the
workspace depends on the path.

## Why a cargo custom target and not `add_executable`

LiberNT's CMake builds C/C++ translation units with its own headers and import
libraries. PreCall is a Rust workspace whose `build.rs`-free crates are compiled
by rustc for `x86_64-pc-windows-gnu` — the same PE/COFF ABI, a different
compiler. Wrapping the workspace as an `add_custom_target` keeps cargo's
dependency graph intact instead of hand-listing 40 source files in CMake, and it
keeps the repository usable outside LiberNT.

The fragment is written against LiberNT's conventions but **has not been run
inside a LiberNT build**. Verify it with a normal LiberNT configuration before
opening the PR there:

```bash
./configure.sh
cd output-<toolchain>-amd64-<type>
ninja precall
```

## Build prerequisites

* `rustup target add x86_64-pc-windows-gnu` (and `i686-pc-windows-gnu` for
  32-bit images).
* The MinGW-w64 cross gcc for each width (`gcc-mingw-w64-x86-64`,
  `gcc-mingw-w64-i686` on Debian/Ubuntu): `cc-rs` compiles the C in the
  dependency graph with it.
* `nasm`: `aws-lc-rs` assembles its x86-64 code with it. PreCall selects
  `ring` at run time, but `tokio-rustls`' default feature still pulls
  `aws-lc-rs` into the build; see the follow-up in `docs/libernt.md`.

No Microsoft SDK, import libraries or MSVC runtime are needed.

## Manual build, without CMake

This always works and is the fallback if the fragment needs adjusting:

```bash
rustup target add x86_64-pc-windows-gnu
cargo build --release --target x86_64-pc-windows-gnu \
    -p precall-client -p precall-probe
# target/x86_64-pc-windows-gnu/release/precall-client.exe
# target/x86_64-pc-windows-gnu/release/precall-probe.exe
```

Copy both into the image (`%SystemRoot%\System32`), then:

```powershell
precall-probe --require-capture     # must exit 0
precall-client enroll --server <broker>:3390 --psk <token>
precall-client install-service
precall-client run                  # or: sc start Precall
```

The probe is the acceptance test for the *port*; the client run is the
acceptance test for the *deployment*. `docs/libernt.md` has the full matrix and
verification plan.

## Headers and license lines LiberNT requires

New files in LiberNT start with a header carrying a `PROJECT`, `LICENSE`,
`PURPOSE`, and a `COPYRIGHT` line, and the commit must follow `.gitmessage`
with a real name and e-mail. The files in this directory are written in that
shape:

```
/*
 * PROJECT:     PreCall
 * LICENSE:     GPL-2.0-or-later (https://spdx.org/licenses/GPL-2.0-or-later)
 * PURPOSE:     ...
 * COPYRIGHT:   Copyright 2026 <author>
 */
```

Rust sources carry the short form `// SPDX-License-Identifier: GPL-2.0-or-later`
already. The license question itself — PreCall was `GPL-2.0-only`, LiberNT is
`GPL-3.0-or-later` — is settled by the relicensing in this branch; see
`docs/libernt.md`.

## What still has to be decided on the LiberNT side

* Whether the component is `modules/` (third-party) or a first-party service.
* Whether `Windows.Media.Ocr` gets an implementation, or OCR moves server-side
  (the trade-off is written up in `docs/libernt.md`).
* Whether LiberNT's SCM can host a client that must capture the interactive
  desktop, and how that is spelled in a service entry.
