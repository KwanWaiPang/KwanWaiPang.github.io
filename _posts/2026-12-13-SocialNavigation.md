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

> **NOTE：**
> 版本：v1.0 
> > Created by ChatGPT 6.2


# 引言

近年来，随着服务机器人与具身智能机器人逐渐进入酒店、商场、银行及办公楼等人类活动空间，移动机器人导航所面临的问题已经不再局限于定位、路径规划与动态避障。

实际应用中有一些很有意思的现象：在较为狭窄的走廊中，配送机器人遇到迎面行人时，通常会先减速、调整运动方向，在确认通行间隙后恢复行驶速度；在电梯入口或人群阻挡通道的情况下，有些机器人还会通过语音或低速运动表达通行意图，等待行人让出空间。相比之下，传统导航系统容易在这些场景中反复停车、左右振荡，甚至因无法找到满足障碍物膨胀距离的路径而陷入死锁。

这背后涉及一个重要的研究方向：**机器人社交式导航（Social Navigation / Socially Aware Robot Navigation）**。

传统导航更多关注如何避免人与机器人的运动轨迹发生碰撞，而社交式导航进一步考虑人的行为、意图、个人空间、社会规范以及人机之间的相互影响。其目标不是单纯让机器人变得更加保守或礼貌，而是让机器人能够在共享空间内安全、自然且高效地完成通行任务。

本文主要从移动机器人感知导航算法的角度展开调研，重点关注窄道通行、密集人群、主动让行、低速试探与交互式轨迹规划。文献以 2020—2026 年的代表性工作为主，同时回顾若干经典方法。本文属于面向研发的专题调研，并非按照系统综述协议进行的穷尽式文献统计；其中的工程架构、统一数学表达和策略设计是基于文献的归纳与进一步思考，尚不代表已经完成真机验证。

# 1. 什么是机器人社交式导航？

## 1.1 从传统导航到社交式导航

传统移动机器人导航一般包括 SLAM、全局路径规划、局部规划、动态避障与底盘运动控制。即使引入行人跟踪与轨迹预测，很多系统仍然将行人视为具有速度和尺寸的动态障碍物。

但人并不是按照预设轨迹运行的障碍物。人能够观察机器人、理解其运动意图，并据此调整自己的行为。因此，人与机器人之间存在双向的运动交互。

| 技术层次 | 主要关注的问题 | 典型能力 |
| --- | --- | --- |
| Geometric Navigation | 环境是否具有几何可通行空间？ | 建图定位、路径规划、静态避障 |
| Dynamic Obstacle Avoidance | 未来是否存在碰撞风险？ | 动态目标跟踪、运动预测、实时避障 |
| Socially Aware Navigation | 机器人的行为是否符合社会规范？ | 个人空间、群体空间、运动自然性 |
| Interactive Social Navigation | 如何与人协同解决通行冲突？ | 意图表达、主动让行、协商通行、双向预测 |

 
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

这里的层次划分用于说明算法能力的演进，并不是学术界统一的术语分级。Human-Aware Navigation、Socially Aware Navigation、Socially Compliant Navigation 等术语在不同论文中存在一定重叠。

## 1.2 社交式导航的研究体系

Singamaneni 等人在 IJRR 2024 发表了综述 [A Survey on Socially Aware Robot Navigation: Taxonomy and Future Challenges][r1]，从机器人类型、规划与决策、情境感知与评估、评价方法及工具四个维度梳理该领域。另一篇综述 [Bridging Requirements, Planning, and Evaluation][r2] 则从需求出发，将人类物理安全、感知安全、运动自然性和社会规范遵循作为主要研究维度。

从具身导航算法角度，可以将研究问题进一步归纳为以下五个相互关联的模块：

- **Social Perception**：理解人的位置、速度、朝向、行为以及群体关系。
- **Social Spatial Modeling**：建立动态个人空间、群体空间及社会可通行性模型。
- **Interaction-aware Prediction**：预测人的未来运动及其对机器人动作的响应。
- **Social Decision Making**：选择主动通行、礼让、等待、协商或绕行等行为。
- **Social Motion Planning and Control**：生成符合运动学、安全约束及社会规范的运动轨迹。

其中，物理安全与社会舒适度需要区别对待。机器人没有发生碰撞，并不意味着人一定感到安全；同时，也不能因为社会舒适距离在狭窄空间内难以满足，就取消必要的物理安全约束。

# 2. 社会感知与社会空间建模

## 2.1 Social Perception：从障碍物到 Human State

