---
weight: 65
title: Rockchip RK3502
#bookCollapseSection: true
soc-series:
- RK35XX
soc:
- RK3502
tags:
- SOC-RK
summary: Rockchip RK3502 (RK3502G2) 22nm appliance/robot-vacuum SoC — triple-core Cortex-A7 + Cortex-M0, 128 MB SiP DDR3L, 2D graphics engine, DVP camera, rich audio/PWM/UART I/O.
---
# Rockchip RK3502

The **RK3502** (shipped as **RK3502G2**) is a specialized, cost-optimized derivative of the [RK3506](/docs/soc-manufacturers/rockchip/rk3506/) architecture (`rk3502.dtsi` shares `rockchip,rk3506-cru.h`) designed for **robot vacuums** and smart home appliances.

It combines a **3× Cortex-A7** CPU, **1× Cortex-M0** real-time core, a 2D graphics engine (no 3D GPU), and **128 MB integrated SiP DDR3L** in a compact `QFN128L` package. Compared to RK3506G2, it omits the RMII Ethernet, CAN, and LCD display controllers in favor of DVP camera input via FLEXBUS, touch-key support, and rich PWM/audio/sensor interfaces.

## General Specifications
{{% details title="Specs" open=true %}}

{{< soc-specs >}}

{{% /details %}}

---

## Linux Support
{{% columns %}}
- ### Vendor BSP
  - Supported in `rockchip-linux/kernel` (`develop-6.6`, `develop-6.12`, `arch/arm/boot/dts/rockchip/rk3502.dtsi`)

- ### Mainline kernel
  - [ ] Not upstreamed

{{% /columns %}}

---

## Documentation
- [RK3502G2 Datasheet V1.1](assets/RK3502G2-Datasheet-V1.1.pdf)
- [Rockchip kernel `rk3502.dtsi` (`develop-6.12`)](https://github.com/rockchip-linux/kernel/blob/develop-6.12/arch/arm/boot/dts/rockchip/rk3502.dtsi)

---

## Boards with RK3502

{{< taglist tag="RK3502" style="cards" >}}
