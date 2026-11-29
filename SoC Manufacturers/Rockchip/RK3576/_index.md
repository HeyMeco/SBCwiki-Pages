---
weight: 20
title: Rockchip RK3576
#bookCollapseSection: true
soc-series:
- RK35XX
soc:
- RK3576
tags: 
- SOC-RK
summary: Rockchip RK3576 AIoT ARM processor - Octa-core hybrid (4x Cortex-A72 + 4x A53), Mali-G52 GPU, 6 TOPS NPU, 4K video decode.
---
# Rockchip RK3576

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

- [RK3576S](variants/rk3576s/) — cost-optimized variant (3 TOPS NPU, 4K60 decode / 4K30 encode, no GMAC/SATA/CAN)
- [RK3576J](variants/rk3576j/) — industrial grade (-40 °C to 85 °C)
- [RK3576M](variants/rk3576m/) — automotive grade (-40 °C to 85 °C)

## Documentation
- [RK3576 Datasheet V1.6](assets/RK3576-Datasheet-V1.6.pdf)
- Technical Reference Manual

---

## Boards with RK3576

List of boards:

{{< taglist tag="RK3576" style="cards" >}}