对于传统动态避障，行人的位置、速度及障碍物尺寸通常是最重要的输入。社交式导航则需要更丰富的人体状态表达，例如：

$$
\mathcal H_i=\{p_i,v_i,\theta_i,\Sigma_i,z_i,g_i\}
$$

其中，$p_i$、$v_i$ 和 $\theta_i$ 分别表示位置、速度及人体朝向；$\Sigma_i$ 表示状态估计的不确定性；$z_i$ 表示行为状态或意图的概率分布；$g_i$ 表示可能的群体归属。

| 感知信息 | 实现方式 | 导航中的作用 |
| --- | --- | --- |
| 人体位置与速度 | LiDAR / RGB-D 检测、MOT、Kalman Filter | 碰撞预测与运动跟踪 |
| 身体朝向 | 视觉姿态估计、3D 人体方向估计 | 非对称个人空间、通行方向判断 |
| 运动意图 | 历史轨迹、减速与侧移特征 | 判断潜在让行或横穿行为 |
| 注意力线索 | 头部朝向、视线估计 | 辅助判断人是否注意到机器人 |
| 群体关系 | 相对位置、人体朝向、时序关联 | 避免不必要地穿越交谈群体 |

工程上建议首先实现稳定的人体检测、跟踪与速度估计，再逐步引入视觉朝向及群体识别。需要注意，头部朝向不等同于真实注意力，减速也不必然表示愿意让行。这些信息应该作为带有置信度的行为线索，而非确定性结论。

## 2.2 Proxemics：个人空间建模

Proxemics（空间关系学）关注人与人之间的空间距离及其社会意义。Edward T. Hall 在《The Hidden Dimension》（1966）中讨论了不同的交往距离，后续机器人导航研究将这类概念引入 Human-Robot Interaction。

最简单的方法是围绕人体建立同心圆形代价；更合理的方式是考虑人的朝向与运动状态，建立动态、非对称的个人空间。2026 年的综述 [Advancing a Taxonomy of Proxemics for Socially Aware Robot Navigation][r3] 进一步从 Human、Robot、Environment 与 Context 四个维度归纳影响个人空间的因素。

一种适合局部规划器的建模方式是非对称高斯社会代价（Anisotropic Gaussian Social Cost）。设机器人位置为 $p_r$，将其转换到第 $i$ 个人体的局部坐标系：

$$
q_i=R(-\theta_i)(p_r-p_i)=[x_i,y_i]^T.
$$

构建个人空间代价：

$$
C_i(q_i)=A_i\exp\left[-\frac{1}{2}\left(\frac{x_i^2}{\sigma_{x,i}^2}+\frac{y_i^2}{\sigma_{y,i}^2}\right)\right],
$$

其中，前后方向可以使用不同尺度：

$$
\sigma_{x,i}=\begin{cases}
\sigma_{front,i}, & x_i\geq 0,\\
\sigma_{rear,i}, & x_i<0.
\end{cases}
$$

多个行人的社会代价可使用求和、最大值或其他有界聚合方式：

$$
C_{social}(p_r)=\sum_i w_i C_i(q_i).
$$

高斯尺度及权重可依据行人速度、朝向可信度、机器人形态与场景进行调整。该公式是本文给出的通用建模示例，不是特定论文的唯一实现。

需要特别注意，社会代价地图与物理碰撞地图应当分离。前者主要用于轨迹偏好及舒适度优化，后者必须考虑机器人真实 footprint、人体轮廓、感知误差与制动能力。不能为了通过窄道而缩小人体实体占据区域。

## 2.3 Social Force Model：社会力模型

Helbing 与 Molnár 在 1995 年提出 [Social Force Model][r4]，使用物理启发式模型描述行人运动。其简化形式为：

$$
\dot v_i=\frac{v_i^{des}-v_i}{\tau_i}+\sum_{j\ne i}f_{ij}+\sum_w f_{iw},
$$

其中，第一项描述行人向期望速度收敛的趋势，其余项分别描述其他行人与墙体对其运动的影响。典型的排斥项可以表示为：

$$
f_{ij}=A_i\exp\left(\frac{r_{ij}-d_{ij}}{B_i}\right)n_{ij}.
$$

社会力模型可以用于人群仿真、短期运动预测及局部规划代价构建。其优点是计算开销较低，缺点是较难单独解释复杂的通行协商、注意力及社会关系，同时其参数需要针对场景校准。

## 2.4 F-Formation：群体社会空间

当多个人面对面交谈时，人与人之间虽然可能存在几何上的通行空间，但该区域属于群体交互的一部分。F-Formation 可以通过人的相对位置和身体朝向描述群体构型及共同交往空间（O-space）。

