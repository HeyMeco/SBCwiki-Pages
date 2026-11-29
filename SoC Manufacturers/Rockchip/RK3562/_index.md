---
weight: 40
title: Rockchip RK3562
#bookCollapseSection: true
soc-series:
- RK35XX
soc:
- RK3562
tags:
- SOC-RK
summary: Rockchip RK3562 mainstream AIoT processor — quad-core Cortex-A53 up to 2.0 GHz, Mali-G52 2EE GPU, 1 TOPS NPU, 13 MP ISP, 4K30 H.265/VP9 decode, PCIe 2.1, USB 3.0, GbE.
---
# Rockchip RK3562

The **RK3562** is Rockchip's mainstream quad-core Cortex-A53 AIoT and smart-device processor, positioned below the [RK3566](/docs/soc-manufacturers/rockchip/rk3566/) and [RK3568](/docs/soc-manufacturers/rockchip/rk3568/) in Rockchip's HMI and embedded roadmap. It combines four Cortex-A53 cores (up to 2.0 GHz) with two Cortex-M0 MCUs, a Mali-G52 2EE GPU, a 1 TOPS NPU, a 13 MP ISP, and a multi-PHY supporting PCIe 2.1 or USB 3.0 alongside Gigabit + 100 Mbit Ethernet.

## General Specifications
{{% details title="Specs" open=true %}}

{{< soc-specs >}}

{{% /details %}}

---

## Linux Support
{{% columns %}}
- ### Vendor BSP
  - Supported in `rockchip-linux/kernel` (`5.10`, `6.1`, `6.6`, `6.12`) and `rkbin` (`RK3562MINIALL.ini`)

- ### Mainline kernel
  - [ ] Fully supported
  - [x] Works (`rockchip,rk3562` is in mainline Linux devicetrees; some peripherals still WIP)

{{% /columns %}}

---

## Variants

- [RK3562J](variants/rk3562j/) — industrial temperature (-40 °C to 85 °C) variant

---

## Documentation
- [RK3562 Datasheet V2.1](assets/RK3562-Datasheet-V2.1.pdf)
- [RK3562 TRM V1.0 Part 1](https://rockchip.fr/Rockchip%20RK3562%20TRM%20V1.0%20Part1.pdf)
- [RK3562 TRM V1.0 Part 2](https://rockchip.fr/Rockchip%20RK3562%20TRM%20V1.0%20Part2.pdf)

---

## Boards with RK3562

{{< taglist tag="RK3562" style="cards" >}}
