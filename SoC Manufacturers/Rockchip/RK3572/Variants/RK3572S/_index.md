---
weight: 26
title: Rockchip RK3572S
bookHidden: true
soc-series:
- RK35XX
soc:
- RK3572S
summary: Rockchip RK3572S cost-reduced variant in Rockchip Linux 6.12 — strips out the NPU, both GMAC Ethernet controllers, PCIe1, SATA, CAN, DSMC, EBC, and secondary display pipeline.
---
# Rockchip RK3572S

## Description

Cost-reduced variant of the [Rockchip RK3572](/docs/soc-manufacturers/rockchip/rk3572/) introduced in Rockchip's `develop-6.12` kernel tree (`rk3572s.dtsi`). It retains the RK3572 CPU cluster, Mali-G310 v2 GPU, UFS/eMMC/FSPI storage, VPU (`rkvdec`/`rkvenc`), one PCIe controller (`pcie0`), and USB controllers, while removing the **NPU**, both **GMAC Ethernet** controllers, `pcie1`, **SATA** (`sata0`/`sata1`), **CAN** (`can0`–`can3`), **DSMC**, **EBC** (E-ink), and the secondary display pipeline (`vopl`/`vp1`).

## General Specifications
{{% details title="Specs" open=true %}}

{{< soc-specs >}}

{{% /details %}}

---

## Documentation
- [Rockchip kernel `rk3572s.dtsi` (`develop-6.12`)](https://github.com/rockchip-linux/kernel/blob/develop-6.12/arch/arm64/boot/dts/rockchip/rk3572s.dtsi)

---

## Boards with RK3572S

{{< taglist tag="RK3572S" style="cards" >}}
