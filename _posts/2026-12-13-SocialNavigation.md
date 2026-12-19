---
layout: post
title: "机器人社交式导航（Social Navigation）技术调研：从动态避障到主动通行与人机协商"
date:   2026-12-13
tags: [Robotics]
comments: true
author: kwanwaipang
toc: true
excerpt: "本文从具身导航算法研发的角度，系统梳理机器人社交式导航的研究现状，包括社会空间建模、行人运动预测、交互式决策、主动通行与低速试探、社会化轨迹规划，以及相关数据集、开源代码和评测体系，并探讨面向轮式移动机器人的工程实现路线。"
---


<!-- * 目录
{:toc} -->

> **NOTE：** 版本：v1.0
>
> > Created by ChatGPT 6.2
>
> 版本：v1.1
>
> > Created by Gemini Neon

# 引言

随着服务机器人与具身智能机器人加速走向酒店、商场、银行大厅及办公楼等真实人类活动空间，移动机器人导航面临的核心挑战已不再局限于建图定位、全局路径规划与常规动态避障。

在实际部署中，常能观察到两类截然不同的表现：在狭窄走廊中遇到迎面行人时，表现良好的配送机器人会提前减速、微调航向以传递明确的避让意图，并在确认通行净空后平滑恢复车速；在电梯口或人群短时滞留通道时，也能借助语音提示或受控低速试探表达通行需求，引导行人自然让行。反观传统导航栈，在这类场景下往往容易反复急停、左右振荡，甚至因所有几何路径均被动态障碍物膨胀区域截断而陷入死锁。

这一现象背后，正是近年来机器人学与人机交互（HRI）交叉领域的核心方向——**机器人社交式导航（Social Navigation / Socially Aware Robot Navigation）**。

传统导航侧重于“几何无碰撞”，而社交式导航进一步将人的行为模式、运动意图、个人空间、社会规范以及人机双向影响纳入闭环决策。需要澄清的是，社交式导航的目标并非让机器人一味保守或被动退让，而是在**严格守住物理安全底线**的前提下，使机器人能够在人机共享空间中实现安全、自然、可预期且高效的通行。

本文立足移动机器人感知与导航算法研发视角，重点梳理窄道通行、密集人群、主动让行、低速试探与交互式轨迹规划等关键议题。调研文献以 2020—2026 年的代表性工作为主，并回溯若干奠基性经典方法。需要说明的是，本文属于面向工程研发的专题技术调研，而非遵循系统综述协议的穷尽式统计；文中归纳的工程架构、统一代价表达与决策流程均基于文献提炼与进一步思考，尚不代表已完成真机闭环验证。

# 1. 什么是机器人社交式导航？

## 1.1 从传统导航到社交式导航

传统移动机器人导航通常由 SLAM、全局路径规划、局部规划、动态避障与底盘运动控制构成。即便引入了行人检测、多目标跟踪（MOT）与轨迹预测，大多数工程系统依然将行人简化为“带有速度与轮廓的动态障碍物”。

然而，真实行人并非沿固定轨迹运动的刚体障碍。行人能够实时观察机器人、推断其运动意图，并据此主动调整自身路线。换言之，人与机器人之间天然存在**双向耦合的运动交互**。基于这一差异，移动机器人导航的能力演进大致可划分为四个层次：

| 技术层次 | 核心关注问题 | 典型能力 |
| --- | --- | --- |
| Geometric Navigation | 环境是否存在几何可通行空间？ | 建图定位、全局规划、静态避障 |
| Dynamic Obstacle Avoidance | 未来一段时间内是否存在碰撞风险？ | 动态目标跟踪、轨迹预测、实时避障 |
| Socially Aware Navigation | 机器人的轨迹与速度是否符合社会规范？ | 个人空间建模、群体空间规避、运动自然性 |
| Interactive Social Navigation | 如何与行人协同化解通行冲突？ | 意图表达、主动让行、通行协商、双向交互预测 |

<div class="mermaid" style="display: flex; justify-content: center; width: 90%; margin: 0 auto;">
graph TD
    classDef default fill:#fff,stroke:#333,stroke-width:1px,color:#000,rx:2,ry:2;
    A[几何导航 Geometric Navigation] --> B[动态避障 Dynamic Avoidance]
    B --> C[社会意识导航 Socially Aware Navigation]
    C --> D[交互式社交导航 Interactive Social Navigation]
    A --- A1[几何可达与碰撞检测]
    B --- B1[行人跟踪与运动预测]
    C --- C1[个人空间与社会规范]
    D --- D1[双向预测与通行协商]
</div>

*图 1. 从传统几何导航到交互式社交导航的能力演进（本文归纳）。*

上述四层划分主要用于厘清算法能力的演进脉络，并非学术界统一的术语标准。在现有文献中，Human-Aware Navigation、Socially Aware Navigation 与 Socially Compliant Navigation 等术语的边界往往存在一定重叠。

## 1.2 社交式导航的研究体系

