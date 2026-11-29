---
weight: 18
title: Rockchip RK3583
#bookCollapseSection: true
soc-series:
- RK35XX
soc:
- RK3583
tags:
- SOC-RK
summary: Rockchip RK3583 harvested/binned RK3588-family SoC — cost-reduced headless derivative alongside RK3582 in Rockchip rkbin and U-Boot.
---
# Rockchip RK3583

The **RK3583** is a harvested/binned, cost-reduced derivative of the [Rockchip RK3588](/docs/soc-manufacturers/rockchip/rk3588/) / [RK3588S](/docs/soc-manufacturers/rockchip/rk3588/variants/rk3588s/) silicon, sitting alongside the [RK3582](/docs/soc-manufacturers/rockchip/rk3582/). Like the RK3582, it uses OTP-fused silicon binning on the RK3588 die where specific IP blocks (such as CPU cores or the 3D GPU) are disabled and handled dynamically at boot via U-Boot device-tree fixups.

Rockchip has not published a standalone public datasheet for the RK3583, though it ships official boot loader definitions (`RK3583MINIALL.ini`) in `rkbin` using the RK3588 DDR/SPL binaries.

## General Specifications
{{% details title="Specs" open=true %}}

{{< soc-specs >}}

{{% /details %}}

---

## Linux Support
{{% columns %}}
- ### Vendor BSP
  - Supported via RK3588 BSP / `rkbin` (`RK3583MINIALL.ini`)

- ### Mainline kernel
  - [ ] Fully supported
  - [x] Works via RK3588/RK3582 OTP fixup flow in U-Boot & mainline Linux (disabled IP blocks marked `status = "fail"`)

{{% /columns %}}

---

## Documentation
- [Rockchip rkbin `RK3583MINIALL.ini`](https://github.com/rockchip-linux/rkbin/blob/master/RKBOOT/RK3583MINIALL.ini)

---

## Boards with RK3583

{{< taglist tag="RK3583" style="cards" >}}
