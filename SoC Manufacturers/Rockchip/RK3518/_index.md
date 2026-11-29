---
weight: 55
title: Rockchip RK3518
#bookCollapseSection: true
soc-series:
- RK35XX
soc:
- RK3518
tags:
- SOC-RK
summary: Rockchip RK3518 cost-reduced 4K OTT/IPTV SoC — quad-core Cortex-A53, Mali-450 GPU, 4K60 H.265/H.264/AVS2 decode, HDMI 2.0b, 100 Mbit Ethernet, no PCIe.
---
# Rockchip RK3518

The **RK3518** is a cost-reduced sibling to the [Rockchip RK3528](/docs/soc-manufacturers/rockchip/rk3528/) targeted at entry-level 4K IPTV, OTT, and DBS set-top boxes. In Rockchip's vendor kernel (`rk3518.dtsi`), it derives directly from `rk3528.dtsi` and uses the same `WBBGA401L` package, quad-core **Cortex-A53** CPU, **Mali-450** GPU, 4K60 H.265/H.264/AVS2 video decoder, and HDMI 2.0b output.

Compared to the RK3528/RK3528A, the RK3518 drops the **PCIe 2.1** multi-PHY interface and steps Ethernet down from Gigabit RGMII to a **10/100 Mbit** MAC, while keeping USB 3.0 and USB 2.0 connectivity.

## General Specifications
{{% details title="Specs" open=true %}}

{{< soc-specs >}}

{{% /details %}}

---

## Linux Support
{{% columns %}}
- ### Vendor BSP
  - Supported in `rockchip-linux/kernel` (`develop-6.1`, `develop-6.6`, `develop-6.12`)

- ### Mainline kernel
  - [ ] Fully supported
  - [ ] Not upstreamed yet (shares RK3528 base silicon)

{{% /columns %}}

---

## Documentation
- [RK3518 Datasheet V1.0](assets/RK3518-Datasheet-V1.0.pdf)
- [Rockchip kernel `rk3518.dtsi` (`develop-6.12`)](https://github.com/rockchip-linux/kernel/blob/develop-6.12/arch/arm64/boot/dts/rockchip/rk3518.dtsi)

---

## Boards with RK3518

{{< taglist tag="RK3518" style="cards" >}}
