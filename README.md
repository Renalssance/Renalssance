![Bono · @Renalssance · 卫星遥感插画](cover.png)

<p align="center">一位热爱代码的全栈开发者 / 极客 / 创造者</p>

## 个人项目 · Personal Projects

### [ResuMate-Agent](https://github.com/Renalssance/ResuMate-Agent) · 简历与岗位匹配工作台

[![ResuMate 工作台截图，点击查看项目界面](resumate-workspace.png)](https://github.com/Renalssance/ResuMate-Agent#界面预览)

**从一份简历和一条岗位描述开始。** 逐条查看匹配判断的原文依据，再据此准备面试。<br>
*Compare a résumé with a job description, trace each match to its source, and prepare for the interview.*

**[本地运行 · Quick start](https://github.com/Renalssance/ResuMate-Agent#快速开始)**　·　[更多界面 · Screenshots](https://github.com/Renalssance/ResuMate-Agent#界面预览)　·　Vue 3 / FastAPI / LangGraph

### 更多项目 · More projects

| 项目 · Repository | 用途 · What it does |
| --- | --- |
| [experiment-observatory](https://github.com/Renalssance/experiment-observatory) | **实验追踪** · 查看实验血缘、曲线与报告。<br><em>Trace experiment lineage and compare run curves and reports.</em> |
| [LangGraph-trip-planner](https://github.com/Renalssance/LangGraph-trip-planner) | **旅行规划** · 结合高德地图、天气与个人偏好修订逐日行程。<br><em>Plan daily itineraries with Amap, weather, and traveler preferences.</em> |
| [fitness-app](https://github.com/Renalssance/fitness-app) | **动作目录 API** · 查询健身动作，通过 OpenAPI 接入客户端。<br><em>Browse exercise records and connect a client using OpenAPI.</em> |

## iData实验室·上海科技大学信息科学与技术学院

*iData lab · SIST， Shanghaitech*

### 论文 · Publications

#### 卫星下行中的稳健特征传输

[Robust Information Bottleneck for Satellite Edge Inference Over MIMO Channel](https://ieeexplore.ieee.org/abstract/document/11656259)

*IEEE Transactions on Wireless Communications · 2026*<br>
卫星边缘推理 · 鲁棒信息瓶颈 · MIMO 衰落信道 · 任务导向通信

<details>
<summary>查看英文摘要 · Abstract (author manuscript)</summary>

The exponential growth in data generation from Low Earth Orbit (LEO) satellites has created a critical downlink bottleneck, rendering traditional ’download-then-process’ paradigms infeasible for time-sensitive applications. To address this, we propose the Source-Channel Robust Information Bottleneck (SC-RIB) framework for task-oriented satellite communication over fading MIMO channels. Unlike conventional Joint Source-Channel Coding (JSCC) schemes that prioritize reconstruction fidelity, SC-RIB leverages the Information Bottleneck (IB) principle to extract minimal yet sufficient semantic features for downstream inference. Crucially, we introduce a dual-robustness mechanism: (1) Source-Robustness, enforced via Fisher Information regularization, ensures encoder insensitivity to input perturbations (e.g., sensor noise, cloud residues); and (2) Channel-Robustness, achieved through a receiver-side invariance penalty, guarantees feature stability against stochastic channel fading without requiring instantaneous Channel State Information (CSI). Extensive experiments on MNIST and the RaVÆn change detection dataset demonstrate that SC-RIB significantly outperforms state-of-the-art baselines, exhibiting superior generalization across varying SNR regimes and Rician K-factors.

</details>

#### 输入与信道同时含噪时的边缘推理

[Fisher-Robust Information Bottleneck for Task-Oriented Communication with Noisy Data](https://ieeexplore.ieee.org/document/10827769)

*WCSP · 2024*<br>
费舍尔信息 · 鲁棒编码 · 边缘推理 · 数据噪声与信道噪声

<details>
<summary>查看英文摘要 · Abstract</summary>

In this paper, we consider task-oriented communication for edge AI inference, where the edge device extracts features from input data with potential noise and then transmits the encoded representations to the edge server over the physical channel for inference tasks. However, it remains an open problem to balance the trade-off between inference accuracy and robustness in the presence of both data noise and channel noise. To address this issue, we propose a robust encoding framework for task-oriented communication, named Dual-Robust Encoding (DRE), where a robust encoding framework is developed, named Fisher-Robust Information Bottleneck (FR-IB), to balance the tradeoff between relevance and robustness. We derive a tractable variational upper bound of the FR-IB objective function using the variational approximation to overcome the computational intractability of mutual information. Experiments on image classification tasks demonstrate that DRE outperforms baseline methods, showing improved robustness to data and channel variations.

</details>

#### 链路受损时的多视角协同推理

Robust Task-Oriented Communication for Cooperative Multi-View SAGIN Edge Inference

<!-- 论文公开后，为上方英文论文名添加 DOI 或论文链接。 -->

*GLOBECOM 2026 · 已接收 / Accepted*<br>
空天地一体化网络 · 多视角协同边缘推理 · 鲁棒分布式信息瓶颈 · 联合信源信道编码

<details>
<summary>查看英文摘要 · Abstract</summary>

Space-air-ground integrated networks (SAGINs) enable cooperative multi-view edge inference by integrating ground, aerial, and satellite observations. However, heterogeneous fading, unequal link qualities, and intermittent erasures make reliable multi-view feature transmission fundamentally challenging. Existing task-oriented communication methods mainly optimize pre-transmission task relevance and may therefore suffer severe performance degradation after wireless corruption. In this paper, we propose a robust distributed information bottleneck (RDIB) framework for cooperative multi-view SAGIN edge inference. RDIB shifts relevance evaluation from transmitter-side latent features to receiver-side representations and jointly optimizes global relevance, per-view relevance, and coding redundancy to improve robustness under heterogeneous channel impairments. We further derive a tractable variational objective and develop an end-to-end multi-branch JSCC framework for practical training. Experiments on the AiRound dataset show that RDIB improves robustness over two representative baselines in low-SNR and high-erasure regimes, while providing a favorable accuracy--robustness tradeoff under missing-view conditions and maintaining competitive accuracy under favorable links.

</details>

### 工具与指南 · Tools & Guides

**[实验室指南 · iData_Lab](https://github.com/Renalssance/iData_Lab)**<br>
集群服务器指南、门禁申请流程与 LaTeX 数学符号表。<br><em>Cluster documentation, lab access instructions, and a LaTeX math reference.</em>

**[实验监控 · experiment-observatory](https://github.com/Renalssance/experiment-observatory)**<br>
跟踪运行状态，回看失败实验的配置和日志。<br><em>Monitor active runs and inspect the configuration and logs of failed experiments.</em>

---

### 关于我 · About me

我是 Bono。我开发 AI 应用和实验工具，也研究卫星链路有噪声、不同视角的数据偶尔缺失时，怎样让边缘设备仍能可靠地完成推理。

*I build AI applications and tools for tracking experiments. My research explores how edge inference can stay reliable when satellite links are noisy or some views are missing.*

<details>
<summary><strong>技术栈与项目实现 · Tech stack in practice</strong></summary>

| 用途 · Area | 技术 · Stack | 项目中的用法 · In practice |
| --- | --- | --- |
| 智能体编排 · Agents | LangGraph · LangChain | [旅行规划器](https://github.com/Renalssance/LangGraph-trip-planner) 检索地点、生成行程，并根据评估结果修订计划。 |
| 全栈应用 · Web | Vue 3 · TypeScript · Python · FastAPI | [ResuMate-Agent](https://github.com/Renalssance/ResuMate-Agent) 把简历解析和岗位匹配接入工作台。 |
| 本地存储与检索 · Data | SQLite · Chroma | [ResuMate-Agent](https://github.com/Renalssance/ResuMate-Agent) 在本地保存结构化数据并检索相关内容。 |
| 实验监控 · Experiments | Python 标准库 | [实验观测台](https://github.com/Renalssance/experiment-observatory) 在浏览器里呈现运行记录、评估曲线和实验血缘。 |

<p align="left">
  <img alt="React" src="https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB" />
  <img alt="Vue.js" src="https://img.shields.io/badge/Vue.js-35495E?style=flat&logo=vue.js&logoColor=4FC08D" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-007ACC?style=flat&logo=typescript&logoColor=white" />
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-43853D?style=flat&logo=node.js&logoColor=white" />
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" />
  <img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" />
  <img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white" />
</p>

</details>

<p align="center">
  <a href="https://github.com/readme-typing-svg/readme-typing-svg">
    <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&pause=1000&color=6B8CA8&center=true&vCenter=true&width=435&lines=I+write+code.;I+build+cool+stuff.;Always+learning...;Open+Source+Enthusiast." alt="Typing SVG" />
  </a>
</p>

[联系我 · Email](mailto:zhujl2024@shanghaitech.edu.cn)　·　<img src="https://komarev.com/ghpvc/?username=Renalssance&label=Profile%20Views&color=2f4b6e&style=flat" alt="访问量" />
