---
weight: 50
title: Rockchip RK3528
#bookCollapseSection: true
soc-series:
- RK35XX
soc:
- RK3528
tags: 
- SOC-RK
summary: "Rockchip RK3528 specs: quad-core Cortex-A53 SoC for TV boxes and set-top boxes, with Mali-450 GPU, 4K60 H.265/H.264 decode, HDMI 2.0b, PCIe 2.1 and up to 4 GB RAM. Boards (Radxa ROCK 2A / 2F) and Linux support."
seeAlso:
- /docs/soc-manufacturers/rockchip/rk3566
- /docs/soc-manufacturers/allwinner/h3-h5
- /docs/soc-manufacturers/amlogic/s905x
---
# Rockchip RK3528

## General Specifications
{{% details title="Specs" open=true %}}

{{< soc-specs >}}

{{% /details %}}

---

## Linux Support
{{% columns %}}
- ### Vendor BSP
  - BSP kernel versions

- ### Mainline kernel
  - [ ] Fully supported
  - [x] Works but not all features are implemented.

{{% /columns %}}

---

## Variants

- [RK3528A](variants/rk3528a/) — higher-binned revision (up to 2.0 GHz)

## Documentation
- [RK3528 Datasheet V1.4](assets/RK3528-Datasheet-V1.4.pdf)
- Technical Reference Manual

---

## Boards with RK3528

List of boards:

{{< taglist tag="RK3528" style="cards" >}}