因此，社会地图除了人体个人空间，还应包含群体交往区域。对于银行大厅、酒店大堂等场景，机器人应优先从交谈群体外侧绕行，而不是简单选择两个人之间最短的几何路径。

 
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
 

*图 2. 社会感知及社会空间建模流程（本文设计）。*

# 3. 行人运动预测与人机双向交互

## 3.1 从 Trajectory Prediction 到 Interaction-aware Prediction

常见行人轨迹预测算法包括 Constant Velocity / Kalman Filter、Social-LSTM、Social-GAN、Trajectron++ 以及基于 Transformer、Diffusion 的多模态预测方法。它们可以建模行人之间的交互和未来轨迹的不确定性。

若预测过程不考虑机器人未来动作，则可以写为：

$$
P(Y_H\mid H_t,M),
$$

其中，$H_t$ 表示历史观测，$M$ 表示地图，$Y_H$ 表示行人未来轨迹集合。

但在迎面会车、窄道通行或交叉穿越时，人的运动也会受到机器人行为的影响。更值得研究的是 Action-conditioned Human Prediction：

$$
P(Y_H\mid H_t,M,U_R),
$$

即将机器人候选控制序列 $U_R$ 作为条件，预测人可能产生的响应。机器人停下、向左侧避让或继续低速前进，对应的行人响应分布可能完全不同。

Trautman 等人在 [Unfreezing the Robot（IROS 2010）][r5] 及其 [IJRR 2015 扩展工作][r6] 中讨论了经典的 Freezing Robot Problem：当规划器认为所有前进路径都存在风险时，机器人可能在密集人群中停滞。作者使用 Interacting Gaussian Processes（IGP）建模人与机器人轨迹之间的相互依赖，为交互式导航提供了重要的早期研究基础。

## 3.2 合作意图与多模态预测

对于窄道通行，可将人的未来行为抽象为继续行走、减速、侧移让行、停留及未知等模式，并根据观测更新模式概率。一个简单的混合分布模型为：

$$
P(Y_H\mid H_t,M,U_R)=\sum_{k=1}^{K}\pi_k P_k(Y_H\mid H_t,M,U_R),
\qquad \sum_k\pi_k=1.
$$

工程上可以先采用常速度预测与规则生成的多个响应假设，再通过真实人机交互数据学习概率权重及更复杂的轨迹分布。规划器应同时考虑不合作与不确定模式，而不能直接假定人一定会为机器人让路。

 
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

现有社交式导航算法大体可以按照社会代价建模、速度空间避障、轨迹优化、交互式联合优化、学习型策略等路线进行理解。各类方法并不互斥，在实际系统中通常需要组合使用。

## 4.1 Social Costmap 与 Social Elastic Band

最直接的实现方式是在传统 Costmap 上增加人体个人空间及群体空间代价，并由局部规划器优化轨迹。其优势是容易集成到现有导航框架，缺点是单纯修改代价地图无法充分表达主动通行和双向协商。

Pérez 等人的 [Social Elastic Band with Prediction and Anticipation][r7]（2024 年在线发表）基于 SNAPE 框架，在社会弹性带轨迹优化中引入人体运动预测，并依据人与规划轨迹之间的关系调节前进速度。该工作结合了社会空间、轨迹优化与速度管理，具有较明确的传统导航改造价值。

此外，[CoHAN / HATEB][r8]（Cooperative Human-Aware Navigation / Human-Aware Timed Elastic Band）将人机共同通行建模为协作活动，提供基于 ROS 导航栈的开源实现，适合作为传统 2D 导航系统的对比基线。

## 4.2 Velocity Obstacle 与 ORCA

[ORCA（Optimal Reciprocal Collision Avoidance）][r9] 在速度空间中描述潜在碰撞风险，并假设两个智能体共同承担避碰责任。在理想模型下，可通过约束优化获得接近期望速度的安全速度：

$$
v_R^*=\arg\min_{v_R\in\mathcal V_{feasible}}\|v_R-v_{pref}\|^2.
$$

这里的可行速度集合由多个 ORCA 半平面及机器人运动能力共同决定。经典 ORCA 的安全性质依赖其模型假设；真实行人不一定遵循互惠规则，差分轮机器人也不能执行任意平面速度。因此，ORCA 更适合作为交互运动模型或候选速度生成器，而不能直接取代真实机器人的独立安全机制。

## 4.3 SICNav：基于双层优化的交互式导航

[SICNav: Safe and Interactive Crowd Navigation Using Model Predictive Control and Bilevel Optimization][r10]（T-RO 2024）与本文关注的主动通行高度相关。

