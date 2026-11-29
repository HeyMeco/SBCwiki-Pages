---
weight: 19
title: Rockchip RK3582
#bookCollapseSection: true
soc-series:
- RK35XX
soc:
- RK3582
tags:
- SOC-RK
summary: Rockchip RK3582 cost-reduced headless 8nm SoC — hexa-core (2× Cortex-A76 + 4× Cortex-A55), 5 TOPS NPU, no 3D GPU, 8K video decode/encode, pin-compatible with RK3588S.
---
# Rockchip RK3582

The **RK3582** is a cost-reduced, pin-to-pin compatible derivative of the [Rockchip RK3588S](/docs/soc-manufacturers/rockchip/rk3588/variants/rk3588s/) in the same 17 × 17 mm `FCCSP1253L` package. It harvests RK3588 silicon into a **hexa-core** CPU (**2× Cortex-A76 + 4× Cortex-A55**) with the **3D GPU disabled** (retaining only the 2D RGA engine), while keeping a **5 TOPS** NPU, 8K video decode/encode, and the RK3588S I/O suite.

It is commonly used in budget headless SBCs and network appliances such as the Radxa ROCK 5C Lite and Radxa E52C.

## General Specifications
{{% details title="Specs" open=true %}}

{{< soc-specs >}}

{{% /details %}}

---

## Linux Support
{{% columns %}}
- ### Vendor BSP
  - Based on RK3588 BSP (`6.1` / `5.10`) and `rkbin` (`RK3582MINIALL.ini`)

- ### Mainline kernel
  - [ ] Fully supported
  - [x] Works (`rockchip,rk3582` in mainline Linux and U-Boot, with OTP fixups disabling harvested cores/GPU)

{{% /columns %}}

---

## Documentation
- [RK3582 Datasheet V1.1](assets/RK3582-Datasheet-V1.1.pdf)
- [Rockchip rkbin `RK3582MINIALL.ini`](https://github.com/rockchip-linux/rkbin/blob/master/RKBOOT/RK3582MINIALL.ini)

---

## Boards with RK3582

{{< taglist tag="RK3582" style="cards" >}}
