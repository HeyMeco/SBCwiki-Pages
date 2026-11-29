---
weight: 35
title: Rockchip RK3566
#bookCollapseSection: true
soc-series:
- RK35XX
soc:
- RK3566
tags: 
- SOC-RK
summary: Rockchip RK3566 mid-range ARM processor - Quad-core Cortex-A55 up to 1.8GHz, Mali-G52 GPU, 4K video decode.
---
# Rockchip RK3566

## General Specifications
{{% details title="Specs" open=true %}}

{{< soc-specs >}}

{{% /details %}}

---

## Linux Support
{{% columns %}}
- ### Vendor BSP
  - Current Version (rkr5) based on: 6.1
  - Legacy: 5.10 <br>(versions do not compare to mainline)

- ### Mainline kernel
  - [ ] Fully supported
  - [x] Works but not all features are implemented.

{{% /columns %}}

---

## Variants

- [RK3566Pro](variants/rk3566pro/) — Rockchip BSP derivative (removes eDP, updates RKISP/USB PIPE)
- [RK3566T](variants/rk3566t/) — lower-clocked bin (~1.4 GHz, mainline Linux supported)

## Documentation
- [RK3566 Datasheet V1.5](assets/RK3566-Datasheet-V1.5.pdf)
- Technical Reference Manual

---

## Boards with RK3566

List of boards:

{{< taglist tag="RK3566" style="cards" >}}