传统 MPC 往往先预测人体轨迹，再将其作为已知动态障碍物进行避障优化。SICNav 则将人类的 ORCA 行为模型嵌入机器人 MPC，使人的预测轨迹能够随机器人候选轨迹改变。其基本思想可以抽象为：

$$
\begin{aligned}
\min_{U_R,Y_H}\quad &J_R(U_R,Y_H)\\
\mathrm{s.t.}\quad &X_{R,t+1}=f_R(X_{R,t},u_t),\\
&Y_H\in\arg\min_Y J_H(Y;X_R),\\
&g_{safe}(X_R,Y_H)\geq0.
\end{aligned}
$$

上层负责机器人规划，下层描述人在候选机器人动作下的预测行为。上述公式是对双层优化思想的概括，实际求解形式以原论文为准。

后续 [SICNav-Diffusion][r11]（RA-L 2025）进一步引入扩散模型产生多模态人群运动预测，并结合双层 MPC 对预测和机器人规划进行联合优化。两项工作共享[开源代码][r12]，值得优先开展算法复现。

**这一类方法的重要意义在于：规划与预测不再是单向串联关系，而是通过优化显式考虑人机运动的相互影响。** 其局限则在于计算开销、人体响应模型准确性及不确定条件下的安全验证。

## 4.4 Social MPC / MPPI

对于已有 MPC 或 MPPI 的机器人，可以在局部轨迹优化中引入社会舒适度、预测风险及运动可理解性。以下为本文建议的统一代价表达：

$$
\begin{aligned}
J(U_R)=\sum_{t=0}^{T-1}\big(&w_g J_{goal,t}+w_p J_{path,t}\\
&+w_s J_{social,t}+w_h J_{risk,t}\\
&+w_m J_{motion,t}+w_l J_{legibility,t}\big).
\end{aligned}
$$

| 代价项 | 作用 |
| --- | --- |
| Goal / Path Cost | 目标推进及全局路径一致性 |
| Social Cost | 动态个人空间、群体空间及场景规范 |
| Human Risk Cost | 未来占据概率及预测碰撞风险 |
| Motion Cost | 速度、加速度及 jerk 平滑性 |
| Legibility Cost | 通行方向稳定性与运动意图可理解性 |

对于 MPPI，可以基于候选控制序列滚动预测未来轨迹，再依据上述代价进行采样加权优化。这里特别需要将不可接受的物理碰撞风险从普通软代价中独立出来，通过可行性检查、安全屏障或控制过滤器处理。

例如，可将 Control Barrier Function（CBF）用于满足特定安全集合的控制过滤：

$$
\mathcal C=\{x:h(x)\geq0\},\qquad \dot h(x,u)+\alpha(h(x))\geq0.
$$

但 CBF 的安全结论依赖系统模型、相对阶、状态误差、可行控制集合等条件，不能仅凭引入一个 CBF 代价项就认为系统安全。实际系统仍需考虑制动能力、传感器覆盖及独立保护机制。

## 4.5 强化学习与模仿学习

| 方法 | 核心思路 | 主要价值 |
| --- | --- | --- |
| CADRL | 深度强化学习学习人群避障策略 | 经典学习型导航基线 |
| SARL | 使用注意力聚合周围行人的交互信息 | 多人动态环境决策 |
| SACSoN | 基于真实人机交互数据学习减少人类行为扰动 | 社会化行为学习 |
| SoNIC | 自适应保形推断与约束强化学习 | 预测不确定性及安全策略学习 |

其中，[SACSoN: Scalable Autonomous Control for Social Navigation][r13]（RA-L 2024）提出利用反事实思想减少机器人对行人正常行为的干扰。其 HuRoN 数据包含约 75 小时、58 km 的自主导航记录及超过 4000 次人机交互，适合研究真实环境中的行为学习。

[SoNIC][r14] 则将 Adaptive Conformal Inference（ACI）与 Constrained Reinforcement Learning（CRL）相结合，以预测不确定性辅助约束策略学习。这类方法具有较强的研究潜力，但在感知失效、分布外行为及仿真到真实环境迁移等情况下，仍需要确定性的安全保护层。

## 4.6 Foundation Model 与学习—优化混合架构

[SocialNav: Training Human-Inspired Foundation Model for Socially-Aware Embodied Navigation][r15]（CVPR 2026 Oral）将视觉语义理解与动作生成结合，通过 Brain-Action 分层机制学习社会规范及社会可通行区域，并使用 SAFE-GRPO 进一步优化社会规范遵循。项目构建了约 700 万样本的 SocNav Dataset。

