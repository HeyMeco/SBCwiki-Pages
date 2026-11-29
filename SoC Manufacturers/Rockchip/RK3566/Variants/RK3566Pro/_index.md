---
weight: 36
title: Rockchip RK3566Pro
bookHidden: true
soc-series:
- RK35XX
soc:
- RK3566Pro
summary: Rockchip RK3566Pro RK3566-family derivative in Rockchip Linux BSPs (6.1–6.12) — removes eDP and updates ISP/USB PIPE configuration relative to RK3566.
---
# Rockchip RK3566Pro

## Description

Derivative of the [Rockchip RK3566](/docs/soc-manufacturers/rockchip/rk3566/) introduced in Rockchip's vendor Linux trees (`develop-6.1`, `develop-6.6`, `develop-6.12` via `rk3566pro.dtsi`). It carries the compatible string `"rockchip,rk3566pro", "rockchip,rk3566"`, removes eDP display output, configures `usbdrd_dwc3` as USB 2.0 high-speed on `u2phy0_otg`, and enables expanded `rkisp` IQ features.

## General Specifications
{{% details title="Specs" open=true %}}

{{< soc-specs >}}

{{% /details %}}

---

## Documentation
- [Rockchip kernel `rk3566pro.dtsi` (`develop-6.12`)](https://github.com/rockchip-linux/kernel/blob/develop-6.12/arch/arm64/boot/dts/rockchip/rk3566pro.dtsi)

---

## Boards with RK3566Pro

{{< taglist tag="RK3566Pro" style="cards" >}}
