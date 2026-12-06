# Boot flow before and after the KL7 patch

This document follows the reference LK's `boot_mode_check()` at `LK+0xA55C` and the selected-mode dispatch in `mt_boot_init()` at `LK+0xD03C`. It covers the earlier priorities, the original and patched key branches, and dispatch. The unchanged downstream selector is summarized at its entry point.

All addresses below are relative to the LK payload unless explicitly marked as file offsets. Original symbols are not present in the analysis ELF: names such as `detect_key`, `boot_mode_check`, and `notify_enter_fastboot` are explanatory labels based on call behavior, strings, and the upstream analysis. Addressed helper names are retained where a complete original symbol name was not established.

## 1. Boot-chain context

The outline below follows the upstream MediaTek description. Only the supplied LK container and its mode selector were checked here; it is not a device trace of every boot stage.

```mermaid
flowchart LR
    C_ROM["BootROM"] --> C_PRE["Preloader"]
    C_PRE --> C_BL2["bl2_ext"]
    C_BL2 --> C_TEE["TEE / GZ and subsequent boot stages"]
    C_TEE --> C_LK["LK initialization and mode selection"]
    C_LK --> C_FAST["LK Fastboot path"]
    C_LK --> C_LINUX["Linux / recovery / factory path"]
```

Fenrir policy modifications and its existing hash wrapper are prerequisites for this patch. The KL7 profile does not introduce a new boot stage or a new Fastboot implementation.

## 2. Earlier mode checks, shared before and after

The Power-plus-Volume-Down test is not the first check in `boot_mode_check()`. The earlier priority sequence is unchanged:

1. Read an incoming mode byte through `0x346C`. Keep values `1`, `4`, and `7`; map `90` or `91` to `2`; otherwise keep a zero provisional mode.
2. Check key indices `9` and `10` in order. A detected test key selects mode `2` and returns.
3. If the provisional incoming mode is nonzero, store it and return.
4. Check key index `0` / Volume Up. A detected key selects recovery mode `2` and returns.
5. Read the RTC mode through `0x374C8`. Low byte `2` selects recovery mode `2` and returns.
6. Evaluate an existing vendor gate. If `helper_0x6390C() == 1` and the low byte returned by `helper_0xAB30()` is `1`, skip the next RTC-`3` test and proceed to the Volume Down branch.
7. Otherwise, read the RTC mode again. Low byte `3` reaches the existing Fastboot stub and stores mode `99`; any other value proceeds to the Volume Down branch.

The vendor gate's original diagnostic calls this a fastboot-disable condition. Its actual state was not read from the device. The observed branch suppresses the RTC-`3` route at this point; it must not be described as a new gate added by this patch, or as proof of a universal policy on every route.

```mermaid
flowchart TB
    P_START["boot_mode_check at 0xA55C"] --> P_NORMALIZE["Normalize incoming mode<br/>Keep 1, 4, 7; map 90 or 91 to 2; otherwise 0"]
    P_NORMALIZE --> P_TEST{"Key 9 or key 10 detected?"}
    P_TEST -->|Yes| P_REC["Store mode 2 / Recovery"]
    P_TEST -->|No| P_PRIOR{"Normalized incoming mode nonzero?"}
    P_PRIOR -->|Yes| P_KEEP["Store that incoming mode"]
    P_PRIOR -->|No| P_UP{"Volume Up / key 0 detected?"}
    P_UP -->|Yes| P_REC
    P_UP -->|No| P_RTC2{"RTC low byte = 2?"}
    P_RTC2 -->|Yes| P_REC
    P_RTC2 -->|No| P_GATE{"Existing vendor gate<br/>both helper predicates true?"}
    P_GATE -->|Yes, skip RTC 3 test| P_KEYS["Continue to version-specific key branch"]
    P_GATE -->|No| P_RTC3{"RTC low byte = 3?"}
    P_RTC3 -->|Yes| P_FB["Store mode 99 / Fastboot"]
    P_RTC3 -->|No| P_KEYS
    P_REC --> P_RETURN["Return selected mode to caller"]
    P_KEEP --> P_RETURN
    P_FB --> P_RETURN
```

Address anchors: key `9` at `0xA5AC`, key `10` at `0xA5D4`, incoming-mode return at `0xA624`, key `0` at `0xA634`, first RTC call at `0xA658`, vendor helpers at `0xA668` / `0xA674`, second RTC call at `0xA6A0`, and Fastboot stub at `0xA6B0`.

## 3. Original Volume Down and factory path

Before the KL7 profile is applied:

1. `detect_key(1)` reads Volume Down.
2. No Volume Down jumps to `0xA6CC`, where key `6` is read and its result is unused by the next branch.
3. Volume Down calls `0x63494`, which reads the `enable_factory` byte at `proinfo+0x332`.
4. Byte `1` makes that helper return `0`. `tbz w0, #0` takes the branch to `0xA7AC`, stores mode `4`, and returns through the common mode-reporting path.
5. Any different byte makes the helper return `1`. Execution falls through the key-`6` read and then to `0xA6D4`.

On a read/open failure, the inspected factory helper retains its initialized byte unless the read has changed it; its final comparison is still against `1`. No live `proinfo` contents were sampled.

