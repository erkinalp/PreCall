<!-- SPDX-License-Identifier: GPL-2.0-or-later -->
# PreCall on LiberNT

LiberNT is a free NT operating system, a ReactOS fork that targets Windows 11
compatibility, and it ships no Recall. PreCall is the Recall substitute: the
client captures the desktop, the server indexes it, and the UI answers timeline
and search queries. This document is the porting contract between the two
projects: what the client needs, what LiberNT implements today, what happens
where the two do not meet, and what a maintainer has to verify on a booted
image before calling it done.

The branch does not replace the Windows 11 path. It makes the client *know*
which path it is on, so the same binary runs on both and the difference is
reported rather than hidden.

## What this branch adds

| Piece | File | Why |
|---|---|---|
| Backend selection | `crates/precall-client/src/capture.rs` | DXGI when it works, GDI screen reads when it does not, one logged decision |
| GDI backend | `crates/precall-client/src/gdi.rs` | composited desktop reads with no duplicator |
| Capability probes | `crates/precall-client/src/capabilities.rs` | the same calls the client makes, reported |
| Probe binary | `crates/precall-probe` | the report, runnable on Windows 11 and LiberNT without a broker |
| Honest degradation | `crates/precall-client/src/run.rs`, `ocr.rs` | a missing OCR engine is logged, not silently swallowed |
| Integration glue | `integration/libernt/` | what to copy into the LiberNT tree and how to build it |
| GNU cross-build CI | `.github/workflows/ci.yml` | `x86_64-pc-windows-gnu` and `i686-pc-windows-gnu` are now build-checked |

## License

PreCall is `GPL-2.0-or-later`. It was `GPL-2.0-only` until this branch: LiberNT
is `GPL-3.0-or-later` and its `CONTRIBUTING.md` forbids copying code whose
license is incompatible with the GNU GPL 3.0, and `GPL-2.0-only` is exactly that.
`GPL-2.0-or-later` is compatible with both the existing GPL-2.0 users of
PreCall and LiberNT's GPL-3.0, so this is the smallest change that unblocks
inclusion without taking anything away from current users. The copyright holder
made the change; no third-party code in the tree is affected (the dependency
set — `windows`, `rustls`, `axum`, `rusqlite`, `image`, `aes-gcm` — is
permissively licensed and GPL-compatible).

LiberNT's rules for new files also apply to anything that lands in their tree:
an SPDX identifier and a `COPYRIGHT` line in each new file, and their commit
template. Everything under `integration/libernt/` follows that shape.

## Why the client is cross-built for `*-pc-windows-gnu`

LiberNT builds its user-mode components with its own toolchain and exports the
Win32 ABI; it does not ship the Microsoft SDK, import libraries or MSVC runtime
that `*-pc-windows-msvc` expects. The `windows-gnu` targets instead link against
a MinGW-w64 CRT that Rust ships self-contained, and PE/COFF is the same. The
build is therefore checked with:

```bash
rustup target add x86_64-pc-windows-gnu i686-pc-windows-gnu
cargo check --target x86_64-pc-windows-gnu -p precall-client -p precall-probe
cargo check --target i686-pc-windows-gnu  -p precall-client -p precall-probe
```

On a fresh host that means three prerequisites: the MinGW-w64 cross gcc for each
width (cc-rs uses it for the C in the graph), `nasm` (aws-lc-rs assembles its
x86-64 code with it), and nothing from Microsoft — no SDK, import libraries or
MSVC runtime.

This is a **build** check, not a run check: it proves the client and the probe
compile and link against the Windows ABI for both widths, not that LiberNT
implements every call. The probe is what settles that, on a booted image.

`INFO_NEEDED` — one thing this cannot prove: whether LiberNT's `msvcrt` exports
everything Rust's `std` imports for `windows-gnu` (`__C_specific_handler`,
`_beginthreadex`, TLS callbacks, `__stdio_common_*`). If the client fails to
start with an unresolved import, that list is the first place to look, and the
fix belongs in LiberNT's CRT, not in a workaround here.

## Capture: what LiberNT actually provides

The design document assumed DXGI Desktop Duplication. LiberNT's DXGI is not a
stub: `dll/directx/wine/dxgi/duplication.c` implements `IDXGIOutputDuplication`
by blitting the screen into a DIB and diffing it against the previous frame
(`dxgi_output_duplication_capture`, `dirty_count`, `TotalMetadataBufferSize`),
and it returns a frame on the first `AcquireNextFrame`. That is the same
mechanism the GDI fallback in this branch uses, so on LiberNT the preferred
path is expected to work **and to report dirty rectangles**.