Singamaneni 等人在 IJRR 2024 发表的综述 [A Survey on Socially Aware Robot Navigation: Taxonomy and Future Challenges](https://www.google.com/search?q=https%3A%2F%2Fdoi.org%2F10.1177%2F02783649241230562)，系统梳理了近十年该领域的研究进展，并从机器人形态、规划与决策方法、情境感知与理解、评价体系及工具四个维度建立了多维分类框架。同年，Karwowski 等人在 Sensors 发表的综述 [Bridging Requirements, Planning, and Evaluation: A Review of Social Robot Navigation](https://www.google.com/search?q=https%3A%2F%2Fdoi.org%2F10.3390%2Fs24092794) 则从用户研究出发，将物理安全、感知安全（Perceived Safety）、运动自然性与社会规范遵循作为核心需求，打通了“需求—算法—评测”之间的映射关系。

从具身导航系统的模块划分来看，社交式导航可进一步拆解为五个紧密耦合的子问题：

* **Social Perception（社会感知）**：估计行人的位置、速度、朝向、状态不确定性、行为意图及群体关系。
* **Social Spatial Modeling（社会空间建模）**：构建动态个人空间、群体交互空间及场景级社会可通行性模型。
* **Interaction-aware Prediction（交互式预测）**：预测行人未来轨迹，以及行人对机器人不同候选动作的可能响应。
* **Social Decision Making（社会化决策）**：在直接通行、主动礼让、低速试探、通行协商、等待或绕行之间做出合理切换。
* **Social Motion Planning and Control（社会化运动规划与控制）**：在满足底盘运动学与物理安全约束的同时，生成平滑、可理解且符合社会规范的轨迹。

在系统设计中，必须严格区分**物理安全（Physical Safety）与**社会舒适度（Social Comfort）。一方面，无碰撞只是底线，并不等同于行人感到安全或舒适；另一方面，即使在狭窄通道中难以维持理想的社会舒适距离，也绝不能以削弱或放宽物理安全约束作为代价。



## Social Costmap 交互式仿真实验

为了更加直观地理解社交代价地图（Social Costmap）的构建原理，基于 ROS2 Nav2 的开源项目 [nav2_social_costmap_plugin](https://github.com/robotics-upo/nav2_social_costmap_plugin)，设计了一个交互式网页仿真工具。

通过调整机器人尺寸、通道宽度、障碍物膨胀参数、行人运动状态以及 Social Layer 的相关参数，可以直观地观察不同参数对社会代价分布、可通行空间及路径规划的影响。

{% raw %}
<div style="width: 100%; margin: 20px auto;">
    <iframe
        src="https://r-c-group.github.io/blog_media/social_navigation_nav2.html"
        title="Social Navigation · Nav2"
        width="100%"
        height="950"
        style="border: 1px solid #e0e0e0; border-radius: 8px;"
        loading="lazy"
        allowfullscreen>
    </iframe>
</div>

<div style="text-align: center; font-size: 14px; color: #666;">
    Social Navigation · Nav2：社会代价地图交互式仿真
</div>
{% endraw %}

下面则是单个行人的社交costmap的可视化交互：

<div style="width: 100%; margin: 20px auto;">
    <iframe
        src="https://r-c-group.github.io/blog_media/social_costmap_demo.html"
        title="Social Navigation · Nav2"
        width="100%"
        height="950"
        style="border: 1px solid #e0e0e0; border-radius: 8px;"
        loading="lazy"
        allowfullscreen>
    </iframe>
</div>


# 2. 社会感知与社会空间建模

## 2.1 Social Perception：从动态障碍物到 Human State

在传统动态避障中，行人的位置、速度与外接轮廓通常足以支撑基本避碰；而在社交式导航中，感知模块需要输出更具语义与不确定性表征的人体状态（Human State）：

$$
\mathcal{H}_i = \{p_i, v_i, \theta_i, \Sigma_i, z_i, g_i\}
$$

其中，$p_i$、$v_i$ 与 $\theta_i$ 分别表示第 $i$ 个行人的位置、速度与身体朝向；$\Sigma_i$ 为状态估计协方差（表征感知不确定性）；$z_i$ 表示行为状态或通行意图的概率分布；$g_i$ 表示其所属的群体标识。

| 感知信息 | 常见实现方式 | 在社交导航中的作用 |
| --- | --- | --- |
| 人体位置与速度 | LiDAR / RGB-D 检测、多目标跟踪、Kalman Filter | 碰撞风险预测与连续状态跟踪 |
| 身体朝向 | 视觉人体姿态估计、3D 朝向估计 | 构建非对称个人空间、判别通行方向 |
| 运动意图 | 历史轨迹特征、减速与侧移模式识别 | 辅助判断潜在让行、停步或横穿行为 |
| 注意力线索 | 头部朝向、视线方向估计 | 评估行人是否已注意到机器人 |
| 群体关系 | 相对距离、身体朝向一致性、时序关联 | 识别交谈或同行群体，避免贸然穿行 |

在工程落地节奏上，建议优先确保人体检测、跨帧跟踪与速度估计的稳定性及低延迟，再逐步叠加视觉朝向与群体识别。尤其需要注意，**头部朝向不等同于真实注意力，短时减速也不必然代表愿意让行**——这类语义线索应作为带有置信度的概率输入，而非触发激进动作的确定性条件。

## 2.2 Proxemics：个人空间建模

Proxemics（空间关系学）源于 Edward T. Hall 在《The Hidden Dimension》（1966）中对人际交往距离的经典研究，后续被广泛引入人机交互与社交导航中。

早期的工程实现常围绕行人绘制静态同心圆代价，但真实的人际舒适区具有明显的方向性、速度相关性与场景依赖性。Nahum 等人在 2026 年发表的综述 [Advancing a Taxonomy of Proxemics for Socially Aware Robot Navigation](https://www.google.com/search?q=https%3A%2F%2Fpmc.ncbi.nlm.nih.gov%2Farticles%2FPMC13248410%2F)（Frontiers in Robotics and AI）综合了 2020—2025 年间的 39 项实证研究，将影响个人空间形态与尺度的变量系统归纳为 **Human、Robot、Environment 与 Context** 四个维度，强调个人空间模型必须从静态几何假设转向动态、情境自适应的表征。

面向局部轨迹规划器，一种简洁且易于工程调参的建模方式是**非对称高斯社会代价（Anisotropic Gaussian Social Cost）**。设机器人当前位置为 $p_r$，将其变换至第 $i$ 个行人的局部坐标系：

$$
q_i = R(-\theta_i)(p_r - p_i) = [x_i, y_i]^T.
$$

对应的个人空间代价可定义为：

$$
C_i(q_i) = A_i \exp\left[-\frac{1}{2}\left(\frac{x_i^2}{\sigma_{x,i}^2} + \frac{y_i^2}{\sigma_{y,i}^2}\right)\right],
$$

其中，行人前后方向采用非对称尺度（通常前方舒适区大于后方，且随行人行进速度拉伸）：

$$
\sigma_{x,i} = \begin{cases}
\sigma_{\text{front},i}, & x_i \geq 0, \\
\sigma_{\text{rear},i}, & x_i < 0.
\end{cases}
$$

对于多行人场景，可采用加权求和、最大值或其他有界聚合方式形成总社会代价：

$$
C_{\text{social}}(p_r) = \sum_i w_i C_i(q_i).
$$

实际部署中，高斯尺度与权重可根据行人速度、朝向置信度、机器人尺寸及场景宽度动态调节（上述公式为本文给出的通用建模范式，并非特定论文的唯一实现）。

**核心工程原则**：社会代价地图（Social Costmap）必须与物理碰撞地图（Physical Collision Map）解耦。前者作为软代价引导轨迹偏好与舒适度优化，后者则严格依据机器人真实 footprint、人体轮廓、感知误差与制动能力构建硬约束——绝不能为了强行穿过窄道而缩减人体实体占据区域。

## 2.3 Social Force Model：社会力模型

Helbing 与 Molnár 在 1995 年提出的 [Social Force Model](https://www.google.com/search?q=https%3A%2F%2Fdoi.org%2F10.1103%2FPhysRevE.51.4282) 以物理学类比描述人群动力学，其经典简化形式为：

$$
\dot{v}_i = \frac{v_i^{\text{des}} - v_i}{\tau_i} + \sum_{j \ne i} f_{ij} + \sum_w f_{iw},
$$

第一项驱动行人以松弛时间 $\tau_i$ 收敛至期望速度 $v_i^{\text{des}}$，后两项分别刻画其他行人与墙体/障碍物施加的排斥力。典型的行人间排斥力可写作：

$$
f_{ij} = A_i \exp\left(\frac{r_{ij} - d_{ij}}{B_i}\right) n_{ij}.
$$

社会力模型计算轻量，常用于人群仿真、短期运动预测及局部规划排斥势场。但其固有局限在于参数高度依赖场景标定，且难以刻画注意力缺失、主动礼让或复杂通行协商等高层社会行为。

## 2.4 F-Formation：群体社会空间

当两名或多名行人面对面交谈时，人与人之间虽然可能存在满足机器人尺寸的几何缝隙，但该区域属于群体的共享交互空间（O-space）。基于 F-Formation 理论，可通过行人的相对位置与身体朝向识别此类交谈构型。

因此，完整的社会空间地图不仅应包含个体个人空间，还应纳入群体交互空间。在银行大厅、酒店大堂或展厅等场景中，机器人应优先从交谈群体外侧绕行，而非机械地选择穿越两人之间的最短几何路径。

<div class="mermaid" style="display: flex; justify-content: center; width: 90%; margin: 0 auto;">
graph TD
    classDef default fill:#fff,stroke:#333,stroke-width:1px,color:#000,rx:2,ry:2;
    A[LiDAR / Camera / Depth] --> B[人体检测与多目标跟踪]
    B --> C[位置 / 速度 / 协方差]
    B --> D[朝向 / 行为 / 群体关系]
    C --> E[动态人体占据与风险预测]
    C --> F[非对称个人空间]
    D --> F
    D --> G[群体交互空间 F-Formation]
    F --> H[Social Costmap 软代价]
    G --> H
    E --> I[物理安全约束]
    H --> J[Social Motion Planner]
    I --> J
</div>

*图 2. 社会感知与社会空间建模流程（本文设计）。*

# 3. 行人运动预测与人机双向交互

## 3.1 从 Trajectory Prediction 到 Interaction-aware Prediction

主流的行人轨迹预测方法涵盖 Constant Velocity / Kalman Filter、Social-LSTM、Social-GAN、Trajectron++，以及近年来基于 Transformer 与 Diffusion 的多模态生成式预测模型。这类方法主要针对行人之间的交互进行建模，其条件分布可表示为：

$$
P(Y_H \mid H_t, M),
$$

其中，$H_t$ 为历史观测，$M$ 为环境地图，$Y_H$ 为行人的未来轨迹集合。

但在迎面会车、窄道错身或十字路口交汇时，人的未来轨迹并非独立于机器人之外。规划器真正需要的是**动作条件化人体响应预测（Action-conditioned Human Prediction）**：

$$
P(Y_H \mid H_t, M, U_R),
$$

即给定机器人候选控制序列 $U_R$，预测行人随之产生的响应分布。机器人选择原地停等、主动靠右礼让还是低速向前试探，往往会诱导行人走向截然不同的轨迹模态。

这一问题的经典根源正是 Trautman 与 Krause 在 [Unfreezing the Robot（IROS 2010）](https://www.google.com/search?q=https%3A%2F%2Fdoi.org%2F10.1109%2FIROS.2010.5654369) 及其 [IJRR 2015 扩展研究](https://www.google.com/search?q=https%3A%2F%2Fdoi.org%2F10.1177%2F0278364914557874) 中揭示的 **Freezing Robot Problem（机器人冻结问题）**：当规划器将人群视为不受自身影响的独立动态障碍时，在密集人群中所有前进路径均可能被判定为高风险，导致机器人彻底停滞。作者通过 Interacting Gaussian Processes（IGP）联合建模人与机器人的轨迹相关性，奠定了交互式社交导航的理论基石。

## 3.2 合作意图与多模态预测

聚焦窄道会车场景，可将行人的短期响应抽象为有限个语义模态——例如继续直行、减速观望、侧移让行、原地停留及未知异常——并结合实时观测不断更新各模态的后验权重：

$$
P(Y_H \mid H_t, M, U_R) = \sum_{k=1}^{K} \pi_k P_k(Y_H \mid H_t, M, U_R),
\qquad \sum_k \pi_k = 1.
$$

工程落地上可采取渐进路线：初期以常速度模型叠加规则生成的典型响应假设（如让行/不让行双分支），后期再依托真实人机交互数据学习模态概率与多模态轨迹分布。需要强调的是，**规划器必须在决策中显式保留“不合作”与“高不确定性”分支，绝不能乐观假设行人一定会主动让路**。

<div class="mermaid" style="display: flex; justify-content: center; width: 90%; margin: 0 auto;">
graph TD
    classDef default fill:#fff,stroke:#333,stroke-width:1px,color:#000,rx:2,ry:2;
    A[当前人机状态与环境] --> B[机器人候选运动行为]
    B --> C1[主动让行]
    B --> C2[低速试探]
    B --> C3[绕行或直接通行]
    C1 --> D[动作条件化人体响应预测]
    C2 --> D
    C3 --> D
    D --> E[多模态未来轨迹与概率]
    E --> F[安全 / 效率 / 社会代价评估]
    F --> G[执行当前安全控制]
    G --> H[观测真实人体响应]
    H --> A
</div>

*图 3. 基于机器人候选动作的人机双向预测与决策闭环（本文设计）。*

# 4. 社会化规划与运动控制算法

现有社交式导航算法大致沿五条技术脉络演进：社会代价与弹性带优化、速度空间互惠避障、交互式双层优化、Social MPC / MPPI，以及基于强化学习/基础模型的学习型与混合式架构。在工程系统中，这些路线并非互斥，往往需要优势互补。

## 4.1 Social Costmap 与 Social Elastic Band

最平滑的工程切入点是在现有 Costmap 中叠加个人空间与群体空间软代价，再交由局部规划器优化轨迹。该方法改造成本低、易于集成，但局限在于单纯修改静态/瞬时代价层，难以表达人机双向协商与主动通行意图。

Pérez 等人提出的 [Social Elastic Band with Prediction and Anticipation](https://www.google.com/search?q=https%3A%2F%2Fdoi.org%2F10.1007%2Fs12369-024-01135-z)（International Journal of Social Robotics，2024 年在线发表）依托 SNAPE 框架，在社会弹性带轨迹优化中区分人与普通障碍物，引入行人运动预测，并根据人与规划轨迹的接近程度自适应调节前进速度，为传统局部规划器的渐进式改造提供了清晰参考。

另一代表性开源基线是 Singamaneni 等人开发的 [CoHAN / HATEB](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fsphanit%2FCoHAN_Planner)（Cooperative Human-Aware Navigation / Human-Aware Timed Elastic Band）。该系统基于 ROS 导航栈构建，将人机协同通行建模为上下文自适应的多模式规划问题，非常适合作为传统 2D 导航框架升级时的对照基线。

## 4.2 Velocity Obstacle 与 ORCA

[ORCA（Optimal Reciprocal Collision Avoidance）](https://www.google.com/search?q=https%3A%2F%2Fgamma-web.iacs.umd.edu%2FORCA%2F) 在速度空间中构造线性半平面约束，假设相邻智能体共同分担避碰责任，并通过二次规划求解最接近期望速度的无碰速度：

$$
v_R^* = \arg\min_{v_R \in \mathcal{V}_{\text{feasible}}} \|v_R - v_{\text{pref}}\|^2.
$$

其中，可行速度集合 $\mathcal{V}_{\text{feasible}}$ 由所有 ORCA 半平面与机器人动力学约束的交集构成。经典 ORCA 的无碰性质高度依赖“互惠假设”与全向速度模型；而在真实场景中，行人未必配合避让，差分轮机器人也无法瞬时执行任意平面速度向量。因此，在工程上 ORCA 更适合作为交互运动模型或候选动作先验，而不宜直接充当真机的唯一安全防线。

## 4.3 SICNav：基于双层优化的交互式导航

Samavi 等人的 [SICNav: Safe and Interactive Crowd Navigation Using Model Predictive Control and Bilevel Optimization](https://www.google.com/search?q=https%3A%2F%2Farxiv.org%2Fabs%2F2310.10982)（IEEE T-RO 2024）与本文关注的“主动通行与人机双向影响”高度契合。

传统 MPC 通常将“轨迹预测”与“规划优化”单向串联，默认行人轨迹不受机器人未来决策影响。SICNav 则将行人的 ORCA 避碰行为嵌入机器人非线性 MPC 的下层约束，通过双层优化（Bilevel Optimization）联合求解机器人控制与人群响应，并利用 KKT 条件将其转化为单层非线性规划问题进行实时求解。其核心结构可抽象为：

$$
\begin{aligned}
\min_{U_R, Y_H} \quad & J_R(U_R, Y_H) \\
\mathrm{s.t.} \quad & X_{R,t+1} = f_R(X_{R,t}, u_t), \\
& Y_H \in \arg\min_{Y} J_H(Y; X_R), \\
& g_{\text{safe}}(X_R, Y_H) \geq 0.
\end{aligned}
$$

其中，上层优化机器人任务与安全目标，下层刻画行人在机器人候选轨迹影响下的响应行为（上式为双层思想的抽象表达，具体松弛与 KKT 推导参见原论文）。

后续工作 [SICNav-Diffusion](https://www.google.com/search?q=https%3A%2F%2Farxiv.org%2Fabs%2F2503.08858)（IEEE RA-L 2025）进一步引入扩散模型生成多模态人群轨迹先验，并结合双层 MPC 完成交互式联合优化。两项工作共享同一[开源代码库](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fsepsamavi%2Fsafe-interactive-crowdnav)（且最新版本已集成 Acados 求解器以支持实时运行），非常值得作为核心交互规划算法优先复现。

**该路线的核心启示在于：打破预测与规划的单向割裂，在优化层面显式建模“我动一步、人会如何响应”。** 其落地瓶颈则集中在非线性求解的实时性、人群响应模型的失配风险，以及高不确定性场景下的安全边界保障。

## 4.4 Social MPC / MPPI

对于已具备 MPC 或 MPPI 局部规划器的移动机器人，可将社会舒适度、预测碰撞风险与运动可理解性统一纳入滚动时域代价函数（以下为本文建议的统一代价形式）：

$$
\begin{aligned}
J(U_R) = \sum_{t=0}^{T-1} \Big( & w_g J_{\text{goal},t} + w_p J_{\text{path},t} \\
& + w_s J_{\text{social},t} + w_h J_{\text{risk},t} \\
& + w_m J_{\text{motion},t} + w_l J_{\text{legibility},t} \Big).
\end{aligned}
$$

| 代价项 | 核心作用 |
| --- | --- |
| Goal / Path Cost | 引导目标推进并保持与全局路径的一致性 |
| Social Cost | 约束动态个人空间、群体交互空间及场景规范 |
| Human Risk Cost | 惩罚未来人体占据概率与预测碰撞风险 |
| Motion Cost | 保证速度、加速度及加加速度（jerk）平滑 |
| Legibility Cost | 维持通行侧别稳定性，增强运动意图的可理解性 |

在 MPPI 框架下，可通过并行采样候选控制序列、滚动推演人机轨迹并加权更新最优控制。需要特别强调，**不可接受的物理碰撞风险必须从软代价中剥离**，交由独立的可行性检查、安全屏障或底盘安全过滤器兜底。

例如，可借助 Control Barrier Function（CBF）在控制层实施安全过滤：

$$
\mathcal{C} = \{x : h(x) \geq 0\}, \qquad \dot{h}(x, u) + \alpha(h(x)) \geq 0.
$$

但必须清醒认识到，CBF 的前向不变性严格依赖动力学模型精度、相对阶、状态估计误差及可行控制集合等前提，绝不能将“加入了 CBF 项”等同于系统绝对安全；真机部署仍需结合实测制动能力、传感器盲区覆盖及独立急停保护。

## 4.5 强化学习与模仿学习

| 方法 | 核心思路 | 主要参考价值 |
| --- | --- | --- |
| CADRL | 深度强化学习求解双人及多人人群避障 | 经典学习型社交导航基线 |
| SARL | 引入自注意力机制聚合多行人交互特征 | 多人密集动态环境交互决策 |
| SACSoN | 基于反事实扰动最小化，从真实数据学习无扰通行 | 真实人机交互数据与行为学习 |
| SoNIC | 融合自适应保形推断（ACI）与约束强化学习（CRL） | 预测不确定性量化与分布外安全泛化 |

其中，Hirose 等人的 [SACSoN: Scalable Autonomous Control for Social Navigation](https://www.google.com/search?q=https%3A%2F%2Farxiv.org%2Fabs%2F2306.01874)（IEEE RA-L 2024，ICRA 2024 展示）提出以“反事实扰动（Counterfactual Perturbation）”度量机器人对行人正常行为的干扰——即“如果机器人未侵入该空间，行人原本会如何行走”，并仅依托单目/全景 RGB 视觉训练最小化该扰动的控制策略。其配套构建的 HuRoN 数据集在 3 栋大学建筑的 5 类室内环境中采集了约 75 小时、58 km 的自主导航数据及超过 4,000 次真实人机交互，为无扰型社交策略研究提供了宝贵基准。

Yao 等人的 [SoNIC](https://www.google.com/search?q=https%3A%2F%2Fsonic-social-nav.github.io%2F) 则将自适应保形推断（Adaptive Conformal Inference, ACI）引入约束强化学习（CRL），利用动态校准的预测不确定性边界约束策略学习，并已在基于 ROS 2 的麦克纳姆轮真机上完成部署验证。这类学习方法在复杂交互与分布外（OOD）鲁棒性上颇具潜力，但面对感知失效与 Sim2Real 鸿沟时，依然离不开确定性的底层安全保护层。

## 4.6 Foundation Model 与学习—优化混合架构

Chen 等人在 CVPR 2026 Oral 发表的 [SocialNav: Training Human-Inspired Foundation Model for Socially-Aware Embodied Navigation](https://www.google.com/search?q=https%3A%2F%2Famap-eai.github.io%2FSocialNav%2F) 探索了具身导航基础模型路线。该工作设计了分层“Brain-Action”架构，将高层社会规范推理（含思维链解释与社会可通行区域预测）与底层轨迹生成打通，并提出流式强化学习框架 SAFE-GRPO 显式奖励社会合规行为。项目构建了包含约 700 万样本的 SocNav Dataset（由 Cognitive Activation Dataset 与涵盖网络视频、仿真及真机的 Expert Trajectories Pyramid 组成），在评测中相较 SOTA 基线取得了 +38% 成功率与 +46% 社会合规率提升。这类方法显著增强了机器人对语义级社会规范（如人行道、非侵入区域）的理解，但语义推理本身并不能替代近距离的动态博弈与高频安全控制。

另一条更贴近运动规划工程落地的混合路线，是 Mizuta 与 Leung 在 ICRA 2026 提出的 [Unified Generation-Refinement Planning](https://www.google.com/search?q=https%3A%2F%2Fcfm-mppi.github.io%2F)（CFM-MPPI）。该框架在学习生成与采样优化之间构建了**双向信息交换闭环**：一方面，由奖励引导的条件流匹配（Reward-guided Conditional Flow Matching, CFM）生成高质量、多模态的候选轨迹先验，克服 MPPI 易陷入局部最优的痛点；另一方面，经 MPPI 严格约束精细化后的最优轨迹会反向热启动（warm-start）下一拍的 CFM 生成，从而兼顾多模态探索、实时适应性与显式安全约束。

面向真实移动机器人系统，这类“**学习先验 + 传统优化 + 独立安全校验**”的混合范式极具工程吸引力：让学习模型擅长处理语义理解、社会规范与多模态行为先验，让优化控制器与安全护盾牢牢把控运动学可行性与物理安全底线。

# 5. 重点专题：窄道主动通行、低速试探与通行协商

## 5.1 为什么机器人会陷入通行死锁？

设想机器人与行人在狭窄走廊内迎面相遇：传统导航系统在行人步入障碍物膨胀区后即刻触发停车；待行人向一侧避让时，机器人重新规划；若双方恰好同时朝同一侧调整航向，便会陷入反复急停与左右摇摆。

从机理上看，这一现象实际上混杂了三类不同问题：

* **Freezing Robot Problem（冻结问题）**：规划器认为所有前进轨迹均存在碰撞风险，机器人长期停滞不前。
* **Reciprocal Dance / Oscillation（互惠振荡）**：人与机器人缺乏明确的侧别共识，同时反复切换避让方向。
* **Negotiation Deadlock（协商死锁）**：双方均不清楚对方是否打算先通行，陷入互相观望。

此外还需区分一种硬约束情形：若通道净宽本身不足以同时容纳机器人与行人的安全包络，则属于**物理几何不可通行**，绝不能试图通过下调社会代价或强行前探来“解决”。

## 5.2 I Need to Pass Through!（HRI 2024）

Fujioka、Liu 与 Kanda 在 HRI 2024 发表的 [I Need to Pass Through! Understandable Robot Behavior for Passing Interaction in Narrow Environment](https://www.google.com/search?q=https%3A%2F%2Fdoi.org%2F10.1145%2F3610977.3634951) 聚焦一个极具现实意义的问题：机器人如何通过可理解的运动社会线索，让狭窄通道中的行人领会其通行意图？

该研究并非单纯调优局部避障参数，而是实时观测行人对机器人的反应，在线估计行人对机器人通行意图的理解程度，并动态调整自身的运动表达策略。作者在真实商店环境中开展了现场实验，观察了 50 名顾客的交互行为：采用所提方法时，机器人获得通道通行机会的比例达到 **73.1%**；而采用“靠近后原地等待顾客主动让路”的基线策略时，该比例仅为 **16.7%**（注：该数值反映的是特定商店过道场景中的通行机会比例，不宜直接等同于通用导航成功率）。

该研究带来一个关键工程启示：**机器人的运动轨迹不仅是空间位移手段，更是人机之间的隐式通信通道（Implicit Communication）**。提前减速、果断偏向一侧以及保持轨迹曲率稳定，都能显著降低行人的理解成本，减少无谓试探。

## 5.3 Human-Inspired Route Selection（THRI 2026）

Liu、Satake 与 Kanda 于 2026 年 12 月 4 日在 ACM THRI 发表的 [Human-Inspired Route Selection for Efficient Social Robot Navigation in Narrow Spaces](https://www.google.com/search?q=https%3A%2F%2Fdoi.org%2F10.1145%2F3850155) 进一步将视角提升至高层路径决策：当捷径被行人阻挡时，机器人何时应该果断绕行，何时又可以礼貌地请求行人让路？

该研究借鉴人类在共享空间中的**成本平衡策略（Balance Strategy）**，综合权衡机器人绕行的额外代价与行人让路所需付出的努力，并将路径选择与请求话语的礼貌程度联合建模。作者在真实商店中通过两组现场实验采集了 30 名顾客数据以标定社会可接受参数，并在 28 名顾客参与的被试内对照实验中验证了该方法在通行时间效率上优于纯绕行（detour-only）与纯走捷径（shortcut-only）策略。

为便于工程抽象，可将其核心权衡逻辑简化表述为如下决策模型（以下为本文提炼的工程示意，并非直接转录原论文公式）：

$$
\Delta T_R = T_{\text{detour}} - T_{\text{shortcut}} - T_{\text{interaction}},
$$

$$
C_H = \sum_i w_i T_{\text{yield},i},
$$

其中，$\Delta T_R$ 表示选择捷径相较绕行预期节省的时间收益，$C_H$ 表示请求沿途行人让行所施加的综合社会负担。仅当预期收益显著高于社会成本且交互请求合理时，才触发协商通行；否则优先选择绕行或耐心等待。

**关键边界**：高层决策选中 Shortcut 仅意味着“发起一次礼貌协商”，绝不意味着当前已具备物理通行条件。机器人必须等到真实观测到满足独立安全检查的净空后，方可执行通过动作。

## 5.4 主动通行与低速试探的工程设计

综合上述研究，建议将窄道与密集场景下的高层交互决策收敛为五种清晰的行为模式：

| 行为模式 | 英文表述 | 适用触发条件 |
| --- | --- | --- |
| 直接通行 | Direct Passing | 已存在满足独立安全约束的稳定通行净空 |
| 主动让行 | Yielding | 行人享有优先权、通道过窄或预测冲突风险高 |
| 低速试探 | Low-speed Probing | 存在安全试探余量，行人意图不明且确有交互需求 |
| 通行协商 | Passage Negotiation | 几何路径受阻，经成本权衡后适合通过礼貌语音/提示请求配合 |
| 等待或绕行 | Waiting / Detour | 行人未配合、环境不确定性高或不具备安全通行条件 |

需要明确界定\*\*低速试探（Low-speed Probing）\*\*的工程红线：其本质是在确保严格无接触与充分制动余量的前提下，以受控微动表达通行意图并观测行人反馈，**绝非依靠机身向前挤压人群**。一旦观测到行人无让行意愿、出现退缩不适或可用净空收窄，必须立即中止试探并切换至等待或绕行。尤其在电梯门口、闸机及墙角等半封闭区域，严禁将行人逼向固定障碍物，防范夹挤风险。

<div class="mermaid" style="display: flex; justify-content: center; width: 90%; margin: 0 auto;">
graph TD
    classDef default fill:#fff,stroke:#333,stroke-width:1px,color:#000,rx:2,ry:2;
    A[检测人机通行冲突] --> B{当前是否存在安全通行轨迹?}
    B -- 是 --> C[选择稳定通行方向]
    B -- 否 --> D{是否适合请求通行?}
    D -- 否 --> E[礼让 / 等待 / 绕行]
    D -- 是 --> F[表达通行意图 / 礼貌提示]
    F --> G{是否有独立安全试探空间?}
    G -- 是 --> H[受限低速试探]
    G -- 否 --> I[原地等待并观测]
    H --> J{是否已确认安全净空?}
    I --> J
    J -- 是 --> C
    J -- 否 --> K{是否拒绝 / 超时 / 风险升高?}
    K -- 是 --> E
    K -- 否 --> I
    C --> L[轨迹优化与安全校验]
    L --> M[执行并持续监测]
    M -- 风险升高 --> E
</div>

*图 4. 面向窄道场景的主动通行与协商决策流程（本文设计）。*

在底层校验中，社会舒适度权重可随上下文动态放宽，但物理安全约束始终独立生效。以一维静态障碍前方可用净空 $d$ 为例，最基本的制动安全必要条件可表示为：

$$
d \geq v\tau + \frac{v^2}{2a_{\text{brake}}} + d_{\text{margin}}.
$$

其中，$\tau$ 为感知、规划与执行链路的综合延迟，$a_{\text{brake}}$ 为经真机标定的有效制动减速度，$d_{\text{margin}}$ 覆盖几何误差与定位/感知不确定性。需注意，该式仅用于直观说明静态直线工况下的最小纵向制动余量，不足以单独保证动态人群安全；真机系统还必须叠加行人潜在运动可达集、机器人扫掠体（Swept Volume）、侧向净空、盲区遮挡及防夹挤检查——**只要当前不存在经安全护盾校验的可行轨迹，就必须果断停车，而不能寄希望于行人会在最后时刻让开**。

# 6. 面向轮式具身机器人的工程架构

结合前述技术脉络与实际交付诉求，我更倾向于采用**分层混合式导航架构**，而非将所有社会行为堆砌进 Costmap，也不建议在现阶段直接依赖无底层安全护盾的单一端到端模型。

<div class="mermaid" style="display: flex; justify-content: center; width: 90%; margin: 0 auto;">
graph TD
    classDef default fill:#fff,stroke:#333,stroke-width:1px,color:#000,rx:2,ry:2;
    A[LiDAR / RGB / Depth / IMU] --> B[SLAM 与环境地图]
    A --> C[多模态社会感知]
    B --> D[全局规划与通行走廊]
    C --> E[Social World Model]
    E --> F[人体响应预测]
    D --> G[Social Decision Manager]
    F --> G
    G --> H[Social Motion Planner MPC / MPPI]
    E --> H
    H --> I[独立 Safety Shield]
    A --> I
    I --> J[底盘运动控制]
    J --> K[人机交互与环境反馈]
    K --> C
    G --> L[语音 / 意图提示]
    L --> K
</div>

*图 5. 面向具身移动机器人的社交式导航系统架构（本文设计）。*

| 系统模块 | 核心职责 | 关键输出 |
| --- | --- | --- |
| Social Perception | 人体检测、跨帧跟踪、朝向、注意力与群体识别 | Human State 集合 |
| Social World Model | 动态非对称个人空间、群体交互空间与场景语义 | Social Map |
| Interaction Prediction | 给定机器人候选动作下的多模态人体响应预测 | 多模态未来轨迹及权重 |
| Social Decision Manager | 路权评估、主动让行、低速试探、协商及死锁恢复 | Behavior Mode & 提示指令 |
| Social Motion Planner | 融合社会代价与运动学约束的轨迹优化与速度管理 | Candidate Trajectory |
| Safety Shield | 独立物理碰撞检查、预测风险校验与制动兜底 | Safe Control / Stop |
| Base Controller | 面向异构底盘的运动学/动力学底层跟踪控制 | 底盘执行指令 |

在多底盘平台适配方面，上层的社会感知与交互决策模块可保持高度统一，而局部轨迹优化与意图表达则需结合底盘运动学特性做针对性设计：

* **差分轮（Differential Drive）**：受非完整约束限制，主要通过提前航向偏转、轨迹曲率及纵向速度变化传递通行意图，重点攻克窄道迎面会车与左右振荡问题。
* **全向轮（Omnidirectional Drive）**：具备横向平动与斜向避让优势，但需显式约束侧向速度与加速度，避免无预兆横移造成行人误判。
* **四转四驱（Four-wheel Steering and Drive）**：可在机身姿态与运动方向之间灵活协调，但规划器必须计入舵轮转向响应延迟、速度连续性及真实可执行控制包络。

在研发推进顺序上，建议先以状态机实现可解释的高层交互决策，配合动态非对称社会空间建模与现有局部规划器改造完成第一阶段闭环；随后再逐步引入学习型人体响应预测与生成—优化混合规划。这一路线既能充分复用现有定位、建图与安全体系，也便于通过消融实验量化验证每个社会化模块的实际增益。

# 7. 数据集、Benchmark 与开源代码

## 7.1 数据集

| 数据集 | 核心构成与特点 | 推荐研究用途 |
| --- | --- | --- |
| [SCAND](https://www.google.com/search?q=https%3A%2F%2Farxiv.org%2Fabs%2F2203.15041)（RA-L 2022） | 8.7 小时、138 条遥操作轨迹（25 英里），涵盖 Spot（足式）与 Jackal（轮式），含 12 类社会交互标签 | 社会合规导航模仿学习、跨形态行为研究 |
| [HuRoN / SACSoN](https://www.google.com/search?q=https%3A%2F%2Farxiv.org%2Fabs%2F2306.01874)（RA-L 2024） | 75 小时、58 km 真实自主导航，含 4,000+ 次室内人机交互 | 无扰型社交策略与人体扰动建模 |
| [SiT Dataset](https://www.google.com/search?q=https%3A%2F%2Fspalaboratory.github.io%2FSiT%2F)（NeurIPS 2023） | 双 3D LiDAR、五路 360° 相机、双 IMU、RTK 及 2D/3D 框与 ID 标注，机器人在拥挤人流中动态采集 | 行人检测、3D 多目标跟踪与端到端轨迹预测 |
| [JRDB](https://www.google.com/search?q=https%3A%2F%2Fjrdb.erc.monash.edu%2F)（TPAMI 2023） | 机器人第一视角多模态人群感知数据及丰富的姿态/群体扩展标注 | 人体感知、朝向估计与 F-Formation 群体识别 |
| [SocNav Dataset](https://www.google.com/search?q=https%3A%2F%2Famap-eai.github.io%2FSocialNav%2F)（CVPR 2026） | 约 700 万样本，涵盖社会规范思维链推理与跨来源专家轨迹金字塔 | 具身导航 VLM / Foundation Model 训练 |

## 7.2 仿真与评测平台

| 平台 | 核心特点 | 项目入口 |
| --- | --- | --- |
| SocNavBench | 基于真实行人轨迹与场景重建的社交导航仿真评测框架 | [GitHub](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FCMU-TBD%2FSocNavBench) |
| Arena-Rosnav | 面向社交导航的 ROS / ROS 2 仿真训练、规划器集成与评测生态（已演进至 Arena 5.0） | [项目主页](https://www.google.com/search?q=https%3A%2F%2Farena-rosnav.org%2F) |
| PEDS（RA-L 2026） | 将行人行为模型设为独立控制变量（6 类驱动模型 × 20 场景），支持跨仿真器闭环对比 | [项目主页](https://www.google.com/search?q=https%3A%2F%2Fpedsral26.github.io%2F) |
| SocNav Benchmark | SocialNav 配套的高保真社会规范导航评测平台（基于 Isaac Sim 与 3DGS） | [项目主页](https://www.google.com/search?q=https%3A%2F%2Famap-eai.github.io%2FSocialNav%2F) |

其中，Nguyen 等人在 IEEE RA-L 2026 提出的 [PEDS](https://www.google.com/search?q=https%3A%2F%2Fpedsral26.github.io%2F) 尤其值得评测团队重视。该工作在同一批场景下系统切换 6 种行人行为驱动模型（SFM、HSFM、ORCA、Straight、NSP、SocialGAIL），发现**仅改变行人仿真模型即可导致同一机器人策略的成功率波动达 14 个百分点（密集人群中最高达 30 个百分点），并直接引发不同导航算法的排名反转**。这警示我们：绝不能仅凭单一 Social Force 或 ORCA 仿真器中的优异表现，就轻率断言某种社交导航策略具备普适优势。

## 7.3 推荐优先复现的算法

| 优先级 | 方法 | 推荐理由 | 代码或项目 |
| --- | --- | --- | --- |
| P0 | CoHAN / HATEB | 与经典 ROS 导航栈契合度高，适合作为传统 2D 社交导航改造基线 | [GitHub](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fsphanit%2FCoHAN_Planner) |
| P0 | SICNav / SICNav-Diffusion | 双层 MPC 显式建模人机双向交互，支持 Acados 实时求解，与主动通行高度相关 | [GitHub](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fsepsamavi%2Fsafe-interactive-crowdnav) |
| P1 | CFM-MPPI | 生成式流匹配先验 + MPPI 双向热启动优化，契合混合式规划演进方向 | [项目主页](https://www.google.com/search?q=https%3A%2F%2Fcfm-mppi.github.io%2F) |
| P1 | SACSoN | 基于真实交互数据学习最小化人体扰动，适合研究视觉无扰通行 | [GitHub](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FNHirose%2FSACSoN) |
| P1 | SoNIC | 自适应保形推断 + 约束强化学习，具备 ROS 2 真机部署参考 | [项目主页](https://www.google.com/search?q=https%3A%2F%2Fsonic-social-nav.github.io%2F) |
| P2 | SocialNav | 面向高层语义理解与社会可通行性的具身导航基础模型参考 | [项目主页](https://www.google.com/search?q=https%3A%2F%2Famap-eai.github.io%2FSocialNav%2F) |

以上为公开工程入口，并未在本文中实际安装或运行，平台兼容性、依赖和实时性能仍需单独测试。

# 8. 社交式导航评价体系

Francis 等人在 ACM THRI 2025 发表的社区共识指南 [Principles and Guidelines for Evaluating Social Robot Navigation Algorithms](https://www.google.com/search?q=https%3A%2F%2Fdoi.org%2F10.1145%2F3700599) 中，提出了社交机器人导航的八项核心评测原则：**安全性（Safety）、舒适度（Comfort）、可理解性（Legibility）、礼貌性（Politeness）、社会能力（Social Competency）、智能体理解（Agent Understanding）、主动性（Proactivity）与情境适宜性（Contextual Appropriateness）**。

传统导航常用的成功率、路径长度与到达耗时依然不可或缺，但已不足以完整刻画人机交互质量。面向工程验证，建议建立六维综合评价指标体系：

| 评价维度 | 指标举例 |
| --- | --- |
| 物理安全 | 碰撞率、最小人体净空、碰撞时间（TTC）、独立安全护盾触发次数 |
| 导航效率 | Success Rate、SPL、平均通行耗时、异常停滞时长 |
| 社会舒适度 | Personal Space Violation 频次、主观舒适度评分、行人被迫额外绕行距离 |
| 运动自然性 | 线/角加速度、jerk、左右避让方向切换次数、急停次数 |
| 交互能力 | 通行协商成功率、死锁解除率、行人拒绝后的合规退出率 |
| 用户体验 | 机器人运动意图识别准确率、主观信任度、烦扰程度 |

尤其针对**主动通行与低速试探**能力，切忌将“行人让路比例”作为单一优化指标，而应与“对行人造成的额外扰动”“行人未配合时是否及时放弃请求”以及“是否出现压迫性逼近”联合考核。

在测试矩阵设计上，建议覆盖八类高频典型场景：**窄道迎面会车、走廊静止行人阻挡、横向交叉穿越、同向低速超越、交谈群体阻挡、密集双向人流、电梯口进出交互，以及持续不配合行人**。实验应遵循严格消融路径——从基础局部规划起步，依次叠加社会代价、交互预测、高层协商决策与完整社会化规划，从而客观量化各模块的真实工程收益。

# 9. 总结与思考

纵观近年的技术演进，机器人社交式导航正从早期的静态个人空间避让，加速走向集**社会感知、人机双向预测、交互式决策与安全运动控制**于一体的闭环系统。

立足具身导航算法研发，以下四个方向最值得持续投入：

1. **Adaptive Proxemics（情境自适应个人空间）**：融合人体朝向、运动状态、机器人形态与环境宽度，构建动态非对称社会空间，并与物理碰撞硬约束严格解耦。
2. **Action-conditioned Human Prediction（动作条件化人体响应预测）**：从“被动预测行人轨迹”转向“预测行人在机器人候选动作下的多模态响应”，从根源上缓解冻结与振荡问题。
3. **Proactive Passing and Reciprocal Negotiation（主动通行与互惠协商）**：基于双方通行成本权衡与实时交互反馈，在直接通行、主动礼让、低速试探、礼貌协商与果断绕行间形成可解释的闭环切换。
4. **Social MPC / MPPI with Safety Constraints（带安全护盾的社会化规划）**：借助生成先验与采样/非线性优化的混合框架，将社会规范、交互预测与底盘运动学统一至局部规划，并由独立 Safety Shield 守住物理安全底线。

其中，**窄道主动通行与人机双向协商**是最贴近商业场景痛点的突破口。无论是在酒店走廊配送、银行大厅导览还是电梯口穿梭，机器人既不能因过度保守而频繁“卡死”，也不能为追求效率而压迫行人。唯有通过清晰可预期的运动意图表达、克制礼貌的交互决策与确定性的实时安全控制，才能真正在人机共享空间中建立自然、可信的协同通行体验。

下一步的工程实践，可围绕“动作条件化响应预测 + 状态机协商管理 + Social MPPI / MPC 局部规划”开展原型搭建，并在多类轮式底盘与真实人流场景中推进闭环验证。

# 参考文献与项目链接

 1. Singamaneni et al., [A Survey on Socially Aware Robot Navigation: Taxonomy and Future Challenges](https://www.google.com/search?q=https%3A%2F%2Fdoi.org%2F10.1177%2F02783649241230562), *IJRR*, 2024.
 2. Karwowski et al., [Bridging Requirements, Planning, and Evaluation: A Review of Social Robot Navigation](https://www.google.com/search?q=https%3A%2F%2Fdoi.org%2F10.3390%2Fs24092794), *Sensors*, 24(9):2794, 2024.
 3. Nahum, Edan, and Oron-Gilad, [Advancing a Taxonomy of Proxemics for Socially Aware Robot Navigation](https://www.google.com/search?q=https%3A%2F%2Fpmc.ncbi.nlm.nih.gov%2Farticles%2FPMC13248410%2F), *Frontiers in Robotics and AI*, 2026.
 4. Helbing and Molnár, [Social Force Model for Pedestrian Dynamics](https://www.google.com/search?q=https%3A%2F%2Fdoi.org%2F10.1103%2FPhysRevE.51.4282), *Physical Review E*, 51(5):4282, 1995.
 5. Trautman and Krause, [Unfreezing the Robot: Navigation in Dense, Interacting Crowds](https://www.google.com/search?q=https%3A%2F%2Fdoi.org%2F10.1109%2FIROS.2010.5654369), *IEEE/RSJ IROS*, 2010.
 6. Trautman et al., [Robot Navigation in Dense Human Crowds: Statistical Models and Experimental Studies of Human–Robot Cooperation](https://www.google.com/search?q=https%3A%2F%2Fdoi.org%2F10.1177%2F0278364914557874), *IJRR*, 2015.
 7. Pérez et al., [Social Elastic Band with Prediction and Anticipation: Enhancing Real-Time Path Trajectory Optimization for Socially Aware Robot Navigation](https://www.google.com/search?q=https%3A%2F%2Fdoi.org%2F10.1007%2Fs12369-024-01135-z), *International Journal of Social Robotics*, online 2024 (Vol. 17, 2025).
 8. Singamaneni et al., [CoHAN: Cooperative Human-Aware Navigation](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fsphanit%2FCoHAN_Planner), open-source project (related IROS 2021 paper: *Human-Aware Navigation Planner for Diverse Human-Robot Contexts*).
 9. van den Berg et al., [Optimal Reciprocal Collision Avoidance (ORCA)](https://www.google.com/search?q=https%3A%2F%2Fgamma-web.iacs.umd.edu%2FORCA%2F), project page.
10. Samavi et al., [SICNav: Safe and Interactive Crowd Navigation Using Model Predictive Control and Bilevel Optimization](https://www.google.com/search?q=https%3A%2F%2Farxiv.org%2Fabs%2F2310.10982), *IEEE T-RO*, 2024 ([GitHub](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fsepsamavi%2Fsafe-interactive-crowdnav)).
11. Samavi et al., [SICNav-Diffusion: Safe and Interactive Crowd Navigation with Diffusion Trajectory Predictions](https://www.google.com/search?q=https%3A%2F%2Farxiv.org%2Fabs%2F2503.08858), *IEEE RA-L*, 2025 ([GitHub](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fsepsamavi%2Fsafe-interactive-crowdnav)).
12. Hirose et al., [SACSoN: Scalable Autonomous Control for Social Navigation](https://www.google.com/search?q=https%3A%2F%2Farxiv.org%2Fabs%2F2306.01874), *IEEE RA-L*, 2024 ([GitHub](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FNHirose%2FSACSoN)).
13. Yao et al., [SoNIC: Safe Social Navigation with Adaptive Conformal Inference and Constrained Reinforcement Learning](https://www.google.com/search?q=https%3A%2F%2Fsonic-social-nav.github.io%2F), arXiv:2407.17460 & project page, 2024.
14. Chen et al., [SocialNav: Training Human-Inspired Foundation Model for Socially-Aware Embodied Navigation](https://www.google.com/search?q=https%3A%2F%2Famap-eai.github.io%2FSocialNav%2F), *CVPR* (Oral), 2026.
15. Mizuta and Leung, [Unified Generation-Refinement Planning: Bridging Guided Flow Matching and Sampling-Based MPC for Social Navigation](https://www.google.com/search?q=https%3A%2F%2Fcfm-mppi.github.io%2F), *IEEE ICRA*, 2026.
16. Fujioka, Liu, and Kanda, [I Need to Pass Through! Understandable Robot Behavior for Passing Interaction in Narrow Environment](https://www.google.com/search?q=https%3A%2F%2Fdoi.org%2F10.1145%2F3610977.3634951), *ACM/IEEE HRI*, pp. 213–221, 2024.
17. Liu, Satake, and Kanda, [Human-Inspired Route Selection for Efficient Social Robot Navigation in Narrow Spaces](https://www.google.com/search?q=https%3A%2F%2Fdoi.org%2F10.1145%2F3850155), *ACM THRI*, 2026.
18. Karnan et al., [Socially Compliant Navigation Dataset (SCAND): A Large-Scale Dataset of Demonstrations for Social Navigation](https://www.google.com/search?q=https%3A%2F%2Farxiv.org%2Fabs%2F2203.15041), *IEEE RA-L*, 2022.
19. Bae et al., [SiT Dataset: Socially Interactive Pedestrian Trajectory Dataset for Social Navigation Robots](https://www.google.com/search?q=https%3A%2F%2Fspalaboratory.github.io%2FSiT%2F), *NeurIPS* (Datasets and Benchmarks Track), 2023.
20. Martín-Martín et al., [JRDB: A Dataset and Benchmark of Egocentric Robot Visual Perception of Humans in Built Environments](https://www.google.com/search?q=https%3A%2F%2Fjrdb.erc.monash.edu%2F), *IEEE TPAMI*, 2023 (online 2021).
21. Biswas et al., [SocNavBench: A Grounded Simulation Testing Framework for Evaluating Social Navigation](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FCMU-TBD%2FSocNavBench), *ACM THRI*, 2022 (GitHub repo).
22. Arena-Rosnav, [Arena-Rosnav Social Navigation Simulation & Benchmarking Platform](https://www.google.com/search?q=https%3A%2F%2Farena-rosnav.org%2F), project page.
23. Nguyen et al., [PEDS: Closed-Loop Benchmarking of Social Navigation across Pedestrian Behavior Models](https://www.google.com/search?q=https%3A%2F%2Fpedsral26.github.io%2F), *IEEE RA-L*, 2026.
24. Francis et al., [Principles and Guidelines for Evaluating Social Robot Navigation Algorithms](https://www.google.com/search?q=https%3A%2F%2Fdoi.org%2F10.1145%2F3700599), *ACM THRI*, Vol. 14, No. 2, Article 34, 2025.