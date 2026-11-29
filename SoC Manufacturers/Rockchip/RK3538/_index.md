---
weight: 46
title: Rockchip RK3538
#bookCollapseSection: true
soc-series:
- RK35XX
soc:
- RK3538
tags:
- SOC-RK
summary: Rockchip RK3538 1080p multimedia and OTT SoC — quad-core Cortex-A55, Mali-G310 GPU, dual-channel 1080p60 AV1/H.265/VP9/H.264 decode, HDMI 2.1, 100 Mbit Ethernet, up to 2 GB RAM.
---
# Rockchip RK3538

The **RK3538** is Rockchip's cost-optimized 1080p multimedia and OTT/IPTV processor, pairing a quad-core **Cortex-A55** CPU with a **Mali-G310** (Valhall/CSF) GPU and a **RISC-V** PMU MCU. It supports simultaneous dual-channel **1080p@60fps** hardware video decoding across **AV1**, **H.265**, **VP9**, and **H.264**.

Compared to its 4K sibling, the [RK3539](/docs/soc-manufacturers/rockchip/rk3539/), the RK3538 is capped at 1080p60 video decode and HDMI 2.1 output, addresses up to 2 GB of RAM, and omits the Gigabit Ethernet MAC (retaining the integrated 100 Mbit Ethernet MAC/PHY).

## General Specifications
{{% details title="Specs" open=true %}}

{{< soc-specs >}}

{{% /details %}}

---

## Linux Support
{{% columns %}}
- ### Vendor BSP
  - Supported in `rockchip-linux/kernel` (`develop-6.1`, `develop-6.12`) and `rkbin` (`RK3538MINIALL.ini`, internal chip ID `RK351B`)

- ### Mainline kernel
  - [ ] Fully supported
  - [ ] Not upstreamed yet (Mali-G310 is a Valhall/CSF GPU compatible with upstream Panthor work)

{{% /columns %}}

---

## Documentation
- [RK3538 Datasheet V1.0](assets/RK3538-Datasheet-V1.0.pdf)
- [Rockchip kernel `rk3538.dtsi` (`develop-6.12`)](https://github.com/rockchip-linux/kernel/blob/develop-6.12/arch/arm64/boot/dts/rockchip/rk3538.dtsi)
- [Rockchip rkbin `RK3538MINIALL.ini`](https://github.com/rockchip-linux/rkbin/blob/master/RKBOOT/RK3538MINIALL.ini)

---

## Boards with RK3538

{{< taglist tag="RK3538" style="cards" >}}
