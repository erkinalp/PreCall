#
# PROJECT:     PreCall
# LICENSE:     GPL-2.0-or-later (https://spdx.org/licenses/GPL-2.0-or-later)
# PURPOSE:     LiberNT build glue for the PreCall Rust workspace
# COPYRIGHT:   Copyright 2026 Erkinalp <erkinalp9035@gmail.com>
#
# PreCall is a Rust workspace, so this file does not list sources: it drives
# cargo for the two binaries LiberNT ships and installs the PE files it
# produces. The workspace is expected to sit next to this file
# (modules/precall/Cargo.toml, modules/precall/crates/...).
#
# NOT EXERCISED INSIDE A LIBERNT BUILD YET. The conventions are LiberNT's
# (one directory per module, CMakeLists at its root, parent adds the
# subdirectory); the cargo invocation is PreCall's. Verify with
#   ./configure.sh && ninja precall
# before sending this to the LiberNT tree.

# The ABI LiberNT exports is the Windows one, and cargo's windows-gnu targets
# ship their own MinGW-w64 CRT, so no Microsoft SDK is needed on the build host.
set(PRECALL_RUST_TARGET "x86_64-pc-windows-gnu" CACHE STRING
    "Rust target triple used to build the PreCall binaries")

set(PRECALL_CARGO_TARGET_DIR "${CMAKE_CURRENT_BINARY_DIR}/cargo")

find_program(PRECALL_CARGO cargo REQUIRED)

add_custom_target(precall ALL
    COMMAND ${CMAKE_COMMAND} -E env
            "CARGO_TARGET_DIR=${PRECALL_CARGO_TARGET_DIR}"
            "CARGO_BUILD_TARGET=${PRECALL_RUST_TARGET}"
            ${PRECALL_CARGO} build --release --locked
                -p precall-client -p precall-probe
    WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}
    COMMENT "Building PreCall (cargo, ${PRECALL_RUST_TARGET})"
    VERBATIM)

set(PRECALL_RELEASE_DIR
    "${PRECALL_CARGO_TARGET_DIR}/${PRECALL_RUST_TARGET}/release")

install(FILES
    "${PRECALL_RELEASE_DIR}/precall-client.exe"
    "${PRECALL_RELEASE_DIR}/precall-probe.exe"
    DESTINATION bin)

# The probe is the acceptance test for the port: it runs the client's own
# capability checks and exits non-zero when no capture path exists. Run it on a
# booted image before trusting a client deployment (docs/libernt.md).