该方向使机器人有机会理解传统几何地图无法表达的场景约束，例如人行区域、社会通行规范及语义上的可通行性。但语义理解能力并不等同于近距离人机协商能力，仍需结合人体动态预测与实时安全控制。

另一个更接近传统运动规划的方向是 Mizuta 与 Leung 的 [Unified Generation-Refinement Planning][r16]（ICRA 2026）。该工作将 Conditional Flow Matching（CFM）与 MPPI 相结合，利用生成模型提出候选控制序列，再通过采样式 MPC 进行约束优化与轨迹精细化。

对于实际具身导航系统，这类分层或混合方案值得关注：学习模型负责提供语义理解、行为先验或候选轨迹，传统规划器负责运动学约束、实时控制和安全校验。

# 5. 重点专题：窄道主动通行、低速试探与通行协商

## 5.1 为什么机器人会陷入通行死锁？

假设机器人与行人在窄走廊内迎面相遇。传统导航系统可能在行人进入障碍物膨胀区域后立即停车；当行人向一侧移动时，机器人重新规划；若双方再次同时调整方向，可能产生反复振荡。

这里实际存在三类不同的问题：

- **Freezing Robot Problem**：预测中没有可行前进轨迹，机器人长期停车。
- **Reciprocal Dance / Oscillation**：人与机器人同时反复改变避让方向。
- **Negotiation Deadlock**：双方的通行意图不清楚，相互等待或无法达成协作。

此外，如果通道本身不存在满足机器人及人体安全净空的空间，则属于真实的几何不可通行问题，不能通过减小社会代价或调整策略来消除。

## 5.2 I Need to Pass Through!（HRI 2024）

Fujioka、Liu 与 Kanda 的 [I Need to Pass Through! Understandable Robot Behavior for Passing Interaction in Narrow Environment][r17] 研究机器人如何利用运动社会线索，让狭窄环境中的行人理解其通行意图。

该工作不是简单提高局部规划器的避障能力，而是根据人对机器人的反应，估计其对机器人通行意图的理解程度，再选择相应的运动行为。

作者在真实商店开展实验，观察了 50 名顾客的行为。采用所提出的方法时，机器人获得通行机会的比例为 73.1%，相比之下，移动后等待顾客主动让路的策略为 16.7%。该指标为论文场景中的通行机会比例，不应直接解释为普适导航成功率。

其主要启示是：机器人运动既是到达目标的手段，也是人机之间的隐式通信方式（Implicit Communication）。速度变化、运动方向及稳定的绕行轨迹均可能帮助人理解机器人准备采取什么行动。

## 5.3 Human-Inspired Route Selection（THRI 2026）

Liu、Satake 与 Kanda 的 [Human-Inspired Route Selection for Efficient Social Robot Navigation in Narrow Spaces][r18]（2026 年 12 月 4 日发表）进一步研究了一个高层决策问题：机器人什么时候应该选择绕行，什么时候可以礼貌地请求人让出通道？

该工作借鉴人类在共享空间中的成本平衡策略（Balance Strategy），综合考虑机器人绕行的额外成本，以及请求他人让行所增加的负担，并将路径选择与交互话语策略结合。

为了便于工程理解，可以将其核心思想抽象为如下决策模型（以下为本文简化表达，并非直接转录论文公式）：

$$
\Delta T_R=T_{detour}-T_{shortcut}-T_{interaction},
$$

$$
C_H=\sum_i w_i T_{yield,i},
$$

其中，$\Delta T_R$ 表示选择捷径相对于绕行可能节省的时间，$C_H$ 表示请求让行给人带来的额外负担。只有当预期收益大于社会成本且请求合理时，才考虑协商通行；否则优先绕行或等待。

这里的关键是：Shortcut 只是一个待协商的高层路径候选，并不表示当前已经存在安全通行空间。真正执行通过动作必须等到观察到可用净空，并通过独立安全检查。

## 5.4 主动通行与低速试探的工程设计

结合上述研究，可以将通行策略组织为以下几种行为模式：

| 行为 | 英文 | 适用条件 |
| --- | --- | --- |
| 直接通行 | Direct Passing | 已存在满足安全约束的稳定通行间隙 |
| 主动让行 | Yielding | 行人优先、空间不足或预测冲突较大 |
| 低速试探 | Low-speed Probing | 存在独立安全净空，意图尚不明确且有合理交互需求 |
| 通行协商 | Passage Negotiation | 几何路径受阻，可通过礼貌提示请求配合 |
| 等待或绕行 | Waiting / Detour | 人未让行、环境不确定或不具备安全通行条件 |

