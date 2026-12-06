# Diagram sources

Each `.mmd` source below is identical to its corresponding fenced Mermaid block in Markdown. GitHub renders the Markdown blocks; the standalone sources are provided for editing and export.

| Source | Embedded document |
| --- | --- |
| [before-overview.mmd](before-overview.mmd) | [README: Before patching](../../README.md#before-patching) |
| [after-overview.mmd](after-overview.mmd) | [README: After patching](../../README.md#after-patching) |
| [boot-chain.mmd](boot-chain.mmd) | [Boot flow: Boot-chain context](../BOOT_FLOW.md#1-boot-chain-context) |
| [priority.mmd](priority.mmd) | [Boot flow: Earlier checks](../BOOT_FLOW.md#2-earlier-mode-checks-shared-before-and-after) |
| [key-before.mmd](key-before.mmd) | [Boot flow: Original key path](../BOOT_FLOW.md#3-original-volume-down-and-factory-path) |
| [key-after.mmd](key-after.mmd) | [Boot flow: Patched key path](../BOOT_FLOW.md#4-patched-volume-down-and-power-path) |
| [dispatch.mmd](dispatch.mmd) | [Boot flow: Mode dispatch](../BOOT_FLOW.md#6-selected-mode-dispatch) |
| [patcher.mmd](patcher.mmd) | [Changes: Patcher workflow](../CHANGES.md#explicit-kl7-patcher-workflow) |

Diagrams were checked statically with Node.js `24.22.3`. A Mermaid/browser renderer was unavailable. Static checks do not establish visual rendering quality on GitHub.