```mermaid
flowchart TB
    B_START["Original branch at 0xA6B8"] --> B_DOWN{"detect_key(1) / Volume Down?"}
    B_DOWN -->|No| B_KEY6["0xA6CC and 0xA6D0<br/>Read key 6; result unused here"]
    B_DOWN -->|Yes| B_READ["0xA6C4 calls 0x63494<br/>Read proinfo byte at 0x332"]
    B_READ --> B_FLAG{"Byte = 1?<br/>Helper returns 0 when equal"}
    B_FLAG -->|Yes| B_FACTORY["0xA7AC: store mode 4 / Factory"]
    B_FLAG -->|No| B_KEY6
    B_KEY6 --> B_FALL["0xA6D4: original downstream selector"]
    B_FACTORY --> B_RETURN["Return selected mode"]
```

## 4. Patched Volume Down and Power path

After applying this folder's explicit KL7 profile:

1. Volume Down is still checked through `detect_key(1)`.
2. No Volume Down now jumps directly to `0xA6D4`.
3. When Volume Down is detected, `mov w0, #2; bl 0x1A4FC` samples the Power key.
4. A nonzero Power result makes `cbnz` at `0xA6CC` jump backwards to `0xA6B0`.
5. The existing stub loads `w8 = 0x63`, branches to `0xA5FC`, and stores mode `99`.
6. A zero Power result passes the `nop` and reaches `0xA6D4`.

The factory-flag call and old key-`6` read are no longer part of this key branch. Other pre-existing ways of selecting Factory mode, such as an incoming preserved mode, are not removed by this patch.

```mermaid
flowchart TB
    A_START["KL7 branch at 0xA6B8"] --> A_DOWN{"detect_key(1) / Volume Down?"}
    A_DOWN -->|No| A_FALL["0xA6D4: original downstream selector"]
    A_DOWN -->|Yes| A_POWER{"0xA6C8: detect_key(2)<br/>Power detected?"}
    A_POWER -->|No, pass nop| A_FALL
    A_POWER -->|Yes| A_STUB["0xA6CC: cbnz to 0xA6B0<br/>mov w8, #0x63"]
    A_STUB --> A_STORE["0xA5FC: store mode 99<br/>byte at LK 0xF31F0"]
    A_STORE --> A_RETURN["Return selected mode"]
```

This is a pair of sequential key-state reads. It adds neither debounce timing nor a long-press threshold. The device owner confirmed that Power + Volume Down enters Fastboot. Exact hold timing and individual key-state traces were not supplied.

## 5. Original downstream selector

When the key combination is not detected, execution continues at `0xA6D4`. That downstream selector is byte-identical before and after the patch and retains its existing mode-selection conditions. Reaching it does not guarantee a particular boot mode.

## 6. Selected-mode dispatch

`mt_boot_init()` calls the selector at `0xD054`. Other initialization calls follow. It then reads the selected mode through `0xA4C8` from the call at `0xD0B8` and compares its low byte with `99` at `0xD0C0`.

```mermaid
flowchart TB
    D_SELECT["0xD054 calls boot_mode_check"] --> D_INIT["Remaining pre-dispatch initialization"]
    D_INIT --> D_READ["0xD0B8: read selected mode"]
    D_READ --> D_COMPARE{"0xD0C0: mode = 99?"}
    D_COMPARE -->|Yes| D_FAST["0xD0C8 calls 0x572C<br/>Fastboot notification path"]
    D_COMPARE -->|No| D_LINUX["0xD0D0 through 0xD0F4<br/>Boot-Linux notification path"]
    D_FAST --> D_CONTINUE["Continue initialization after notification"]
    D_LINUX --> D_CONTINUE
```

The Fastboot comparison and notification instructions are unchanged. The device owner confirmed entry into Fastboot with Power + Volume Down and subsequently reported USB detection and the listed host commands successful. See the [verification record](VERIFICATION.md#device-test-report).

## 7. Condensed reconstruction

The pseudocode below summarizes the earlier priorities and compares the two key branches. `original_downstream_selector()` abbreviates the unchanged code at `0xA6D4`. This is an explanatory reconstruction, not recovered original C source.

```c
incoming = normalize_mode(helper_0x346C() & 0xff);
/* normalize: retain 1/4/7; map 90/91 to 2; otherwise 0 */
if (detect_key(9) || detect_key(10)) return store_mode(2);
if (incoming != 0) return store_mode(incoming);
if (detect_key(0)) return store_mode(2);
if ((rtc_mode() & 0xff) == 2) return store_mode(2);

skip_rtc3 = helper_0x6390C() == 1 && (helper_0xAB30() & 0xff) == 1;
if (!skip_rtc3 && (rtc_mode() & 0xff) == 3) return store_mode(99);

/* ORIGINAL key branch */
if (detect_key(1) && (factory_helper_0x63494() & 1) == 0)
    return store_mode(4);
detect_key(6); /* its return is unused by the selector */

/* REPLACEMENT key branch, used instead of the ORIGINAL block */
if (detect_key(1) && detect_key(2)) return store_mode(99);

/* Shared fallback after either version of the key branch */
return original_downstream_selector(); /* LK+0xA6D4 */
```

## Evidence boundaries

The supplied DTBO was checked in the preceding analysis: `/fragment@64/__overlay__` maps the first keypad entries to `115` / Volume Up and `114` / Volume Down, with recovery index `0` and factory index `1`. That file's recorded SHA-256 is listed in [Verification](VERIFICATION.md). The LK's index-`2` branch and its Power-key diagnostic corroborate the Power check independently.

The offline checks used a hash-matching reconstruction of the reference input, described in [NOTICE.md](../NOTICE.md). On December 6, 2026, the device owner confirmed successful flashing, the three documented boot paths, USB Fastboot detection, and the listed host commands. [Verification](VERIFICATION.md#device-test-report) distinguishes those reports from the recorded partition readback and offline checks. Live policy flags and key-state traces were not sampled, and raw host-side Fastboot logs were not supplied.
