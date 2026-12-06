# KL7 source and binary changes

These notes cover the `kl7` profile and `tachikoma-KL7-v1096.bin`, for firmware `v1096` as identified by the owner. The generic scanner inherited from upstream still produces a Volume-Down-only patch.

The upstream comparison is [RapliVx/Tachikoma at `2a5c02f409951863e6462cd8d567622e6eb65c5f`](https://github.com/RapliVx/Tachikoma/blob/2a5c02f409951863e6462cd8d567622e6eb65c5f/patch_lk_fastboot.py). [UPSTREAM.patch](UPSTREAM.patch) contains the complete source diff.

## Python changes

### Explicit KL7 profile

The script adds this entry to `DEVICES`:

```python
"kl7": {
    "name": "TECNO Spark 30 Pro (KL7)",
    "pattern": "20008052903f0094600000367463019420070036c00080528b3f009463e3ff97",
    "replacement": "20008052903f0094a0000036400080528d3f009420ffff351f2003d563e3ff97",
    "auto": False,
},
```

Each sequence is 32 bytes. The pattern occurs once in the reference input, at `LK+0xA6B8` / file `0xA8B8`. That count was checked separately; the script uses `find()` and does not check uniqueness.

Spaces between byte pairs are optional: `bytes.fromhex()` decodes `"20 00 80 52"` and `"20008052"` to the same four bytes.

The replacement keeps the Volume Down check and the downstream call at `LK+0xA6D4`, while reusing the instruction slots between them.

### Per-profile automatic fallback

Upstream falls back to its AArch64 scanner when the exact pattern is missing. This fork checks the profile's `auto` setting first:

```python
not patched and dev.get("auto", True)
```

KL7 sets `auto` to `False`, so a missing pattern returns an error. KJ7 still inherits `True`.

The default device is still `kj7`. Pass `kl7` explicitly to select the Power-plus-Volume-Down patch.

### Exact-match log offset and failure message

The exact-match log reports the pattern's start, `file_off`. Upstream adds `20`, an offset from its original pattern layout. This changes the message only.

If matching and any allowed scan fail, the error includes the selected device key. A successful scan sets `patched = True`.

### Certificate validation change

The local script adds:

```python
FENRIR_HASH_WINDOW_END = 0x80
```

It changes acceptance of the `FENRIR_OID + sha256(lk)` match from:

```python
if pos != -1:
```

to:

```python
if 0 <= pos < FENRIR_HASH_WINDOW_END:
```

The matching OID must start before cert2 offset `0x80`. The rest of the digest block can extend past that boundary.

The script also removes upstream's `c2[:1] in (b"\xa0", b"\x03")` check. Checking the hash position does not replace that outer-tag check.

A synthetic test changed only the reference cert2 outer tag to `0x30`. The script still wrote an output because the early hash block and Fenrir policy bytes matched. No genuine OEM-stock image was available for testing.

The LK and optional `bl2_ext` policy-signature checks remain. Header parsing, branch encoding, the generic scanner, hashing, and output writing are inherited from upstream. These notes describe the current validator, including the tag-check limitation.

### Explicit KL7 patcher workflow

An explicit `kl7` run follows these checks:

```mermaid
flowchart TB
    T_START["CLI explicitly selects kl7"] --> T_PARSE["Read image and parse subimages"]
    T_PARSE --> T_POLICY{"LK and optional bl2_ext<br/>Fenrir policy checks pass?"}
    T_POLICY -->|No| T_ABORT["Return error; do not write output"]
    T_POLICY -->|Yes| T_CERT{"LK cert2 subimage present?"}
    T_CERT -->|No| T_ABORT
    T_CERT -->|Yes| T_DIGEST{"Matching OID and LK digest<br/>start before cert2 offset 0x80?<br/>Outer tag is not checked"}
    T_DIGEST -->|No| T_ABORT
    T_DIGEST -->|Yes| T_MATCH{"Exact KL7 pattern found?"}
    T_MATCH -->|No, auto is disabled| T_ABORT
    T_MATCH -->|Yes| T_REPLACE["Replace the 32-byte KL7 pattern span"]
    T_REPLACE --> T_HASH["Hash modified LK using the validated range"]
    T_HASH --> T_UPDATE["Replace 32-byte LK cert2 digest"]
    T_UPDATE --> T_WRITE["Write output and print whole-file SHA-256"]
```

## Binary changes

These addresses apply to the reference image only. LK starts at file offset `0x200`; for LK code:

```text
file offset = LK-relative offset + 0x200
```

The exact profile replaces file bytes `[0xA8B8, 0xA8D8)`. The first two instructions and final instruction are retained. Five instruction words change within `[0xA8C0, 0xA8D4)`:

| File offset | LK offset | Before, file-byte order | After, file-byte order | Effect |
| --- | --- | --- | --- | --- |
| `0xA8C0` | `0xA6C0` | `60 00 00 36` | `A0 00 00 36` | No Volume Down now skips directly to `0xA6D4` |
| `0xA8C4` | `0xA6C4` | `74 63 01 94` | `40 00 80 52` | Factory-function call becomes `mov w0, #2` |
| `0xA8C8` | `0xA6C8` | `20 07 00 36` | `8D 3F 00 94` | Factory branch becomes `bl detect_key` |
| `0xA8CC` | `0xA6CC` | `C0 00 80 52` | `20 FF FF 35` | Old key-`6` argument becomes conditional Fastboot branch |
| `0xA8D0` | `0xA6D0` | `8B 3F 00 94` | `1F 20 03 D5` | Old key-`6` call becomes `nop` |

The instructions are little-endian AArch64. Some bytes in each changed instruction stay the same, giving 16 unequal bytes across five 4-byte words.

### Before

```asm
; LK-relative offsets
0xA6B0: mov  w8, #0x63
0xA6B4: b    0xA5FC
0xA6B8: mov  w0, #1
0xA6BC: bl   0x1A4FC             ; detect_key(1): Volume Down
0xA6C0: tbz  w0, #0, 0xA6CC
0xA6C4: bl   0x63494             ; check enable_factory
0xA6C8: tbz  w0, #0, 0xA7AC      ; return 0 -> Factory mode 4
0xA6CC: mov  w0, #6
0xA6D0: bl   0x1A4FC             ; key-6 result unused here
0xA6D4: bl   0x3460              ; downstream reason selector
```

The function at `0x63494` reads `proinfo[0x332]`, compares the byte with `1`, and returns `0` when equal, `1` otherwise. The old `tbz` selects Factory mode only when its return bit is zero. The actual device flag was not read.

### After

```asm
0xA6B0: mov  w8, #0x63
0xA6B4: b    0xA5FC
0xA6B8: mov  w0, #1
0xA6BC: bl   0x1A4FC             ; Volume Down
0xA6C0: tbz  w0, #0, 0xA6D4      ; not pressed -> downstream selector
0xA6C4: mov  w0, #2              ; Power key index
0xA6C8: bl   0x1A4FC             ; detect_key(2)
0xA6CC: cbnz w0, 0xA6B0          ; pressed -> existing Fastboot stub
0xA6D0: nop
0xA6D4: bl   0x3460
```

`detect_key(2)` reads PMIC Power. LK samples Volume Down and then Power; both must read as pressed. The patch adds no debounce or hold timer.

The new `cbnz` reaches `0xA6B0`, which loads `99` into `w8`. Its existing branch reaches `0xA5FC` and stores that byte at `LK+0xF31F0`. Later, `mt_boot_init()` compares the selected mode with `99` at `0xD0C0` and calls `0x572C` from `0xD0C8` for the Fastboot path.

No-Volume-Down and Volume-Down-without-Power now both reach the original downstream selector at `0xA6D4` without the old key-`6` call. The selector itself is unchanged.

## Fenrir digest update

| Property | Reference value |
| --- | --- |
| First LK cert2 wrapper | `A0 58`, Fenrir OVERRIDE |
| Digest file offset | `0xC930A` |
| Digest range | `[0xC930A, 0xC932A)` |
| Hashed file range | `[0x200, 0xC8800)` |
| Hashed content | LK payload and alignment padding |
| Length | 32 bytes |

Before:

```text
6fc1f54e76279c1b7786ae7a6f79735a6b560bd852e00ff73c607b9269f9b332
```

After:

```text
2496fb6961c387e84ba3e2dcc208297100d086115f04d12f7722c0619ec5ddca
```

The code change requires a new LK digest. The header digest still matches; the subimage headers and original X.509 suffix are unchanged. This updates Fenrir's hash override without OEM signing.

Whole-file SHA-256 is different from the LK payload digest because the container also includes headers, certificates, `bl2_ext`, `aee`, and the LK DTB.

## Byte counts and unchanged areas

- Profile replacement span: 32 bytes.
- Changed instruction-word span: 20 bytes across five instructions.
- Unequal instruction bytes: 16.
- Unequal digest bytes: 32.
- Total unequal bytes: 48 of 2,430,528.

All differences are in those code slots and the LK cert2 digest. The `bl2_ext`, `aee`, and `lk_main_dtb` payloads, subimage headers, and other certificate bytes match the reference input. The patch leaves `proinfo`, the kernel, and the Android framework alone.

See [Boot flow](BOOT_FLOW.md) for the branches and [Verification](VERIFICATION.md) for test results and limits.
