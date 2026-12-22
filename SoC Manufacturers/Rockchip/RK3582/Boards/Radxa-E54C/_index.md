---
weight: 1
title: Radxa E54C
categories:
- board
tags:
- RK3582
boards:
- Radxa-E54C
board-vendor:
- Radxa
release: "2025-07"
summary: "Radxa E54C network computer - Rockchip RK3582 6-core SoC (5 TOPS NPU, no 3D GPU), up to 32 GB LPDDR4, 4× GbE via RTL8367RB switch, M.2 NVMe."
images:
- images/radxa-e54c-01.webp
- images/radxa-e54c-02.webp
---
# Radxa E54C

The Radxa E54C is a compact edge AI and network computing board powered by the Rockchip RK3582 (2× Cortex-A76, 4× Cortex-A55, 5 TOPS NPU, no 3D GPU). Available either as a bare board or inside a passive-cooling aluminum alloy enclosure, it targets smart routers, firewalls, and compact NAS/edge deployments with four RJ45 Gigabit Ethernet ports and an M.2 2280 NVMe slot.

Per Radxa's hardware documentation, the four Gigabit Ethernet ports are fanned out by an onboard Realtek `RTL8367RB` switch chip connected to the SoC's single `GMAC1` RGMII interface (1 Gbps). Layer-2 switching between ports runs at line rate in hardware, while routed traffic passing through the CPU shares that 1 Gbps uplink.

## Board Pictures
{{< gallery match="images/*" sortOrder="asc" rowHeight="150" margins="5" thumbnailResizeOptions="600x600 q90 Lanczos" showExif=true previewType="blur" embedPreview=true loadJQuery=true >}}

## Hardware
{{% details title="Specs" open=true %}}
{{< board-specs show="soc" >}}

### Interfaces

{{< board-specs show="board" >}}
{{% /details %}}

## Available OS images

{{< list-board-available-os >}}

## Documentation / Links

- [Radxa E54C product page](https://radxa.com/products/network-computer/e54c/)
- [Vendor Docs](https://docs.radxa.com/en/e/e54c)
- [Hardware Interfaces and Design](https://docs.radxa.com/en/e/e54c/hardware-design/hardware-interface)
- [Radxa E54C Product Brief (PDF)](https://dl.radxa.com/e/e54c/docs/radxa_e54c_product_brief_Revision_1.0_g37b8f72.pdf)

## Benchmarks

{{< all-benchmarks >}}

## Guides

- [Getting Started with Radxa E54C](https://docs.radxa.com/en/e/e54c/getting-started)

## Articles
