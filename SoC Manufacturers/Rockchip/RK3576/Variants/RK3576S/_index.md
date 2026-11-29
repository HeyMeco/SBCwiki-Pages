---
weight: 21
title: Rockchip RK3576S
bookHidden: true
soc-series:
- RK35XX
soc:
- RK3576S
summary: Rockchip RK3576S cost-optimized variant — same 4× A72 + 4× A53 CPU and Mali-G52 MC3 GPU, but 3 TOPS NPU, 4K60 decode / 4K30 encode, and reduced I/O (no GMAC, SATA, or CAN).
---
# Rockchip RK3576S

## Description

Cost-optimized variant of the [Rockchip RK3576](/docs/soc-manufacturers/rockchip/rk3576/) in the same `FCCSP698L` package. It keeps the octa-core CPU (4× Cortex-A72 + 4× Cortex-A53), Mali-G52 MC3 GPU, 16 MP ISP, and UFS 2.0/eMMC 5.1 storage, but scales down the **NPU to 3 TOPS** (from 6 TOPS), video decode to **4K@60fps** (from 8K@30 / 4K@120), and video encode to **4K@30fps** (from 4K@60). High-speed I/O is streamlined to **1× PCIe 2.1 x1** and **1× USB 3.0 DRD** (removing GMAC Ethernet, SATA, and CAN).

## General Specifications
{{% details title="Specs" open=true %}}

{{< soc-specs >}}

{{% /details %}}

---

## Documentation
- [RK3576S Datasheet V1.2](assets/RK3576S-Datasheet-V1.2.pdf)

---

## Boards with RK3576S

{{< taglist tag="RK3576S" style="cards" >}}
