---
weight: 2
title: Amlogic V901D
soc:
- V901D
tags:
- SOC-Amlogic
summary: Amlogic V901D 12 nm in-vehicle infotainment SoC - quad-core Cortex-A55, Mali-G31 MP2 GPU, 1 TOPS NPU, HiFi 4 DSP, 4K@60 10-bit AV1/H.265 decode, 3× HDMI 2.1 input.
seeAlso:
- /docs/soc-manufacturers/amlogic/v938d
- /docs/soc-manufacturers/amlogic/s905d3
---
# Amlogic V901D

The V901D is Amlogic's 12 nm in-vehicle infotainment (IVI) processor. It has four Cortex-A55 cores, a Mali-G31 MP2 GPU, a 1 TOPS NPU and a Cadence HiFi 4 audio DSP. It decodes 10-bit AV1, H.265 and VP9 at 4K@60 with Dolby Vision and HDR10+. It drives V-by-One, LVDS and 4K TCON panels and has three HDMI 2.1 inputs. The larger [V938D](/docs/soc-manufacturers/amlogic/v938d/) sits above it for full smart-cockpit designs.

## General Specifications
{{% details title="Specs" open=true %}}

{{< soc-specs >}}

{{% /details %}}

---

## Linux Support

### Vendor BSP
- No public BSP

### Mainline kernel
- [ ] Fully supported
- [ ] Works but not all features are implemented
- No mainline support documented

---

## Documentation

- [Amlogic product list (V901D)](https://www.amlogic.com/Product/Stencil.html)

---

## Boards with Amlogic V901D

No development boards announced yet.

{{< taglist tag="V901D" style="cards" >}}
