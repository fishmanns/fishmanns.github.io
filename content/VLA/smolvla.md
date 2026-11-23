# SmolVLA

## 一瞥

本文提出一种体积小巧\社区驱动的VLA,smolvla可在单块 GPU 上训练,并可部署至消费级 GPU 甚至 CPU上.为提升相应速度,引入**异步推理栈**,将感知+动作预测+动作执行解耦,使用**分块动作生成**实现高控制频率.

SmolVLA 由一个预训练 VLM 组成,并丢弃其最后 L-N 层.保留下来的层负责三种输入:

1. 语言指令
2. RGB 图像
3. 机器人运动状态

它们合并后的 token 送入动作专家(Action Expert),并以流匹配方式训练,输出由 n 个动作组成的 action chunk.SmolVLA 使用社区公开数据集进行预训练

## 1. intro

VLA 开发仍处于早期阶段,未像 LLM 和 VLM 一样成熟或被广泛采用.本文提出 SmolVLA

1. 架构轻量,针对在消费级 GPU/CPU 上训练进行优化.如:*在VLM中跳层/使用最少数量的视觉token/利用小型预训练 VLM/将自注意力层与轻量的交叉注意力层交错排列* 
2. 在社区驱动的数据集上进行预训练.端到端训练数据少于 30k episode.
3. 异步推理.引入异步推理栈

## 2. 相关工作

VLM 常见为同时接收图像与文本作为输入,并基于上下文生成文本.机器人研究中的主流领域是开发一个通用策略,即能够执行广泛任务/跨环境且能与机器人本体泛化的模型.主流策略是利用 VLA,即能够同时处理

1. 自然语言任务指令
2. 视觉观测
3. 本体感知输入
4. 输出动作

octo/RT-1 等工作在大规模机器人数据集上从零训练基于 Transformer 的模型.RT-2 利用预训练的视觉-语言模型,在机器人特定数据上进一步训练.OpenVLA 在公开数据上训练并生成离散动作 token.由于动作 toke 化对连续控制存在局限,pi 提出使用基于扩散模型的解码器进行连续动作生成.RDT-1B 引入了一个大型扩散组件称为**动作专家**.TinyVLA 从零训练了一个轻量级/参数低于 1B 的模型,但缺乏在机器人数据上的大规模预训练削弱了其更广泛的泛化能力.

## 3.SmolVLA

### 3.1 模型架构

SmolVLA 主要由两个组件构成:

1. 负责感知的预训练 VLM
2. 用于执行动作的动作专家

两个组件相互连接, VLM 处理状态输入为动作专家提供条件,动作专家产生动作,又分过来改变送入 VLM 的状态.

**VLM**: 本文使用预训练 VLM 作为感知机器人环境的主干网络,选择 SmolVLM-2.使用 SigLIP 作为语言解码器编码视觉特征.在 VLA 中,VLM 使用视觉编码器处理图像序列,并通过**token 混洗** 减少 token 数量提升效率.语言指令被转为文本 token,传感器通过线性层投影为单个 token.最后将视觉/语言/状态 token 拼接送入解码器,并为动作专家提供条件.

**状态/动作/特征投影器**: 本文在 SmolVLA 内部多个位置使用线性投影层.用于

1. 投影状态匹配 VLM 维度
2. 投影动作匹配动作专家维度
3. 调整 VLM 特征使其与动作专家维度对齐

**视觉 token 削减**: 高分辨率图像对 VLM 性能重要,但会增加推理成本.SmolVLM 在训练时使用图像切块,即除全局图像外还处理同一图像对多个裁剪块.为了获得更快的推理时间,不使用切块操作,仅使用全局图像,并加以像素混洗,将每帧下的视觉 token 限制为64个

**通过跳层实现更快推理**: 为了获得更快的推理时间,跳过 VLM 中的部分计算,已有证明可以在不带来显著性能下降当情况下跳过预训练模型中的部分层.有文章表明,对下游任务而言最佳的特征不一定来自 VLM 中的最后一层.因此,本文的动作专家并不使用最后一层特征,而是访问直到指定层 N 的所有特征,在实际运行中,将 N 设为总层数的一半能在速度与性能之间取得良好的这种

**流匹配动作专家**: 动作专家被训练为从 VLM 特征预测一个动作块.动作专家的实现依赖于 Transformer 架构,与 VLA 架构不同,将交叉注意力与自注意力交错排列,使用一个**条件流匹配 Transformer**作为 $v_\theta$,动作专家使用如下定义的目标进行训练

$$
L(\theta) = \mathcal{E}_{p(A_t|o_t),q(A_t^\tau|A_t)}[\lVert v_\theta(A_t^\tau, o_t)-u(A_t^\tau|A_t)\rVert^2]
$$

其中 $o_t$ 表示从第 N 层 VLM 中提取的关于观测的特征,$A_t^\tau=\tau A_t+(1-\tau)\epsilon$,其中 $\epsilon\in\mathbf{N}(0,I)$.$v_\theta$ 被训练为从 VLM 特征与含噪动作 $A^\tau_t$ 中输出向量场 $u(A^\tau_t|A_t)=\epsilon-A_i$ 

**交错的交叉注意力层与因果自注意力层**: 动作专家 $v_\theta$ 以 VLM 特征为条件生成动作块.SmolVLA 中 VLM 与动作专家之间通过注意力机制进行交互.不同于以往仅使用依赖自注意力(SA)或者交叉注意力(CA)的工作,采用交错方式,即每个模块只包含一个 CA 或 SA 层.CA层对 VLM 的 key 与 value 做交叉注意力,而 SA 层允许 $v_\theta$ 中的动作 token 互相关注,对 SA 层采用因果注意力掩码,确保每个动作 token 仅能关注块内过去的 token,避免对后续动作的依赖.交错 CA 与 SA 能带来更高的成功率与更快的推理时间,有助于产生更平滑的动作块