所谓低速试探，是通过受限的无接触运动表达意图并观测反馈，而不是靠机器人实体挤压人群。若人不配合、出现不适或安全空间缩小，应停止试探并退出协商。特别是在电梯门口及拥挤封闭空间中，需要避免将人逼向墙壁、门框等固定结构。

 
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

在局部规划中，社会舒适度可随上下文调整，但实际物理安全约束始终独立生效。作为简化的一维制动距离示意，若机器人静止障碍前方的可用净空为 $d$，可使用如下必要检查：

$$
d\geq v\tau+\frac{v^2}{2a_{brake}}+d_{margin}.
$$

其中 $\tau$ 为感知、计算及执行延迟，$a_{brake}$ 为可验证的有效制动减速度，$d_{margin}$ 为几何与状态估计误差余量。该式仅描述静态障碍、直线运动及简化恒定制动条件，并不适用于直接保证动态人群安全；实际还需检查人体可能运动区域、机器人扫掠体、侧向净空、遮挡及夹挤风险。不存在安全轨迹时应停车，而不是寄希望于行人会及时让开。

# 6. 面向轮式具身机器人的工程架构

基于上述技术路线，我更倾向于采用分层混合式导航架构，而不是直接将所有社会行为写入 Costmap 或使用单一端到端模型。

 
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

| 系统模块 | 核心功能 | 输出 |
| --- | --- | --- |
| Social Perception | 人体检测、跟踪、朝向与行为估计 | Human State |
| Social World Model | 动态个人空间、群体空间、语义场景 | Social Map |
| Interaction Prediction | 候选动作下的人体运动预测 | 多模态预测轨迹 |
| Social Decision Manager | 通行优先级、协商、礼让及死锁恢复 | Behavior Mode |
| Social Motion Planner | 轨迹优化、速度管理与方向稳定性 | Candidate Trajectory |
| Safety Shield | 独立碰撞检查、预测风险及制动保护 | Safe Control / Stop |
| Base Controller | 不同底盘的运动学及动力学执行 | 底盘控制量 |

在底盘适配方面，社会决策层可以保持相对统一，实际轨迹优化则需要考虑不同底盘的运动学约束：

- **差分轮（Differential Drive）**：通过转向、曲率及前进速度表达通行意图，重点解决窄道会车及左右振荡问题。
- **全向轮（Omnidirectional Drive）**：支持横向让行及斜向运动，需要进一步约束侧向速度、加速度与横移意图的可理解性。
- **四转四驱（Four-wheel Steering and Drive）**：支持姿态与运动方向协调，但需要考虑舵轮转向过程、速度连续性及实际可执行控制集合。

建议先完成基于状态机的高层交互决策、动态社会空间建模及局部规划改造，再研究学习型人体响应模型。这样能够在保留现有定位、地图、规划及安全模块的基础上，逐步验证每项社会化能力的实际贡献。

# 7. 数据集、Benchmark 与开源代码

## 7.1 数据集

| 数据集 | 主要内容 | 推荐研究用途 |
| --- | --- | --- |
| [SCAND][r19] | 8.7 小时、138 条人工遥操作导航轨迹，包含 Spot 与 Jackal 两种机器人 | 社会规范行为模仿学习 |
| [HuRoN / SACSoN][r13] | 长时间真实自主导航与人机交互数据 | 社交策略与人体行为扰动研究 |
| [SiT Dataset][r20]（NeurIPS 2023） | 双 3D LiDAR、五路相机、IMU、RTK 及目标标注 | 行人检测、跟踪与轨迹预测 |
| [JRDB][r21] | 机器人第一视角的多模态人群数据及相关扩展标注 | 人体感知、姿态及群体关系理解 |
| [SocNav Dataset][r15] | 社会规范理解与多来源导航示范 | VLM / Foundation Model 训练 |

## 7.2 仿真与评测平台

| 平台 | 特点 | 项目入口 |
| --- | --- | --- |
| SocNavBench | 基于真实场景与行人数据的导航仿真评测 | [GitHub][r22] |
| Arena-Rosnav | 面向社会导航的仿真、规划器及 ROS 集成平台 | [项目主页][r23] |
| PEDS（RA-L 2026） | 将行人行为模型作为独立评测变量，进行闭环对比 | [项目主页][r24] |
| SocNav Benchmark | SocialNav 配套的社会规范导航评测 | [项目主页][r15] |

