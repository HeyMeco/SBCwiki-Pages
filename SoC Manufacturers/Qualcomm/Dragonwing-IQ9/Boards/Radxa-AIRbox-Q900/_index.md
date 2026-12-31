---
weight: 1
title: Radxa Fogwise AIRbox Q900
categories:
- board
tags:
- QCS9075
boards:
- Radxa-AIRbox-Q900
board-vendor:
- Radxa
release: "2025-09"
summary: "Radxa Fogwise AIRbox Q900 edge AI box - Qualcomm QCS9075 (IQ-9075) with 100 dense TOPS NPU, 36 GB LPDDR5, 128 GB UFS 3.1, dual 2.5GbE, M.2 NVMe."
images:
- images/radxa-airbox-q900-01.webp
- images/radxa-airbox-q900-02.webp
---
# Radxa Fogwise AIRbox Q900

The Radxa Fogwise AIRbox Q900 is a compact edge AI computer in an actively cooled aluminum case, built around the Qualcomm Dragonwing IQ-9075 (QCS9075). It comes in one configuration with 36 GB LPDDR5 and 128 GB onboard UFS 3.1. The case exposes no GPIO header or MIPI CSI camera connector.

Radxa advertises 200 TOPS, which is the INT8 figure with sparsity. The dense figure is 100 TOPS.

## Board Pictures
{{< gallery match="images/*" sortOrder="asc" rowHeight="150" margins="5" thumbnailResizeOptions="600x600 q90 Lanczos" showExif=true previewType="blur" embedPreview=true loadJQuery=true >}}

## Hardware
{{% details title="Specs" open=true %}}
{{< board-specs show="soc" >}}

### Interfaces

{{< board-specs show="board" >}}
{{% /details %}}

## Available OS images

- [Radxa OS](https://docs.radxa.com/en/fogwise/airbox-q900/download) (Ubuntu 24.04 with GNOME)
- [Armbian](https://github.com/armbian/build/pull/12219)

### Mainline Linux

- [ ] The board device tree is not in mainline yet. A [first version](https://ratatoskr.run/linux-arm-msm/2026/03/3465730/t) was posted for review in March 2026.

## Documentation / Links

- [Radxa AIRbox Q900 product page](https://radxa.com/products/fogwise/airbox-q900/)
- [Vendor Docs](https://docs.radxa.com/en/fogwise/airbox-q900)
- [Hardware Design](https://docs.radxa.com/en/fogwise/airbox-q900/hardware-design)
- [Product Brief v1.3 (PDF)](https://dl.radxa.com/fogwise/airbox-q900/docs/radxa_fogwise_airbox_q900_product_brief_v1.3_20251010.pdf)

## Benchmarks

{{< all-benchmarks >}}

- [sbc.compare results](https://sbc.compare/radxa-fogwise-airbox-q900)

## Guides

- [Getting Started with AIRbox Q900](https://docs.radxa.com/en/fogwise/airbox-q900/getting-started)
- [Install the system to the onboard UFS](https://docs.radxa.com/en/fogwise/airbox-q900/getting-started/install-system/onboard-ufs)
- [AI development](https://docs.radxa.com/en/fogwise/airbox-q900/ai-dev)

## Articles

- [Radxa - AIRbox Q900 release announcement](https://radxa.com/blog/fogwise-airbox-q900-official-release/)
- [CNX Software - Fogwise AIRbox Q900](https://www.cnx-software.com/2025/09/30/fogwise-airbox-q900-599-qualcomm-iq-9075-ai-box-delivers-up-to-200-tops-of-ai-performance/)
