---
weight: 1
title: Samsung Exynos 2700
soc:
- Exynos 2700
tags:
- SOC-Samsung
summary: Samsung Exynos 2700 2 nm flagship mobile SoC - deca-core (2× Arm C2-Ultra + 8× C2-Pro, up to 4.24 GHz), Xclipse 970 GPU, 40K MAC NPU, LPDDR5X, UFS 5.0, 8K60 decode / 8K30 encode.
seeAlso:
- /docs/soc-manufacturers/arm
---
# Samsung Exynos 2700

The Exynos 2700 is Samsung's flagship smartphone SoC. Samsung announced it in December 2026, and it is built on Samsung Foundry's second-generation 2 nm GAA process (SF2P). Its 10-core CPU uses Arm's 2026 C2 cluster: two C2-Ultra cores (one at 4.24 GHz, one at 3.36 GHz) and eight C2-Pro cores in two groups of four (3.74 GHz and 2.88 GHz). It has two SME2 matrix units, up from one in the Exynos 2600. The GPU is the Xclipse 970, which adds a WMMA matrix accelerator and supports ENSS 2.0, Samsung's AI upscaling for games. The NPU grows to 40K MACs.

Samsung puts the DRAM next to the SoC (Side-by-Side packaging) instead of stacking it on top, which it says cuts thermal resistance by up to 20%. Against the Exynos 2600, Samsung claims up to 19% more CPU performance and 38% better CPU power efficiency, a GPU up to 33% faster and 40% more efficient, and an NPU up to 33% faster and 50% more efficient. Hardware APV encoding goes from 4K@60 to 8K@30.

Samsung has not named any devices yet. Reports expect the chip in some Galaxy S27 models in 2027.

## General Specifications
{{% details title="Specs" open=true %}}

{{< soc-specs >}}

{{% /details %}}

---

## Linux Support

### Vendor BSP
- Android BSP for phone makers only; no public BSP

### Mainline kernel
- [ ] Fully supported
- [ ] Works but not all features are implemented
- No mainline support documented

---

## Documentation

- [Samsung Exynos 2700 product page](https://semiconductor.samsung.com/processor/mobile-processor/exynos-2700/)
- [Arm C2 CPU cluster](https://www.arm.com/products/silicon-ip-cpu/c2-cpu-cluster)

---

## Boards with Samsung Exynos 2700

No development boards announced yet.

{{< taglist tag="Exynos 2700" style="cards" >}}
