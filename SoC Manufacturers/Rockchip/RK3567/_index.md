---
weight: 34
title: Rockchip RK3567
#bookCollapseSection: true
soc-series:
- RK35XX
soc:
- RK3567
tags:
- SOC-RK
summary: Rockchip RK3567 RK3568-derivative SoC in Rockchip BSP kernels (6.1–6.12) — removes CAN, PCIe 3.0, and SATA from RK3568 while retaining PCIe 2.1, USB 3.0, and dual-LVDS display support.
---
# Rockchip RK3567

The **RK3567** is a niche derivative of the [Rockchip RK3568](/docs/soc-manufacturers/rockchip/rk3568/) that appears in Rockchip's official Linux BSP trees (`develop-6.1`, `develop-6.6`, and `develop-6.12`). In `rk3567.dtsi`, it inherits the RK3568 device tree directly and removes **CAN** (`can0`–`can2`), **PCIe 3.0** (`pcie3x1`, `pcie3x2`), and **SATA** (`sata0`–`sata2`), while retaining the PIPE domain (`pcie2x1`, `usb3_0`, `usb3_1`) and dual-channel LVDS display configurations.

Rockchip has not published a public datasheet for the RK3567; its presence is primarily documented through Rockchip's vendor kernel trees (`rk3567-evb2-lp4x-v10-*.dts`).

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
  - [ ] Not upstreamed (no dedicated mainline DT; shares RK3568 silicon base)

{{% /columns %}}

---

## Documentation
- [Rockchip kernel `rk3567.dtsi` (`develop-6.12`)](https://github.com/rockchip-linux/kernel/blob/develop-6.12/arch/arm64/boot/dts/rockchip/rk3567.dtsi)

---

## Boards with RK3567

{{< taglist tag="RK3567" style="cards" >}}