其中，PEDS 特别值得关注。它指出同一机器人策略在不同的行人行为模型下可能产生明显不同的评测结果。因此，不宜仅使用一种 Social Force 或 ORCA 人群模型，就得出某种社交式导航策略具有普适优势的结论。

## 7.3 推荐优先复现的算法

| 优先级 | 方法 | 理由 | 代码或项目 |
| --- | --- | --- | --- |
| P0 | CoHAN / HATEB | 与传统 ROS 导航系统关联紧密 | [GitHub][r8] |
| P0 | SICNav / SICNav-Diffusion | 交互式预测、双层 MPC，与主动通行高度相关 | [GitHub][r12] |
| P1 | CFM-MPPI | 生成式轨迹与采样优化结合 | [项目主页][r16] |
| P1 | SACSoN | 真实人机交互数据与行为学习 | [GitHub][r25] |
| P1 | SoNIC | 预测不确定性与约束策略学习 | [项目主页][r14] |
| P2 | SocialNav | 语义理解、社会可通行性与具身导航基础模型 | [GitHub][r26] |

以上为公开工程入口，并未在本文中实际安装或运行，平台兼容性、依赖和实时性能仍需单独测试。

# 8. 社交式导航评价体系

Francis 等人在 [Principles and Guidelines for Evaluating Social Robot Navigation Algorithms][r27]（THRI 2025）中提出八项基本原则，包括安全性、舒适度、可理解性、礼貌性、社会能力、对其他智能体的理解、主动性及上下文响应能力。

传统导航的成功率、路径长度和耗时仍然重要，但不足以全面反映机器人的人机交互能力。本文建议从以下维度开展评价：

| 评价维度 | 指标举例 |
| --- | --- |
| 物理安全 | 碰撞率、最小人体净空、TTC、安全保护触发次数 |
| 导航效率 | Success Rate、SPL、通行时间、停滞时间 |
| 社会舒适度 | Personal Space Violation、主观舒适度、人体额外移动距离 |
| 运动自然性 | 加速度、jerk、方向切换次数、急停次数 |
| 交互能力 | 通行协商成功率、死锁解除率、拒绝响应合规率 |
| 用户体验 | 运动意图识别准确率、信任度、烦扰程度 |

特别是对于主动通行，不应单独追求人的让行概率，而应同时评估机器人对人的干扰、拒绝后是否停止请求，以及是否存在不安全接近。

建议测试场景包括迎面通行、窄走廊静止行人、横向穿越、同向超越、交谈群体阻挡、密集人流、电梯门口及持续不配合行人。实验对照可以由传统局部规划逐步增加社会代价、轨迹预测、交互决策及完整社会化规划，从而通过消融实验判断各模块的实际作用。

# 9. 总结与思考

综合上述调研，机器人社交式导航正在从简单的个人空间避让，发展为社会感知、双向运动预测、交互决策及运动控制相结合的闭环系统。

从算法研发角度，我认为以下四个方向特别值得关注：

1. **Adaptive Proxemics**：结合人体朝向、运动状态及场景上下文，建立动态非对称社会空间。
2. **Action-conditioned Human Prediction**：预测人在不同机器人候选动作下的可能响应，而非仅预测人的自然运动。
3. **Proactive Passing and Reciprocal Negotiation**：结合双方通行成本与实际反馈，选择主动通行、礼让、协商或绕行行为。
4. **Social MPC / MPPI with Safety Constraints**：将社会代价、交互预测及底盘运动学统一到局部轨迹优化中，同时保留独立安全约束。

其中，主动通行与人机双向协商是我认为具有较高工程价值的研究方向。对于酒店配送、银行大厅、窄走廊和电梯等实际应用，机器人既不能因为过度保守而长期停止，也不能为了通行效率而迫使人让路。更合理的方式是通过明确的运动意图、可解释的交互决策和实时安全控制，形成自然、可预测的人机协同通行行为。

未来可以考虑将人类响应预测、社会化决策与 Social MPPI / MPC 进一步结合，并在不同底盘及真实人机交互场景中开展闭环验证。

# 参考文献与项目链接

