---
weight: 37
title: Rockchip RK3566T
bookHidden: true
soc-series:
- RK35XX
soc:
- RK3566T
summary: Rockchip RK3566T lower-clocked bin of the RK3566 — quad-core Cortex-A55 capped around 1.4 GHz, supported in mainline Linux (used on Pine64 Quartz64 Zero).
---
# Rockchip RK3566T

## Description

Lower-clocked, power- and cost-optimized bin of the [Rockchip RK3566](/docs/soc-manufacturers/rockchip/rk3566/) used in fanless low-cost single-board computers such as the Pine64 Quartz64 Zero. Retains the quad-core Cortex-A55 CPU, Mali-G52 2EE GPU, and 4K60 VPU of the RK3566 at a reduced peak CPU frequency (~1.4 GHz), and has dedicated device-tree support in mainline Linux (`arch/arm64/boot/dts/rockchip/`).

## General Specifications
{{% details title="Specs" open=true %}}

{{< soc-specs >}}

{{% /details %}}

---

## Documentation
- [Mainline Linux `arch/arm64/boot/dts/rockchip`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/arch/arm64/boot/dts/rockchip)

---

## Boards with RK3566T

{{< taglist tag="RK3566T" style="cards" >}}
