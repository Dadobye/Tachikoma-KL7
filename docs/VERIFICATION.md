# Verification record

Documentation and offline checks were prepared on December 6, 2026. The device owner's successful flash and boot-mode tests were reported on the same date. The target is the KL7 implementation and reference binary in this folder.

## Device test report

The owner of a TECNO Spark 30 Pro (KL7) confirmed successful flashing and the following physical button tests on December 6, 2026:

| Test | Reported result |
| --- | --- |
| Flash the patched LK image | Successful |
| Boot with Power + Volume Down | Enters Fastboot |
| Boot with Power + Volume Up | Enters recovery |
| Boot with Power | Boots normally |
| USB Fastboot detection, follow-up report | Detected |
| `fastboot devices`, `getvar product`, `getvar current-slot`, `reboot` | Owner reports the instructed tests successful as a group |

These are device-owner reports. Raw host output, exact query results, and button hold timings were not supplied.

## Power-off charging

On December 6, 2026, the owner reported the instructed power-off charging checks successful as a group: charger connection without buttons, Volume Down alone, battery comparison, Power, and unplug behavior. Individual battery percentages, charging current, timing, and per-case logs were not supplied.

The charging animation still stops at a lightning logo. Earlier inspection found missing charger UI integration in the active ROM, but no trace of the failed KPOC boot or controlled physical comparison with the exact LK input established the cause. The charging animation remains unresolved, and an LK contribution has not been ruled out.

## Reference files

| Item | Value |
| --- | --- |
| Platform strings | `kl7_h8916`, MT6789 |
| Reference firmware | `v1096`, identified by the device owner |
| Input and output size | 2,430,528 bytes each |
| Upstream source revision | `2a5c02f409951863e6462cd8d567622e6eb65c5f` |
| CLI profile | Explicit `kl7` |
| Reference output filename | `tachikoma-KL7-v1096.bin` |
| Exact pattern occurrences in the reference input | One |
| Unequal code bytes | 16 |
| Unequal digest bytes | 32 |
| Total unequal bytes | 48 |

Whole-file input SHA-256:

```text
92e136299288e47f39776e38c32af776dffd17ad064c11cdd8051b00a98d1a63
```

Whole-file `tachikoma-KL7-v1096.bin` SHA-256:

```text
3ecb14d6f6e98582eee9b6a6eebac7c7e5509fd2e997856282d2db87e3cd4528
```

Local `patch_lk_fastboot.py` SHA-256:

```text
5687869b2c2e5d948ef8808fe6d3ad8d1195dca02bdd858f9fdc54d4a9afb31b
```

Pinned upstream `patch_lk_fastboot.py` SHA-256:

```text
72f0d008ad78eab52d1e3329e844576dd9c8a4907fa4415d124fb376a860a1ec
```

The supplied DTBO was inspected in the preceding analysis. Its recorded SHA-256 is:

```text
c1b7431e9ffee835e64fe27fb6a22c57429a28dcf8446809b38aa15fcae1dff9
```

That DTBO is no longer present in this publication folder and was not sampled from a live partition during this task. The stored earlier result maps recovery to keypad index `0`, factory to index `1`, and the first two keypad codes to `115` / Volume Up and `114` / Volume Down.

## Input provenance

The original input file was no longer available when this documentation was requested. The private reference used for the new CLI checks was reconstructed as follows:

1. Find the unique recorded 32-byte KL7 replacement in the existing output.
2. Restore its corresponding original 32-byte pattern.
3. Recompute the LK payload digest over file bytes `[0x200, 0xC8800)` and write that digest into the existing wrapper.
4. Require the resulting **whole-file** SHA-256 to equal the previously recorded original input hash above.

The equality check passed. This is a hash-matching reconstruction of the earlier supplied file, not a fresh partition dump or an independently obtained OEM-stock image. The reconstructed file and all test outputs stayed in a private temporary workspace.

