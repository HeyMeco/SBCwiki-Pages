---
weight: 64
title: Rockchip RK3503
#bookCollapseSection: true
soc-series:
- RK35XX
soc:
- RK3503
tags:
- SOC-RK
summary: Rockchip RK3503 (RK3503G) OEM derivative of the RK3506 triple-core Cortex-A7 + Cortex-M0 family in Rockchip vendor Linux kernels (6.6 / 6.12).
---
# Rockchip RK3503

The **RK3503** (and SiP variant **RK3503G**) is an OEM-targeted derivative of the [Rockchip RK3506](/docs/soc-manufacturers/rockchip/rk3506/) family that appears in Rockchip's vendor Linux trees (`develop-6.6` and `develop-6.12`). In `arch/arm/boot/dts/rockchip/rk3503.dtsi`, it directly includes `rk3506.dtsi` with no standalone public datasheet or retail SBCs documented.

## General Specifications
{{% details title="Specs" open=true %}}

{{< soc-specs >}}

{{% /details %}}

---

## Linux Support
{{% columns %}}
- ### Vendor BSP
  - Supported in `rockchip-linux/kernel` (`develop-6.6`, `develop-6.12`, `arch/arm/boot/dts/rockchip/rk3503.dtsi`)

- ### Mainline kernel
  - [ ] Not upstreamed

{{% /columns %}}

---

## Documentation
- [Rockchip kernel `rk3503.dtsi` (`develop-6.12`)](https://github.com/rockchip-linux/kernel/blob/develop-6.12/arch/arm/boot/dts/rockchip/rk3503.dtsi)

---

## Boards with RK3503

{{< taglist tag="RK3503" style="cards" >}}
