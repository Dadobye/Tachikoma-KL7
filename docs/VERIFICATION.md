# Test record

The checks below cover the v1077 script and reference binary. Device results come from the owner.

## Device test report

The owner of a TECNO Spark 30 Pro (KL7) confirmed these results with `tachikoma-kl7-v1077.bin`:

| Test | Reported result |
| --- | --- |
| Flash the patched LK image | Successful |
| Boot with Power + Volume Down | Enters Fastboot |
| Boot with Power + Volume Up | Enters recovery |
| Boot with Power | Boots normally |
| USB Fastboot detection | Detected |
| `fastboot devices`, `getvar product`, `getvar current-slot`, `reboot` | Owner reports the instructed tests successful as a group |

Raw host output, query values, hold timings, and partition readback are unavailable. The `v1077` label comes from the filename; the firmware build version has not been independently verified.

## Power-off charging

Offline charging remains unconfirmed, including battery measurements, animation, buttons, and unplug behavior.

## Reference files

| Item | Value |
| --- | --- |
| Platform strings | `kl7_h8916`, MT6789 |
| Artifact version label | `v1077`, from the supplied filename |
| Input and output size | 2,439,504 bytes each |
| Upstream source revision | `2a5c02f409951863e6462cd8d567622e6eb65c5f` |
| CLI profile | Explicit `kl7`, automatic fallback disabled |
| Reference output filename | `tachikoma-kl7-v1077.bin` |
| Exact pattern occurrences in the reconstructed input | One |
| Unequal code bytes | 16 |
| Unequal digest bytes against the historical input | 31 |
| Total unequal bytes against the historical input | 47 |
| Total unequal bytes against the digest-valid staging copy | 48 |

Whole-file historical input SHA-256:

```text
eda699e2d4b90a6120978951448790f71d40ebe01c4d1165950d5b18b40e725b
```

Whole-file digest-valid staging copy SHA-256:

```text
f6a65ae4a8e55865fc911912f6da1b0904f9aff533b9c2e11f8ff3fe3f228fa9
```

Whole-file `tachikoma-kl7-v1077.bin` SHA-256:

```text
8fc1cde24168c6e2be65057d41a793a02bdcb1e3874d4d9d9e74c44b9d3252de
```

Local `patch_lk_fastboot.py` SHA-256:

```text
4e158e89bff94c22082d4dde93cf84a372122dc274da8530bf8e34b0ae7d06e5
```

Pinned upstream `patch_lk_fastboot.py` SHA-256:

```text
72f0d008ad78eab52d1e3329e844576dd9c8a4907fa4415d124fb376a860a1ec
```

The earlier v1096 DTBO analysis used SHA-256 `c1b7431e9ffee835e64fe27fb6a22c57429a28dcf8446809b38aa15fcae1dff9` and mapped recovery to index `0`, factory to index `1`, and keypad codes to `115` / Volume Up and `114` / Volume Down. No v1077 target DTBO was captured. Its embedded base DTB lacks those overlay properties.

## Input provenance

The original input was unavailable. Reproduction used private copies reconstructed from the output:

1. Restore the original 32-byte pattern and stored LK digest, `81031deb...`. Require the whole-file hash to match the recorded input hash, `eda699e2...`.
2. Run the patcher on that input. It rejects the mismatched digest with exit `1` and writes no output.
3. In a separate copy, refresh only the LK digest over `[0x200, 0xC9900)` to `0149c365...`. Require staging hash `f6a65ae4...`, then run explicit `kl7`. The output matches the reference byte for byte.

The digest mismatch's origin is unknown. The script has no automatic repair. These copies reproduce the recorded files; no independent OEM-stock image or new partition dump was used.

## Actual CLI observations

Eleven cases ran against disposable files with Python bytecode writing disabled. Source and existing artifact hashes were checked afterward:

