# LLM Training

## Pretraining

核心思想是迁移学习,针对已经完成训练好的模型对所需要的下游任务进行微调

在 GPT 模型下,通常将一段文本丢入 decoder,预测下一个 token,然后将 token 拼接至输入不断自循环,常常采用交叉熵

$$
\begin{align}
&考虑p_\theta(x_1,\cdots,x_m)\\
&p_\theta(x_1,\cdots,x_m)=p_\theta(x_1)p_\theta(x_2|x_1)\cdots p_\theta(x_m|x_1,\cdots,x_{m-1})\\
&目标使得监督学习下的概率变大\\
&但是对于累乘的概率可能出现梯度消失的问题\\
&采用对数处理\\
&\mathrm{log}[p_\theta(x_1,\cdots,x_m)]=\sum\mathrm{log}[p_\theta]\\
&我们要最大化对数概率,但一般求最小化问题,所以有损失函数\\
&\mathrm{Loss}=-\frac{1}{T} \sum\mathrm{log}[p_\theta(x_t|x_{<t})]\\
&其中 T 代表 生成token总数\\
&t代表当前token\\
& <t 代表过去所有token
\end{align}
$$

预训练的 LLM 可以使用吗,如果输入一段 token,LLM 更可能完成训练时做的填充 token 而不是回答.因此,微调是必要的

## Supervised Fine Tuning
 
**LoRA**: Low Rank Adaption

将预训练的矩阵拆分成固定的矩阵和一部分用于 finetune 的矩阵

## Preference Fine Tuning

在监督微调过后,LLM 应该具备所期待的下游能力,但是在具体任务上,仍然有好坏之分.

例如给定一段介绍文本,生成回答可能都是正确的,但有的默认精简有的默认冗余,preference fine-tuning 做的就是基于人类指定的喜好修正模型的偏向,尽管对于任何一种回答他们都是正确的

**RLHF(Reinforcement Learning with Human Feedback)**: 

1. 首先需要训练一个评分模型,用于对同一个模型的回答进行好坏的评价

$$
r_\phi(x,y_g)>r_\phi(x,y_l)
$$

2. 将评分引入损失函数进行强化学习

## Reasoning

推理和常规问答不同.对于常规问答而言,答案只是知道或者不知道的区别,而推理需要逻辑上的链条

为了实现推理,需要将推理链条作为输出的一部分,在计费规则中也可以看见,这些推理链条一般都是隐藏的

## Distillation

蒸馏操作本身就是利用一个性能较好的模型(**教师**),对性能较为孱弱的模型(**学生**)进行指导和提升

**off-policy distillation**: 离线在线和强化学习一致,考量的是数据集和更新模型是否来自同一模型.离线蒸馏采用性能较强的 **教师模型** 和需要更新的 **学生模型**,将 prompt 提交给教师模型,并将教师模型的回答和 prompt 一起组成数据集,用来给学生模型训练

**on-policy distillation**: 在线蒸馏使用学生模型读取 prompt 并生成结果,这次让教师模型对其结果进行评估,数据集来自学生模型本身,并优化自身模型