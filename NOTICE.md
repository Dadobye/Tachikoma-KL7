# Attribution and provenance

Tachikoma-KL7 V1077 adapts [RapliVx/Tachikoma](https://github.com/RapliVx/Tachikoma) for the TECNO Spark 30 Pro (KL7).

The base revision is `2a5c02f409951863e6462cd8d567622e6eb65c5f`. [UPSTREAM.patch](docs/UPSTREAM.patch) shows the source changes from that revision.

Container parsing, the generic AArch64 scanner, and digest handling come from RapliVx's source. The KL7 profile checks Power and Volume Down. [Changes](docs/CHANGES.md) lists the byte patterns and other source differences.

The upstream license file identifies the GNU Affero General Public License, version 3. The accompanying `LICENSE` is an unchanged copy of that file. This statement describes the supplied license text; it does not grant rights to proprietary firmware, certificates, or other vendor data.

The reference image contains `kl7_h8916` and MT6789 identifiers. `v1077` comes from the supplied filename; its firmware build version has not been independently verified. The owner reported successful flashing, all three boot paths, USB detection, and the listed Fastboot commands. See the [test record](docs/VERIFICATION.md#device-test-report).

CLI reproduction used a private reconstruction whose whole-file SHA-256 matches the recorded input hash `eda699e2d4b90a6120978951448790f71d40ebe01c4d1165950d5b18b40e725b`. That input has a mismatched LK digest. Only a separate staging copy received a digest refresh before the patcher ran. The script does not repair input digests.

The [verification record](docs/verification.json) covers the v1077 script, reference binary, and owner's test results.

Offline charging remains unconfirmed. See the [charging notes](docs/VERIFICATION.md#power-off-charging).
