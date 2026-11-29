---
weight: 60
title: Rockchip RK3506
#bookCollapseSection: true
soc-series:
- RK35XX
soc:
- RK3506
tags:
- SOC-RK
summary: Rockchip RK3506 entry-level 22nm industrial and HMI processor — triple-core Cortex-A7 + Cortex-M0, 2D graphics engine, Matrix IO, dual 100M RMII, CAN-FD; SKUs RK3506B, RK3506G1, RK3506G2, RK3506J.
---
# Rockchip RK3506

The **RK3506** is Rockchip's entry-level **22 nm** industrial control, HMI, and smart-audio Linux processor. It combines a heterogeneous **3× Cortex-A7** (32-bit Armv7-A) application cluster with a **Cortex-M0** real-time core, a 2D hardware graphics engine (no 3D GPU), Rockchip Matrix IO (`RM_IO`), dual 100 Mbit RMII Ethernet with IEEE 1588 PTP, CAN-FD, DSMC, FLEXBUS, and comprehensive audio interfaces.

Rockchip ships four main SKUs differing by package, integrated vs. external DRAM, and temperature grade:
- **RK3506G1** — `QFN128L` with **64 MB SiP DDR2**
- **RK3506G2** — `QFN128L` with **128 MB SiP DDR3L** (used on boards like the Luckfox Lyra)
- **RK3506B** — `WBBGA333L` with **external 16-bit DDR2/DDR3/DDR3L** (up to 1 GB)
- **RK3506J** — `WBBGA333L` industrial grade (**-40 °C to 85 °C**) with external 16-bit DDR2/DDR3/DDR3L

## General Specifications
{{% details title="Specs" open=true %}}

{{< soc-specs >}}

{{% /details %}}

---

## Linux Support
{{% columns %}}
- ### Vendor BSP
  - Supported in `rockchip-linux/kernel` (`develop-6.1`, `develop-6.6`, `develop-6.12`), `rockchip-linux/u-boot`, and `rkbin` (`RK3506MINIALL.ini`, including RT-Linux / AMP profiles)

- ### Mainline kernel
  - [ ] Fully supported
  - [x] Mainline U-Boot support (`arch/arm/mach-rockchip/rk3506`); Linux upstream enablement in progress

{{% /columns %}}

---

## Documentation
- [RK3506B Datasheet V1.4](assets/RK3506B-Datasheet-V1.4.pdf)
- [RK3506G1 Datasheet V1.5](assets/RK3506G1-Datasheet-V1.5.pdf)
- [RK3506G2 Datasheet V1.5](assets/RK3506G2-Datasheet-V1.5.pdf)
- [RK3506J Datasheet V1.3](assets/RK3506J-Datasheet-V1.3.pdf)
- [RK3506 TRM V1.2 Part 1](https://rockchip.fr/Rockchip%20RK3506%20TRM%20V1.2%20Part1.pdf)

---

## Boards with RK3506

{{< taglist tag="RK3506" style="cards" >}}
