# Attribution and provenance

Tachikoma-KL7 V1096 is a fork of [RapliVx/Tachikoma](https://github.com/RapliVx/Tachikoma) with a profile for the TECNO Spark 30 Pro (KL7).

The base revision is `2a5c02f409951863e6462cd8d567622e6eb65c5f`. [UPSTREAM.patch](docs/UPSTREAM.patch) shows the source changes from that revision.

Container parsing, the generic AArch64 scanner, and digest handling come from RapliVx's source. The KL7 profile checks Power and Volume Down. [Changes](docs/CHANGES.md) lists the byte patterns and other source differences.

The upstream license file identifies the GNU Affero General Public License, version 3. The accompanying `LICENSE` is an unchanged copy of that file. This statement describes the supplied license text; it does not grant rights to proprietary firmware, certificates, or other vendor data.

The reference image contains `kl7_h8916` and MT6789 identifiers. The owner identified it as firmware `v1096` and reported successful flashing, Fastboot, recovery, and normal boot on December 6, 2026. The [test record](docs/VERIFICATION.md#device-test-report) lists those reports and the offline checks. Other firmware revisions are untested.

When the documentation was first written, the original input was unavailable. The CLI checks used a private copy reconstructed by reversing the KL7 replacement and recomputing the Fenrir payload digest. Its whole-file SHA-256 matches the recorded original input hash. That copy is outside this repository.

For power-off charging, the owner reported the charging and button checks working as a group, except for the animation, which stays at a lightning logo. The cause remains unknown. See the [charging notes](docs/VERIFICATION.md#power-off-charging).