Two consequences shaped the code:

* **A duplicator must deliver a frame to count as working.** `DxgiSource::open`
  waits up to 2 s for the first frame. A declared-but-unimplemented
  `DuplicateOutput` that opens and stays silent would otherwise produce a
  client that heartbeats forever and captures nothing — the failure mode the
  project already refuses elsewhere.
* **`AccessLost` is normal, not fatal.** A desktop size change makes
  `AcquireNextFrame` return `DXGI_ERROR_ACCESS_LOST`; the backend reopens once,
  and only a failed reopen ends the capture thread.

The GDI backend remains the fallback for systems where the duplicator is
unavailable (another client holds it, D3D11 cannot create a device, or the
interface is absent). It reads the composited desktop through the display
driver's mirror of DWM's frame — LiberNT documents that contract in
`sdk/include/libernt/dwmframe.h` (`CDD_ESCAPE_MIRROR_FRAME` =
"gives CDD a composed frame for screen reads", `CDD_ESCAPE_MIRROR_NEEDED` =
"non-zero when screen reads need DWM's copy of the composed desktop"), and
`subsystems/win/win32k/drivers/displays/cdd/escape.c` implements it. It has no
change metadata, so the run loop's pixel hash decides what is new and the
backend paces itself to the configured cadence.

## API matrix

Evidence is a path in the LiberNT tree at the time of writing (2026-12-12,
`master`). "Probe decides" means the client does not assume the answer: it
tries the call and reports what happened.

| Capability | Windows 11 | LiberNT | PreCall behaviour |
|---|---|---|---|
| `IDXGIOutputDuplication` | native (DWM path) | implemented over GDI screen reads: `dll/directx/wine/dxgi/duplication.c` | preferred backend; requires one delivered frame |
| `DXGI_ERROR_ACCESS_LOST` / `WAIT_TIMEOUT` | documented | implemented (`AcquireNextFrame`) | reopen on access lost; `None` on timeout |
| GDI screen reads | supported, returns the composed desktop | `sdk/include/libernt/dwmframe.h`, `subsystems/win/win32k/drivers/displays/cdd/escape.c`, test `modules/rostests/kmtests/win32ss/CddDisplay.c` | fallback backend |
| `SetWindowDisplayAffinity` | documented | declared `sdk/include/psdk/winuser.h`, apitest `modules/rostests/apitests/user32/WindowDisplayAffinity.c` | privacy gate before encoding |
| UI Automation (`CUIAutomation`) | native | `dll/win32/uiautomationcore/` | browser URL rows; absent → no web rows |
| WASAPI loopback | native | `dll/win32/mmdevapi/`; no `audioses.dll` — loopback path unverified | opt-in; probe reports |
| Service Control Manager | native | ReactOS SCM lineage | `install-service`, SCM-hosted mode |
| Registry (`HKCU`) | native | `dll/win32/advapi32/` | enrollment persistence |
| `Windows.Media.Ocr` | native, needs a language pack | **absent** — no IDL under `sdk/include/psdk/`, no `dll/win32/windows.media.ocr/` | no OCR regions; warned at startup, reported by the probe |
| `Windows.Graphics.Imaging.SoftwareBitmap` | native | IDL only (`sdk/include/psdk/windows.graphics.imaging.idl`); implementation unverified | only the OCR path needs it |
| `Windows.Storage.Streams` (`DataWriter`) | native | IDL `sdk/include/psdk/windows.storage.streams.idl`, `dll/win32/windows.storage/` | only the OCR path needs it |
| `Windows.Graphics.Capture` | native | IDL only (`sdk/include/psdk/windows.graphics.capture.idl`), no implementation DLL | not used by the client |

The matrix is deliberately blunt: an API that is declared in an IDL and has no
implementation is listed as absent, because that is what a client finds at run
time. Both absences are confined to the OCR path, which is why OCR is a
degradation and not a blocker.

## The one real gap: OCR (Click-to-Do text)

Recall's Click-to-Do is built on word-level regions, and PreCall produces them
client-side with `Windows.Media.Ocr`. LiberNT does not implement it, so a
capture on LiberNT carries pixels and metadata but no text regions: timeline and
image search work, full-text search over screen text does not.

This branch makes that visible (startup warning, probe line) and leaves the
implementation as a decision with two defensible options:

