---
weight: 45
title: Rockchip RK3539
#bookCollapseSection: true
soc-series:
- RK35XX
soc:
- RK3539
tags:
- SOC-RK
summary: Rockchip RK3539 4K multimedia and OTT SoC — quad-core Cortex-A55, Mali-G310 GPU, 4K60 AV1/H.265/VP9/H.264 decode, HDMI 2.1 with HDCP 2.3, Gigabit + 100 Mbit Ethernet, up to 4 GB RAM.
---
# Rockchip RK3539

The **RK3539** is Rockchip's 4K multimedia and OTT/IPTV set-top-box processor, pairing a quad-core **Cortex-A55** CPU with a **Mali-G310** (Valhall/CSF) GPU and full **4K@60fps** hardware video decoding including **AV1**, **H.265**, **VP9**, and **H.264**. It also integrates a **RISC-V MCU** in the PMU domain.

It is the higher-tier sibling to the [RK3538](/docs/soc-manufacturers/rockchip/rk3538/) (`rk3539.dtsi` includes `rk3538.dtsi`), stepping up from 1080p60 to 4K60 decode/HDMI 2.1 output, doubling memory addressing from 2 GB to 4 GB, and adding a **Gigabit Ethernet MAC** alongside the 100 Mbit MAC/PHY.

## General Specifications
{{% details title="Specs" open=true %}}

{{< soc-specs >}}

{{% /details %}}

---

## Linux Support
{{% columns %}}
- ### Vendor BSP
  - Supported in `rockchip-linux/kernel` (`develop-6.1`, `develop-6.12`)

- ### Mainline kernel
  - [ ] Fully supported
  - [ ] Not upstreamed yet (Mali-G310 is a Valhall/CSF GPU compatible with upstream Panthor work)

{{% /columns %}}

---

## Documentation
- [RK3539 Datasheet V1.0](assets/RK3539-Datasheet-V1.0.pdf)
- [Rockchip kernel `rk3539.dtsi` (`develop-6.12`)](https://github.com/rockchip-linux/kernel/blob/develop-6.12/arch/arm64/boot/dts/rockchip/rk3539.dtsi)

---

## Boards with RK3539

{{< taglist tag="RK3539" style="cards" >}}
