![Bono · @Renalssance · 卫星遥感插画](cover.png)

<h1 align="center">Hi 👋, I'm <a href="https://github.com/Renalssance">Bono</a></h1>
<h3 align="center">一位热爱代码的 全栈开发者 / 极客 / 创造者 🚀</h3>

<p align="center">
  <a href="https://github.com/readme-typing-svg/readme-typing-svg">
    <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&pause=1000&color=6B8CA8&center=true&vCenter=true&width=435&lines=I+write+code.;I+build+cool+stuff.;Always+learning...;Open+Source+Enthusiast." alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="mailto:zhujl2024@shanghaitech.edu.cn">
    <img src="https://img.shields.io/badge/Email-2F4B6E?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</p>

## 个人项目 · Personal Projects

### [ResuMate-Agent](https://github.com/Renalssance/ResuMate-Agent)

把简历和岗位描述放在一起，查看每条匹配判断的原文依据，再用匹配结果准备面试。工作台使用 Vue 3、FastAPI 和 LangGraph。  
Compare a résumé with a job description, trace each match back to its source, and use the results to prepare for an interview. Built with Vue 3, FastAPI, and LangGraph.

**[查看界面 · Screenshots](https://github.com/Renalssance/ResuMate-Agent#界面预览)** · [本地运行 · Quick start](https://github.com/Renalssance/ResuMate-Agent#快速开始)

| 项目 · Repository | 简介 · Overview |
| --- | --- |
| [experiment-observatory](https://github.com/Renalssance/experiment-observatory) | 在浏览器里追溯本地实验的上下游关系，查看运行曲线和报告。<br>Trace how local experiments relate to one another and inspect their curves and reports in a browser. |
| [LangGraph-trip-planner](https://github.com/Renalssance/LangGraph-trip-planner) | 结合高德地图和旅行知识生成逐日行程，再按天气、路程和个人偏好修订。<br>A LangGraph planner builds daily itineraries with Amap and revises them for weather, travel time, and personal preferences. |
| [fitness-app](https://github.com/Renalssance/fitness-app) | 从动作目录 API 开始构建健身应用，开发者可以查询动作列表、查看详情或读取 OpenAPI 定义。<br>A fitness app starting with an exercise catalog API. Explore exercise records and inspect the OpenAPI contract. |

## 实验室相关 · Lab

**[iData_Lab](https://github.com/Renalssance/iData_Lab)** · 实验室指南 / Lab handbook  
查阅集群服务器使用说明、门禁申请流程和 LaTeX 数学符号表。  
Find the cluster guide, the lab access procedure, and a LaTeX math symbol reference.

**[experiment-observatory](https://github.com/Renalssance/experiment-observatory)** · 实验监控 / Experiment monitoring  
跟踪正在运行的实验，对照评估曲线，并回到配置和日志排查失败的运行。  
Monitor active runs, compare evaluation curves, and inspect the configuration and logs when a run fails.

### 论文 · Publications

#### [Robust Information Bottleneck for Satellite Edge Inference Over MIMO Channel](https://ieeexplore.ieee.org/abstract/document/11656259)

*IEEE Transactions on Wireless Communications* · 2026  
卫星边缘推理 · 鲁棒信息瓶颈 · MIMO 衰落信道 · 任务导向通信

<details>
<summary>查看英文摘要 · Abstract (author manuscript)</summary>

The exponential growth in data generation from Low Earth Orbit (LEO) satellites has created a critical downlink bottleneck, rendering traditional ’download-then-process’ paradigms infeasible for time-sensitive applications. To address this, we propose the Source-Channel Robust Information Bottleneck (SC-RIB) framework for task-oriented satellite communication over fading MIMO channels. Unlike conventional Joint Source-Channel Coding (JSCC) schemes that prioritize reconstruction fidelity, SC-RIB leverages the Information Bottleneck (IB) principle to extract minimal yet sufficient semantic features for downstream inference. Crucially, we introduce a dual-robustness mechanism: (1) Source-Robustness, enforced via Fisher Information regularization, ensures encoder insensitivity to input perturbations (e.g., sensor noise, cloud residues); and (2) Channel-Robustness, achieved through a receiver-side invariance penalty, guarantees feature stability against stochastic channel fading without requiring instantaneous Channel State Information (CSI). Extensive experiments on MNIST and the RaVÆn change detection dataset demonstrate that SC-RIB significantly outperforms state-of-the-art baselines, exhibiting superior generalization across varying SNR regimes and Rician K-factors.

</details>

#### [Fisher-Robust Information Bottleneck for Task-Oriented Communication with Noisy Data](https://ieeexplore.ieee.org/document/10827769)

*WCSP* · 2024  
费舍尔信息 · 鲁棒编码 · 边缘推理 · 数据噪声与信道噪声

<details>
<summary>查看英文摘要 · Abstract</summary>

In this paper, we consider task-oriented communication for edge AI inference, where the edge device extracts features from input data with potential noise and then transmits the encoded representations to the edge server over the physical channel for inference tasks. However, it remains an open problem to balance the trade-off between inference accuracy and robustness in the presence of both data noise and channel noise. To address this issue, we propose a robust encoding framework for task-oriented communication, named Dual-Robust Encoding (DRE), where a robust encoding framework is developed, named Fisher-Robust Information Bottleneck (FR-IB), to balance the tradeoff between relevance and robustness. We derive a tractable variational upper bound of the FR-IB objective function using the variational approximation to overcome the computational intractability of mutual information. Experiments on image classification tasks demonstrate that DRE outperforms baseline methods, showing improved robustness to data and channel variations.

</details>

#### Robust Task-Oriented Communication for Cooperative Multi-View SAGIN Edge Inference

<!-- 论文公开后，在上方标题中添加 DOI 或论文链接。 -->

*GLOBECOM 2026* · 已接收 / Accepted  
空天地一体化网络 · 多视角协同边缘推理 · 鲁棒分布式信息瓶颈 · 联合信源信道编码

<details>
<summary>查看英文摘要 · Abstract</summary>

Space-air-ground integrated networks (SAGINs) enable cooperative multi-view edge inference by integrating ground, aerial, and satellite observations. However, heterogeneous fading, unequal link qualities, and intermittent erasures make reliable multi-view feature transmission fundamentally challenging. Existing task-oriented communication methods mainly optimize pre-transmission task relevance and may therefore suffer severe performance degradation after wireless corruption. In this paper, we propose a robust distributed information bottleneck (RDIB) framework for cooperative multi-view SAGIN edge inference. RDIB shifts relevance evaluation from transmitter-side latent features to receiver-side representations and jointly optimizes global relevance, per-view relevance, and coding redundancy to improve robustness under heterogeneous channel impairments. We further derive a tractable variational objective and develop an end-to-end multi-branch JSCC framework for practical training. Experiments on the AiRound dataset show that RDIB improves robustness over two representative baselines in low-SNR and high-erasure regimes, while providing a favorable accuracy--robustness tradeoff under missing-view conditions and maintaining competitive accuracy under favorable links.

</details>

---

### 🧐 About Me

- 🔭 I’m currently working on [ResuMate-Agent](https://github.com/Renalssance/ResuMate-Agent)
- 🌱 I’m currently learning **Rust, Web3, and AI**
- 👯 I’m looking to collaborate on **Open Source Projects**
- 💬 Ask me about **React, Node.js, Python**
- 📫 How to reach me: **zhujl2024@shanghaitech.edu.cn**

---

### 🛠️ Tech Stack

<p align="left">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Vue.js-35495E?style=for-the-badge&logo=vue.js&logoColor=4FC08D" />
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
</p>

---


<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Renalssance&label=Profile%20Views&color=2f4b6e&style=flat" alt="访问量" />
</p>

