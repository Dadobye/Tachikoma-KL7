# Test record

The offline checks below cover the KL7 script and reference binary. The owner supplied the flash and boot-mode results.

## Device test report

The owner of a TECNO Spark 30 Pro (KL7) confirmed successful flashing and the following physical button tests:

| Test | Reported result |
| --- | --- |
| Flash the patched LK image | Successful |
| Boot with Power + Volume Down | Enters Fastboot |
| Boot with Power + Volume Up | Enters recovery |
| Boot with Power | Boots normally |
| USB Fastboot detection, follow-up report | Detected |
| `fastboot devices`, `getvar product`, `getvar current-slot`, `reboot` | Owner reports the instructed tests successful as a group |

The owner supplied these results without raw host output, exact query values, or button hold timings.

## Power-off charging

The owner reported the charging and button checks working as a group: charger connection without buttons, Volume Down alone, battery comparison, Power, and unplug. Individual battery percentages, current, timing, and logs were not supplied.

The animation stays at a lightning logo. Earlier inspection found missing charger UI integration in the active ROM. There is still no trace of the failed KPOC boot or controlled physical comparison with the exact LK input, so the cause remains unresolved and LK has not been ruled out.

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

The DTBO inspected earlier had this SHA-256:

```text
c1b7431e9ffee835e64fe27fb6a22c57429a28dcf8446809b38aa15fcae1dff9
```

That DTBO is no longer in this folder and was not read from a live partition during the documentation checks. The earlier analysis maps recovery to index `0`, factory to index `1`, and the first two keypad codes to `115` / Volume Up and `114` / Volume Down.

## Input provenance

The original input was unavailable when the documentation was first written. The CLI checks used a private reconstruction:

1. Find the unique recorded 32-byte KL7 replacement in the existing output.
2. Restore its corresponding original 32-byte pattern.
3. Recompute the LK payload digest over file bytes `[0x200, 0xC8800)` and write that digest into the existing wrapper.
4. Require the resulting **whole-file** SHA-256 to equal the previously recorded original input hash above.

The whole-file hash matched the recorded input hash. This reconstructs the earlier supplied file; no fresh partition dump or independent OEM-stock image was used. The reconstructed file and test outputs stayed in a private temporary workspace.

## Actual CLI observations

The script ran against disposable files with Python bytecode writing disabled. The source and reference binary hashes were checked again afterward.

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

The last case exposes the missing outer-tag check. The script accepts that synthetic input.

When the device argument is omitted, the observed generic output's SHA-256 is:

```text
d93279687aa09b9f342a589f6f8a3b7929f6ff471f9bc845fdfbca53f2011686
```

That hash belongs to the generic Volume-Down-only output. Pass `kl7` to reproduce the reference KL7 binary.

## Static integrity checks

The binary inspection checked the following properties:

- The new Power call targets `detect_key` at `LK+0x1A4FC` with argument `2`.
- The `cbnz` at `0xA6CC` targets `0xA6B0`, the existing `mov w8, #99` stub.
- The no-Volume-Down branch targets `0xA6D4`.
- The code differences are confined to the five instruction words listed in [Changes](CHANGES.md).
- The 32-byte cert2 payload digest matches the modified LK and padding.
- The existing wrapper's header digest matches the unmodified LK header.
- All subimage headers, unrelated payloads, and the signed certificate suffix are unchanged.

`UPSTREAM.patch` matches the diff between the pinned upstream revision and this script. Check it against the target revision before applying it elsewhere.

A follow-up `lk_a` readback is 4,194,304 bytes, with SHA-256 `7272377c0deb84b23843f2e6050ddf8158a4317c41d8cfa40e449650379038c9`. It matches the delivered image in full; its first 2,430,528 bytes match `tachikoma-KL7-v1096.bin`. A control-flow model with stubbed key/factory returns passed 16 cases. That model checks branch outcomes, not physical key timing or a complete boot.

## Documentation and diagrams

The diagrams use basic Mermaid flowcharts in [GitHub Markdown](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams).

Local checks cover links, the eight Mermaid blocks and their matching `.mmd` sources, the source diff, and the script/binary hashes. The diagram checks are static; browser and GitHub rendering remain untested.

The tools used were Python `3.14.10`, Node.js `24.22.3`, and local `llvm-objdump` for AArch64 disassembly. Python 3.10 is the source-level minimum implied by the type syntax, not an independently tested runtime in this session.

## Remaining verification limits

The owner reported USB detection and Fastboot queries/reboot working. Firmware transfer over Fastboot is untested. The checks did not measure `proinfo`, vendor-gate values, or key hold timing, and do not cover other firmware revisions, a fully corrupted boot chain, OEM signing, CTS/VTS, or strict DER validation.

Hashes and results are also in [verification.json](verification.json). The [reference binary](../prebuilt/tachikoma-KL7-v1096.bin) and its [checksum](../prebuilt/tachikoma-KL7-v1096.bin.sha256) are included under `prebuilt/`.