### 3.2 社区采集的预训练数据

自然语言模型由于互联网规模拥有庞大数据.而机器人数据集复杂许多.

**使用 VLM 预处理进行任务标注**: 依赖社区数据集带来标准要求.对某一数据集机器人预期行为的自然语言标注存在大量噪声,如某些含糊的文件描述,模糊的动作指令,或者完全没有.本文使用现成的 Qwen VLM 模型完成简洁的任务描述,对于每个数据集,使用 VLM 指令生成依据简短的动作导向的概述用于描述.

**相机视角归一化**: 使用社区数据集带来的挑战是相机命名惯例的随机性,如 top 可能至顶部或腕部视角.本文手动将相机映射至标准化的视角类型,重命名为 obs_image_123

### 3.3 异步推理

现代视觉运动策略输出动作块,即运动序列 $\pi(o_t)=A_t$,其中 $A_t$ 代表的是由 n 条底层指令组成的序列.通常机器人会执行完整的动作块 $A_t$,然后新的观测 $o_{t+n}$ 才会被送入预测下一个动作块,导致在每 n 个时间步捕获之间处于开环推理.

ACT 方法使用动作块预测 $A_t\leftarrow\pi(o_t)$ 与动作块调用 $a_T\leftarrow POPFRONT(A_t)$ 交错进行.ACT 在每个时间步都计算新的动作块,并且在重叠部分将各个动作块进行聚合预测,优点是,在每个时间步下的观测 $o_t$  都会参与预测,但是依赖持续运行推理,但在边缘部署的端侧环境下代价过于高

异步推理策略可以运行在远程服务器上.最节省资源的做法是在预测下一个动作块之前完全依赖与 $A_t$,称为同步推理.同步推理以 n 个时间步一次均匀地分配计算,降低平时计算负担,但其严重影响系统同步性,应为机器人在计算 $A_t$ 期间啥事也干不了,从而引入了盲目的滞后.

通过将动作块预测 $A_t$ 与动作执行 $a_t\leftarrow POPFRONT(A_t)$ 进行解耦,开发出一套异步推理栈,应对滞后与适应性问题.

使用一个机器人客户端 Client 和策略服务器 Server.Client 将观测 $o_t$ 发送给 Server,并在推理完成后接收动作块 $A_t$.这样,在动作块还未执行完毕时就可以调用服务器进行下一次的动作块预测,避免预测的滞后.当预测完成时将其与当前队列进行聚合.反过来,使用异步推理也提高了动作块处理预测的频率.重要的是,将动作预测和动作预测解耦还允许在远程服务器上,通过网络发送给客户端.

$$
\begin{aligned}
&\textbf{算法 1：异步推理控制循环}\\[4pt]
&\textbf{输入：}\text{时间范围 }T,\ \text{动作块长度 }n,\ \text{阈值 }g\in[0,1]\\
&\textbf{初始化：}\\
&\quad \text{采集 }o_0；\text{将 }o_0\text{ 发送至 PolicyServer；}\\
&\quad \text{接收 }A_0\leftarrow\pi(o_0)\\[4pt]
&\textbf{for }t=0\textbf{ to }T\textbf{ do}\\
&\quad a_t\leftarrow\operatorname{PopFront}(A_t)\\
&\quad \operatorname{Execute}(a_t)
\qquad \triangleright\ \text{执行时刻 }t\text{ 的动作}\\[4pt]
&\quad \textbf{if }\frac{|A_t|}{n}<g\textbf{ then}
\qquad \triangleright\ \text{动作队列低于阈值}\\
&\qquad \text{采集新观测 }o_{t+1}\\
&\qquad \textbf{if }\operatorname{NeedsProcessing}(o_{t+1})\textbf{ then}\\
&\qquad\quad \text{async\_handle}
\leftarrow\operatorname{AsyncInfer}(o_{t+1})\\
&\qquad\qquad \triangleright\ \text{非阻塞地触发新的动作块预测}\\
&\qquad\quad \tilde A_{t+1}\leftarrow\pi(o_{t+1})\\
&\qquad\qquad \triangleright\ \text{策略模型预测新的动作队列}\\
&\qquad\quad A_{t+1}\leftarrow f(A_t,\tilde A_{t+1})\\
&\qquad\qquad \triangleright\ \text{聚合重叠部分（如果存在）}\\
&\qquad \textbf{end if}\\
&\quad \textbf{end if}\\[4pt]
&\quad \textbf{if }\neg\operatorname{NotCompleted}(\text{async\_handle})
\textbf{ then}\\
&\qquad A_{t+1}\leftarrow A_t\\
&\qquad\qquad \triangleright\ \text{不更新动作队列（推理尚未完成）}\\
&\quad \textbf{end if}\\
&\textbf{end for}
\end{aligned}
$$

**实现细节**: 通过 Client 端侧的剩余动作队列数量阈值决定,当队列中剩余动作数量阈值条件被触发,新的环境观测被发送给 Server.为了避免冗余的观测,会对两个观测进行比较,如果两个观测的空间距离低于阈值则会被丢弃.但最重要但规则是,当动作队列最终为空时,无论如何都会处理新的观测

对于队列阈值 

$$
\frac{|A_t|}{n}<g
$$

可以推断,当

$$
g>\frac{\mathcal{E}[l_s]}{n\delta t}
n: 动作块长度\\
\delta t: 控制周期\\
\mathcal{E}[l_s]: 平均推理延迟
$$

能保证整个动作块不会因为等待推理而空闲