1. Singamaneni et al., [A Survey on Socially Aware Robot Navigation: Taxonomy and Future Challenges][r1], IJRR, 2024.
2. Karwowski et al., [Bridging Requirements, Planning, and Evaluation: A Review of Social Robot Navigation][r2], Sensors, 2024.
3. [Advancing a Taxonomy of Proxemics for Socially Aware Robot Navigation][r3], Frontiers in Robotics and AI, 2026.
4. Helbing and Molnár, [Social Force Model for Pedestrian Dynamics][r4], Physical Review E, 1995.
5. Trautman and Krause, [Unfreezing the Robot: Navigation in Dense, Interacting Crowds][r5], IROS, 2010.
6. Trautman et al., [Robot Navigation in Dense Human Crowds: Statistical Models and Experimental Studies of Human–Robot Cooperation][r6], IJRR, 2015.
7. Pérez et al., [Social Elastic Band with Prediction and Anticipation][r7], International Journal of Social Robotics, online 2024.
8. Singamaneni et al., [CoHAN: Cooperative Human-Aware Navigation][r8], open-source project; related IROS 2021 work: Human-aware Navigation Planner for Diverse Human-Robot Contexts.
9. van den Berg et al., [Optimal Reciprocal Collision Avoidance (ORCA)][r9], project page.
10. Samavi et al., [SICNav: Safe and Interactive Crowd Navigation Using Model Predictive Control and Bilevel Optimization][r10], IEEE T-RO, 2024.
11. Samavi et al., [SICNav-Diffusion: Safe and Interactive Crowd Navigation with Diffusion Trajectory Predictions][r11], IEEE RA-L, 2025.
12. Hirose et al., [SACSoN: Scalable Autonomous Control for Social Navigation][r13], IEEE RA-L, 2024.
13. [SoNIC: Safe Social Navigation with Adaptive Conformal Inference and Constrained Reinforcement Learning][r14], 2024 preprint and project.
14. Chen et al., [SocialNav: Training Human-Inspired Foundation Model for Socially-Aware Embodied Navigation][r15], CVPR, 2026.
15. Mizuta and Leung, [Unified Generation-Refinement Planning: Bridging Guided Flow Matching and Sampling-Based MPC for Social Navigation][r16], ICRA, 2026.
16. Fujioka et al., [I Need to Pass Through! Understandable Robot Behavior for Passing Interaction in Narrow Environment][r17], HRI, 2024.
17. Liu et al., [Human-Inspired Route Selection for Efficient Social Robot Navigation in Narrow Spaces][r18], ACM THRI, 2026.
18. [Socially Compliant Navigation Dataset (SCAND)][r19], 2022.
19. Bae et al., [SiT Dataset: Socially Interactive Pedestrian Trajectory Dataset for Social Navigation Robots][r20], NeurIPS, 2023.
20. Martin-Martin et al., [JRDB: A Dataset and Benchmark of Egocentric Robot Visual Perception of Humans in Built Environments][r21], IEEE TPAMI, 2023 (online 2021).
21. [SocNavBench: A Grounded Simulation Testing Framework for Evaluating Social Navigation][r22], 2021.
22. Nguyen et al., [PEDS: Closed-Loop Benchmarking of Social Navigation across Pedestrian Behavior Models][r24], IEEE RA-L, accepted 2026.
23. Francis et al., [Principles and Guidelines for Evaluating Social Robot Navigation Algorithms][r27], ACM THRI, 2025.

[r1]: https://doi.org/10.1177/02783649241230562
[r2]: https://doi.org/10.3390/s24092794
[r3]: https://pmc.ncbi.nlm.nih.gov/articles/PMC13248410/
[r4]: https://doi.org/10.1103/PhysRevE.51.4282
[r5]: https://doi.org/10.1109/IROS.2010.5654369
[r6]: https://doi.org/10.1177/0278364914557874
[r7]: https://doi.org/10.1007/s12369-024-01135-z
[r8]: https://github.com/sphanit/CoHAN_Planner
[r9]: https://gamma-web.iacs.umd.edu/ORCA/
[r10]: https://arxiv.org/abs/2310.10982
[r11]: https://arxiv.org/abs/2503.08858
[r12]: https://github.com/sepsamavi/safe-interactive-crowdnav
[r13]: https://arxiv.org/abs/2306.01874
[r14]: https://sonic-social-nav.github.io/
[r15]: https://amap-eai.github.io/SocialNav/
[r16]: https://cfm-mppi.github.io/
[r17]: https://ieeexplore.ieee.org/abstract/document/10660713
[r18]: https://doi.org/10.1145/3850155
[r19]: https://arxiv.org/abs/2203.15041
[r20]: https://spalaboratory.github.io/SiT/
[r21]: https://jrdb.erc.monash.edu/
[r22]: https://github.com/CMU-TBD/SocNavBench
[r23]: https://arena-rosnav.org/
[r24]: https://arena-rosnav.org/pedsral26/
[r25]: https://github.com/NHirose/SACSoN
[r26]: https://github.com/AMAP-EAI/SocialNav
[r27]: https://doi.org/10.1145/3700599
