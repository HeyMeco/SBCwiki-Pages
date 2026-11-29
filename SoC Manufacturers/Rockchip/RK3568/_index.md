---
weight: 30
title: Rockchip RK3568
#bookCollapseSection: true
soc-series:
- RK35XX
soc:
- RK3568
tags: 
- SOC-RK
summary: Rockchip RK3568 mid-range ARM processor - Quad-core Cortex-A55 up to 2GHz, Mali-G52 GPU, 4K video decode.
---
# Rockchip RK3568

## General Specifications
{{% details title="Specs" open=true %}}

{{< soc-specs >}}

{{% /details %}}
<br>
{{% details title="Block Diagram" open=false %}}

![RK3568 Block Diagram](images/RK3568-Block-Diagram.jpeg?f=webp)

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

- [RK3568B2](variants/rk3568b2/) — revised silicon stepping
- [RK3568J](variants/rk3568j/) — industrial grade (-40 °C to 85 °C)
- [RK3568M](variants/rk3568m/) — automotive grade (-40 °C to 85 °C)

## Documentation
- [RK3568 Datasheet V2.4](assets/RK3568-Datasheet-V2.4.pdf)
- Technical Reference Manual

---

## Boards with RK3568

List of boards:

{{< taglist tag="RK3568" style="cards" >}}