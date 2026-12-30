# Leran Lyu · 吕乐然

**Computational Scientist · Scientific Machine Learning & Semiconductor Simulation**

I build semiconductor simulation tools, from finite-element solvers to neural surrogates that run in a browser. As a research assistant at ETH Zurich’s [Institute of Electromagnetic Fields](https://ife.ee.ethz.ch/), I study how accurately we can predict fields inside a device and which device parameters we can recover from those fields.

I’m open to industry roles in **scientific ML, TCAD/EDA and semiconductor simulation**.

[Website](https://leranlyu.github.io/) · [Live demo](https://leranlyu.github.io/ebm-pinn-lab/) · [CV](https://leranlyu.github.io/Leran_Lyu_CV_EN.pdf) · [中文简历](https://leranlyu.github.io/Leran_Lyu_CV_ZH.pdf) · [LinkedIn](https://www.linkedin.com/in/llr015) · [Email](mailto:llr015@outlook.com)

<details>
<summary>中文简介</summary>

我在苏黎世联邦理工学院电磁场研究所担任研究助理，开发半导体器件有限元求解器和物理信息神经网络。我研究如何快速预测器件内部的物理场，以及能从电场分布中反推出哪些器件参数。

目前正在寻找科学机器学习、TCAD/EDA 和半导体仿真方向的工业界岗位。欢迎查看[个人主页](https://leranlyu.github.io/)、[PINN4EBM 研究成果](https://github.com/leranlyu/pinn4ebm_present)或[在线体验器件仿真](https://leranlyu.github.io/ebm-pinn-lab/)。

</details>

## [EBM PINN Lab](https://leranlyu.github.io/ebm-pinn-lab/)

How does changing the bias or doping affect an n⁺–n⁻–n⁺ silicon device? Try the five-dimensional surrogate to predict eight physical fields, or run the inverse model to estimate device parameters from an electric-field profile.

| Speedup vs. ATLAS | Mean relative L² error | Held-out ATLAS cases |
| :---: | :---: | :---: |
| **≈390×** | **0.48%** | **12** |

[Run the simulation](https://leranlyu.github.io/ebm-pinn-lab/) · [Research results](https://github.com/leranlyu/pinn4ebm_present)

<details>
<summary>See the field profiles and benchmark details</summary>

![Six field profiles predicted by the 5D surrogate compared with ATLAS at W = 220 nm](https://leranlyu.github.io/surrogate.png)

- **Accuracy.** I trained the surrogate with 10 reference profiles and averaged relative L² errors equally across eight fields and 12 held-out cases. The physics-only model averaged 0.70%.
- **Timing.** ATLAS took 145 s per case. Surrogate inference took 0.37 s for 1,000 points using Node.js 24 on a shared cloud CPU. The comparison excludes training time.

</details>

## Selected projects

**[PINN4EBM · Inverse device design](https://github.com/leranlyu/pinn4ebm_present) · PyTorch and Silvaco ATLAS**

I designed a doping profile to match a target electric field in a 200 nm silicon device. The field error was 0.124% in the design model and 0.894% when I tested the same profile independently in ATLAS.

**[PINN4HDM · Semiconductor transport](https://github.com/leranlyu/pinn4hdm_present) · PyTorch**  
I built physics-informed neural networks for 1D and 2D hydrodynamic and energy-balance transport. In inverse experiments, the best reconstruction of a 0.5 V bias reached 0.038% relative error.

**[2D GaAs drift–diffusion solver](https://github.com/leranlyu/ddm_2d_for_gaas_present) · MATLAB**  
I assembled the finite-element equations for Poisson and carrier continuity, implemented backward Euler time stepping and relaxed Gummel iteration, and checked the resulting fields and currents against COMSOL.

## Background

I’ve completed all credits for the M.Sc. in Computational Science and Engineering at ETH Zurich. I hold dual B.Sc. degrees in Materials Science and Engineering and Mathematics with Computer Science from Guangdong Technion.

Outside semiconductor research, I’ve worked on [Huayuan](https://github.com/leranlyu/huayuan), a WeChat mini program for water delivery, and a [Game Boy assembly project](https://github.com/leranlyu/GAMEBOY_DEMO_GROUP2).
