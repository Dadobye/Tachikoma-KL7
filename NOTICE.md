# Attribution and provenance

Tachikoma-KL7 V1096 is a KL7 modification of the Python patcher from [RapliVx/Tachikoma](https://github.com/RapliVx/Tachikoma).

The source comparison is pinned to commit `2a5c02f409951863e6462cd8d567622e6eb65c5f`. The [source diff](docs/UPSTREAM.patch) records the differences between that upstream revision and the script already present in this folder.

Container parsing, the generic AArch64 scanner, and digest handling derive from the upstream source. The local KL7 pattern and replacement implement the Power-plus-Volume-Down check. See [Changes](docs/CHANGES.md) for the byte patterns and other source differences. No authorship of the pre-existing KL7 source changes is inferred from the folder contents.

The upstream license file identifies the GNU Affero General Public License, version 3. The accompanying `LICENSE` is an unchanged copy of that file. This statement describes the supplied license text; it does not grant rights to proprietary firmware, certificates, or other vendor data.

The binary analysis covers one reference image identified by the device owner as firmware `v1096`, whose LK contains `kl7_h8916` and MT6789 identifiers. On December 6, 2026, the device owner confirmed successful flashing, Fastboot with Power + Volume Down, recovery with Power + Volume Up, and normal boot with Power. These physical test results are recorded separately from the offline checks in the [verification record](docs/VERIFICATION.md#device-test-report). Compatibility with other firmware revisions has not been established.

The original input was no longer present at documentation time. A private verification copy was reconstructed by reversing the recorded KL7 profile and recomputing its Fenrir payload digest. Its whole-file SHA-256 matches the original input hash recorded during the preceding patch analysis. No input image was restored into this publication folder.

For KPOC (power-off charging), the owner reported the instructed charging and button checks successful as a group. The charging animation remains at a lightning logo, and the cause has not been isolated. See the [power-off charging record](docs/VERIFICATION.md#power-off-charging) for the evidence limits.