1. **Implement `Windows.Media.Ocr` in LiberNT.** Correct long-term, and it is a
   real subsystem: the IDL (`Windows.Media.Ocr.idl`), the WinRT activation
   surface, `OcrEngine::TryCreateFromUserProfileLanguages` /
   `AvailableRecognizerLanguages` / `RecognizeAsync`, `OcrResult` →
   `OcrLine` → `OcrWord`, and a recognizer backend. The recognizer is the hard
   part; the API shell without a model must return no languages rather than
   empty results, so callers see "install a language pack" exactly as on
   Windows. This is a LiberNT PR, not a PreCall one, and it needs a booted
   image to verify.
2. **OCR on the server.** Pixels already reach the server, so there is no
   privacy cost, and the AI service is where the models live. This is a
   PreCall change (`/ocr` in `ai/`, a client switch to stop sending regions),
   and it would change what "on-device OCR" means for *every* deployment,
   including Windows 11, so it should be a deliberate product decision rather
   than a porting shortcut.

Doing neither is also valid: the captures are complete, and a later backfill can
OCR the stored screenshots when an engine exists. What is not valid is
reporting an empty `regions` list as if the screen had no text, which is why the
warning exists.

## Running the probe

`precall-probe` runs the client's own probes and prints the answer. Run it on
Windows 11 first: that is the baseline every LiberNT check is compared against,
per LiberNT's `AGENTS.md` ("run the same test on Windows 11 and compare the
results check by check").

```powershell
precall-probe                     # table
precall-probe --json              # machine readable
precall-probe --require-capture   # exit 1 when no capture path exists
```

Expected on Windows 11: `dxgi-duplication ok`, `winrt-ocr ok` (with a language
pack), everything `ok`, verdict `parity`.

Expected on LiberNT today: `dxgi-duplication ok` (GDI-backed duplicator),
`gdi-screen-read ok`, `winrt-ocr missing`, possibly `wasapi-loopback missing`;
backend `dxgi`, verdict `degraded` — capturing works, Click-to-Do text does not.

A `dxgi-duplication missing` with `gdi-screen-read ok` on LiberNT is not a port
failure: it means the duplicator refused (another client, no D3D11 device) and
the fallback took over. The verdict line says which.

## Verification plan (what a maintainer runs)

1. **Windows 11 baseline.** `precall-probe --json > win11.json`; run the client
   against a broker and capture one desktop. This pins the behaviour the port
   must not change.
2. **Build.** Both GNU targets compile (CI does this on every push).
3. **LiberNT amd64 image.** Copy `precall-client.exe` and `precall-probe.exe`,
   run the probe, then run the client against a broker on the LAN and confirm:
   a frame arrives, `/timeline` shows it, `/snapshot/{id}` is the desktop, and
   the log names the backend.
4. **Fallback.** Run the probe with a second duplicator already attached (or
   with D3D11 unavailable) and confirm `backend gdi` and a captured frame.
5. **Privacy.** Open a window that sets `WDA_EXCLUDEFROMCAPTURE` and confirm no
   capture is archived while it is foreground — on both backends. This is the
   check most likely to differ, because a GDI screen read is filtered by the
   compositor, not by DXGI.
6. **Service.** `precall-client install-service`, start it, confirm captures
   continue after logoff/logon.

Record the probe output with each result; it is the cheapest way to tell a
backend problem from an API problem.

## Known gaps

* `INFO_NEEDED`: whether LiberNT's CRT satisfies Rust `std`'s `windows-gnu`
  imports (see above).
* `INFO_NEEDED`: whether a screen read on LiberNT honours
  `WDA_EXCLUDEFROMCAPTURE` for the DWM mirror frame. If it does not, the
  client-side privacy gate still stops the capture (it asks the window for its
  affinity before encoding), but the pixels were read; that is worth knowing.
* `INFO_NEEDED`: WASAPI loopback through `mmdevapi` without `audioses.dll`.
* Service account: PreCall assumes it runs in the interactive user's session
  (it captures that desktop). Whether LiberNT's SCM supports that mode for a
  service is not verified here.
* One provider too many: `rustls` is configured for `ring`, but
  `tokio-rustls`' default feature still pulls `aws-lc-rs` into the graph, so
  both are built and `precall-broker/src/tls.rs` has to pick one at run time.
  Disabling `tokio-rustls`' default features would drop the C/asm dependency and
  the choice; it touches the server tier's build, so it belongs in its own
  change, not in a porting branch.
* Arm64: Rust has `aarch64-pc-windows-gnullvm` but it is not build-checked in
  CI. LiberNT targets arm64, so this is the next target to add once the amd64
  path is proven.

## Files to copy into the LiberNT tree

See `integration/libernt/README.md`. The short version: the whole workspace
under `modules/precall/`, plus the CMake fragment that builds the two PE
binaries with cargo, plus SPDX/COPYRIGHT headers in the files LiberNT's rules
require.