## Actual CLI observations

The checked script uses only standard-library imports and writes its selected output path. Tests executed it with disposable input/output files and Python bytecode writing disabled. The source and the supplied output binary were rechecked afterward.

| Case | Exit code | Output written | Observation |
| --- | --- | --- | --- |
| Explicit `kl7` on the hash-matching input | `0` | Yes | Output is byte-identical to `tachikoma-KL7-v1096.bin` |
| Device argument omitted | `0` | Yes | Selects default KJ7 and produces the generic auto-scan variant |
| Input already contains the KL7 patch | `1` | No | Exact KL7 pattern is absent; auto fallback is disabled |
| Synthetic stock-policy signature in LK | `1` | No | LK Fenrir policy check rejects it |
| Synthetic stock-policy signature in `bl2_ext` | `1` | No | `bl2_ext` policy check rejects it |
| Corrupted LK cert2 digest | `1` | No | Matching digest block is not found |
| Modified KL7 code pattern with a repaired digest | `1` | No | Profile mismatch is rejected after the digest check |
| Synthetic non-wrapper cert2 outer tag | `0` | Yes | Existing validator limitation: an early matching hash block is sufficient |

The final row is an observed weakness, not a successful rejection test. It is preserved in the documentation so that the source is not presented as having upstream's explicit wrapper-tag protection.

When the device argument is omitted, the observed generic output's SHA-256 is:

```text
d93279687aa09b9f342a589f6f8a3b7929f6ff471f9bc845fdfbca53f2011686
```

That output is not the KL7 artifact documented here. This is why every usage example passes `kl7`.

## Static integrity checks

The binary inspection checked the following properties:

- The new Power call targets `detect_key` at `LK+0x1A4FC` with argument `2`.
- The `cbnz` at `0xA6CC` targets `0xA6B0`, the existing `mov w8, #99` stub.
- The no-Volume-Down branch targets `0xA6D4`.
- The code differences are confined to the five instruction words listed in [Changes](CHANGES.md).
- The 32-byte cert2 payload digest matches the modified LK and padding.
- The existing wrapper's header digest matches the unmodified LK header.
- All subimage headers, unrelated payloads, and the signed certificate suffix are unchanged.

The Python source diff was checked against the exact pinned upstream source and the local script. Its intended use is to show this source revision, not to apply blindly to a future upstream version.

A follow-up `lk_a` readback captured on December 6, 2026 is 4,194,304 bytes, with SHA-256 `7272377c0deb84b23843f2e6050ddf8158a4317c41d8cfa40e449650379038c9`. It matches the delivered image in full; its first 2,430,528 bytes match `tachikoma-KL7-v1096.bin`. A control-flow model with stubbed key/factory returns passed 16 cases. That model checks branch outcomes, not physical key timing or a complete boot.

## Documentation and diagrams

The Markdown uses fenced Mermaid flowcharts, the format documented by [GitHub](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams). Only basic flowchart syntax is used; no beta diagram types or externally hosted rendering is required.

Local checks cover Markdown links, all eight Mermaid blocks, parity with the eight `.mmd` sources, the exact source diff, and preservation of the script/binary hashes. The Mermaid check is static. Neither GitHub rendering nor a local browser render was performed.

The tools used were Python `3.14.10`, Node.js `24.22.3`, and local `llvm-objdump` for AArch64 disassembly. Python 3.10 is the source-level minimum implied by the type syntax, not an independently tested runtime in this session.

## Remaining verification limits

USB Fastboot detection and the listed commands from a computer are owner-reported successful; raw host logs and firmware-transfer tests are unavailable. Actual `proinfo` contents, vendor-gate values, and key hold timing were not measured. Other firmware revisions, a fully corrupted boot chain, OEM signing, CTS/VTS, and strict DER validation were not verified.

The [machine-readable summary](verification.json) records hashes, test observations, and these evidence boundaries without including firmware payloads.