| Case | Exit code | Output written | Observation |
| --- | --- | --- | --- |
| Recorded input with mismatched LK digest | `1` | No | Matching Fenrir digest block is not found |
| Explicit `kl7` on the digest-valid staging copy | `0` | Yes | Byte-identical to `tachikoma-kl7-v1077.bin` |
| Device argument omitted, using the staging copy | `0` | Yes | Selects default KJ7 and produces the generic Volume-Down-only variant |
| Input already contains the KL7 patch | `1` | No | Exact KL7 pattern is absent; automatic fallback is disabled |
| Synthetic stock-policy signature in LK | `1` | No | LK Fenrir policy check rejects it |
| Synthetic stock-policy signature in `bl2_ext` | `1` | No | `bl2_ext` policy check rejects it |
| Corrupted LK cert2 digest | `1` | No | Matching digest block is not found |
| Modified KL7 code pattern with a valid refreshed digest | `1` | No | Exact profile mismatch is rejected |
| Synthetic cert2 outer tag changed to `0x30` | `0` | Yes | Known validator limitation: early matching hash block is sufficient |
| v1077 script on valid v1096 input | `1` | No | v1077 pattern is absent |
| v1096 script on valid v1077 input | `1` | No | v1096 pattern is absent |

The synthetic outer-tag case is accepted by the inherited local validator. It is not a genuine OEM-stock test or proof of strict certificate validation. No genuine stock image was tested.

The omitted-device output has SHA-256:

```text
4b8185e1d69aa97f94948e054e0cbd8d601da9574304e99c6d02e4cb32beec22
```

That hash belongs to the generic Volume-Down-only output. Pass `kl7` explicitly to reproduce `tachikoma-kl7-v1077.bin`.

## Static integrity checks

- The Power call targets `detect_key` at `LK+0x1A6AC` with argument `2`.
- The `cbnz` at `0xA6CC` targets the existing `mov w8, #99` stub at `0xA6B0`.
- The no-Volume-Down branch targets `0xA6D4`.
- The original factory call targets `0x63B08`; its comparison with `proinfo[0x332] == 1` was inspected.
- Code differences are confined to the five instruction words in [Changes](CHANGES.md).
- All 12 subimages parse to the exact end of the file. Headers, unrelated payloads, and the signed certificate suffix match the hash-verified reconstruction.
- Fenrir override header/payload hashes match for LK, `bl2_ext`, and AEE. The DTB certificate has no Fenrir override; its signature was not verified.
- The `prebuilt/` image matches the supplied reference binary and its SHA-256 checksum.

The 16-case key-path model supplies reader returns `0` through `3` for both calls. It checks Volume Down's bit-0 test, Power's nonzero test, and the resulting branch destinations. It does not emulate hardware, physical timing, earlier mode gates, or a complete boot.

The v1077 and v1096 scripts differ only in the KL7 pattern and replacement. [UPSTREAM.patch](UPSTREAM.patch) matches the complete diff from the pinned upstream source to the v1077 script.

## Documentation and diagrams

The eight Mermaid flowcharts match their standalone sources in [diagrams](diagrams/INDEX.md). Local checks cover links, shell syntax, profile literals, instruction-table bytes, source diff, license, and checksums. Diagram checks are static; browser and GitHub rendering are untested.

The tools used are Python `3.14.10`, Node.js `24.22.3`, and local `llvm-objdump` for AArch64 disassembly. Python 3.10 is the source-level minimum implied by the type syntax; it was not separately exercised.

## Remaining verification limits

Offline charging and firmware transfer over Fastboot are untested. No partition readback, target DTBO, key hold timing, or live vendor/proinfo values were collected. Other firmware revisions, OEM signing, CTS/VTS, strict DER validation, and behavior with a corrupted boot chain are outside these checks.

Hashes and results are in [verification.json](verification.json). The [reference binary](../prebuilt/tachikoma-kl7-v1077.bin) and [checksum](../prebuilt/tachikoma-kl7-v1077.bin.sha256) are under `prebuilt/`.
