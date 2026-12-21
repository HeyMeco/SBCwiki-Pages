---
weight: 1
title: Amlogic V938D
soc:
- V938D
tags:
- SOC-Amlogic
summary: Amlogic V938D 6 nm automotive cockpit SoC - octa-core (2× Cortex-A78 + 6× Cortex-A55), Mali-G625 GPU, 8 TOPS NPU, HiFi 5 DSP, LPDDR5X-6400, 4K@120 decode, AEC-Q100 Grade 2.
seeAlso:
- /docs/soc-manufacturers/siengine/se1000
- /docs/soc-manufacturers/arm/mali-gpu
---
# Amlogic V938D

The V938D is Amlogic's 6 nm automotive SoC for smart cockpits. It has two Cortex-A78 and six Cortex-A55 cores (about 100K DMIPS), a Mali-G625 GPU, an 8 TOPS NPU and a Cadence HiFi 5 audio DSP. It drives two displays (4K@60 + 2.5K@60) over HDMI 2.1, DP 1.4, eDP 1.4, V-by-One, MIPI DSI-2 and LVDS, and takes an HDMI 2.1 input. It is qualified to AEC-Q100 Grade 2.

In December 2026 Amlogic and ThunderSoft announced a cockpit controller built on the V938D that covers infotainment and the instrument cluster, with driver and occupant monitoring (DMS/OMS), surround view, HUD and AI voice. ThunderSoft supplies the cockpit OS and software.

## General Specifications
{{% details title="Specs" open=true %}}

{{< soc-specs >}}

{{% /details %}}

---

## Linux Support

### Vendor BSP
- Amlogic automotive SDK through ThunderSoft (cockpit OS); no public BSP

### Mainline kernel
- [ ] Fully supported
- [ ] Works but not all features are implemented
- No mainline support documented

---

## Documentation

- [Amlogic product list (V938D)](https://www.amlogic.com/Product/Stencil.html)
- [ThunderSoft & Amlogic smart cockpit controller on the V938D (press release, 2026-12-01)](https://menafn.com/1112046151/Thundersoft-Amlogic-Collaborate-On-Cost-Effective-Automotive-Grade-Smart-Cockpit-Controller-Built-On-Amlogic-V938D-Soc)

---

## Boards with Amlogic V938D

No development boards announced yet.

{{< taglist tag="V938D" style="cards" >}}
