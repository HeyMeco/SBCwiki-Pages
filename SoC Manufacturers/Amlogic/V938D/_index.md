---
weight: 6
title: Amlogic V938D
soc-series:
- V
soc:
- V938D
tags:
- SOC-Amlogic
- V938D
summary: Amlogic V938D 6nm automotive smart-cockpit SoC - Octa-core CPU (about 100K DMIPS), LPDDR5X, new-generation Arm Mali GPU, 8 TOPS in-house NPU, HiFi 5 DSP.
---
# Amlogic V938D

The V938D is a 6 nm automotive-grade smart-cockpit SoC from Amlogic. It became public on 1 December 2026, when ThunderSoft and Amlogic announced a lower-cost cockpit controller built on it. One V938D runs several displays and systems: in-vehicle infotainment (IVI), the instrument cluster, a head-up display (HUD) and the around-view monitor (AVM). It also handles driver and occupant monitoring (DMS/OMS) and AI voice.

Confirmed by the announcement:

- **Process:** 6 nm
- **CPU:** octa-core, about 100K DMIPS
- **Memory:** LPDDR5X
- **GPU:** new-generation Arm Mali (model not named)
- **NPU:** Amlogic in-house NPU, 8 TOPS (figure quoted by a ThunderSoft VP)
- **DSP:** HiFi 5

## General Specifications
{{% details title="Specs" open=true %}}

{{< soc-specs >}}

{{% /details %}}

> Source note: the structured fields only hold what the ThunderSoft/Amlogic announcement states. Amlogic has not published a datasheet, core types, clocks, GPU model, memory speed or capacity, video codecs or I/O for the V938D. Lines marked "assumed" are not confirmed (see below).

### Assumed: automotive derivative of the A311Y3

> **Unconfirmed.** Amlogic has not said which platform the V938D is based on. The values below are an assumption, not vendor data.

The V938D is assumed to be an automotive derivative of Amlogic's 6 nm A311Y3 ("A9") edge-AI SoC. Its confirmed figures match the A311Y3: 6 nm, octa-core, LPDDR5X, a new-generation Mali GPU and an 8 TOPS NPU. Amlogic's H1 2026 report names smart cockpits as an A311Y3 market. A Dongwu Securities note from April 2026 said that a 6 nm cockpit chip derived from Amlogic's consumer platform was in automotive qualification.

If that holds, the V938D would have the A311Y3's:

- TSMC 6 nm process
- 2× Cortex-A78 + 6× Cortex-A55 CPU
- Mali-G625 GPU
- 8 TOPS ADLA NPU
- up to 16 GB LPDDR5X-6400

The A311Y3's I/O is **not** assumed for the V938D. That covers PCIe, HDMI, CAN FD and video codecs. Amlogic's automotive parts can differ there from the consumer chips they come from, as the V901D did from the S905X4.

---

## Linux Support

### Mainline kernel
- [ ] Fully supported
- [ ] Works but not all features are implemented.

No Linux or mainline support has been announced. ThunderSoft supplies the software for its reference cockpit controller.

---

## Documentation
- Technical Reference Manual

---

## Resources

- [ThunderSoft/Amlogic: cockpit controller built on the V938D (2026-12-01)](https://www.einpresswire.com/article/959960506/thundersoft-amlogic-collaborate-on-cost-effective-automotive-grade-smart-cockpit-controller-built-on-amlogic-v938d-soc)
- [Amlogic official website](https://www.amlogic.com/)

Sources for the A311Y3 assumption:

- [Amlogic unveils the A311Y3 6 nm SoC (press release)](https://www.einpresswire.com/article/921547172/amlogic-unveils-a311y3-next-generation-6nm-soc-built-to-power-the-edge-ai-ecosystem)
- [CNX Software: Amlogic A311Y3 octa-core edge AI SoC (2026-06-17)](https://www.cnx-software.com/2026/06/17/amlogic-a311y3-octa-core-edge-ai-soc-features-cortex-a78-a55-cores-8-tops-npu-lpddr5-support/)
- [Amlogic H1 2026 report (Chinese, PDF)](https://static.cninfo.com.cn/finalpage/2026-08-20/1225482822.PDF)
- [Dongwu Securities research note on Amlogic (Chinese, PDF)](https://pdf.dfcfw.com/pdf/H3_AP202604301821789664_1.pdf?1777517498000.pdf=)

---

## Boards with V938D

There is no public SBC or development board. ThunderSoft has a reference cockpit controller built on the V938D.

{{< taglist tag="V938D" style="cards" >}}
