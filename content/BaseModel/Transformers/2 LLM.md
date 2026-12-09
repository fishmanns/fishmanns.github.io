# LLM

## Transformer Variant

### encoder only

仅使用 encoder,典型 BERT 双向注意力

encoder 主要集中于上下文的特征提取功能,所以 encoder only 的模型一般用于情绪分析等场所

将任务作为 tokens 嵌入原文本比如 [CLS] 分类任务,然后经由 encoder 输出 embedding 向量,最后通过外接预测器完成特征提取

**预训练**

其训练过程通常使用**proxy task**

MLM,将原文本破坏,构造为完型填空的形式,让 encoder 结合上下文给出遗漏信息

NSP,给两句任意的句子,让 encoder 判断前后两句话是不是能衔接在一起

**对指定下游任务 finetune**

### decoder only

仅使用 decoder 的模型,典型 GPT

每次输出一个 token,并将输出 token 拼接至末尾,自循环不断往外吐 token,直到结束

decoder only 也能做 encoder only 的任务,例如只需要将文本和一段情感分析的 prompt 丢进 decoder,也能完成任务

### encoder+decoder vs decoder

区别在于,encoder 中拥有双向的全局注意力,而 decoder 中仅拥有 casual 或者说在当前 token 之前的因果注意力

但 decoder 相较于 encoder+decoder 架构更为简单,且 decoder 本质完成任务能力广泛,所以目前主流 GPT 架构仍使用 decoder only 

## Expert Routing

在 decoder 参数中,并不是所有部分都对解决问题有价值,有的部分过于冗余

提出 **MoE(mixture of experts)**,在输入和各个参数模块(专家)间加入路由部分,通过评估输入,决定每个专家的占比 

**Dense MoE**: 所有专家都参与路由,但是每个对占比不同
**Sparse MoE**: 仅挑选部分专家激活,输出共同拼接完成

MoE 的具体实现一般是 FFN 前,通过引进路由将输入引导至不同专家对应的 FFN

**Routing Collapse(路由坍塌)**:decoder 将大部分的 token 交给某些专家,导致部分专家无法得到训练

**Auxiliary Load Balancing Loss(辅助负载均衡损失)**: 当某些专家的路由比例和 token 数量过大时,增加惩罚

## position embedding

为了解决 embedding 时丢失的位置信息,需要将位置编码进 embedding 中.

一种方案是添加一个可学习的与位置相关的 embedding 到 token 原始的 embedding 中.问题在于输入时可能遇见的位置超过训练时最大的位置,导致对应 position embedding 错误

最终使用数学上的方式,即对于任意长度的 token 都能给出一个有意义的 position embedding

引进关于正余弦函数的位置编码,能够保证每个位置上的编码信息各不相同,且没有上限

## attention bias

为了让每个 token 对上下文关注程度进行侧重,引入一个可学习的注意力偏置项

$$
\mathrm{softmax}(\frac{QK^T}{\sqrt{d}}+B)
$$

原本的 $QK^T$ 给出了各个 token 之间的相关性,后续再添加一个偏置进行修正 

**ALiBi**: 使用线性偏置因子

$$
B_ij=-m|i-j|
$$

天生对远距离的 token 施加更大的惩罚

**RoPE**: 当前较多使用,相较于添加偏置项,使用旋转矩阵直接作用于原 qk

$$
\begin{align}
&考虑旋转矩阵 R(\theta),q'=R(\theta)q代表q旋转\theta\\
&将位置信息融入 \theta:\theta'=n\theta\\
&q'=R(n\theta)q,k'=R(m\theta)k\\
&可以证明q'k'^T=qR((n-m)\theta)k^T\\
\end{align}
$$

即使用旋转矩阵后的 qk 操作本身就带有距离信息

## sliding window attention

假设在自注意力中,每个 token 都和所有 token 交互,需要 n^2 量级运算时间

滑动窗口注意力,只允许当前 token 关注自身以及前两个 token,由于注意力是重复计算多层堆叠的,所以对于最后的 token 而言,虽然只能关注前两个 token,但是在多次计算注意力后,最开头的 token 注意力也会随着链条不断传递,当然这只是对于 decoder 中的 masked attention 的情况

对于 encoder 中的双向注意力,可以将每个 token 的注意力来源限制在前一个和后一个 token,也能达到类似的效果

## sharing attention heads

在一个 decoder 或 encoder 中,不仅要不断叠加注意力层,而且每一层都是多头的注意力,在每一个注意力中,对于相同的 token,都需要一份 q/k/v 的矩阵,在以上因素的叠加下,需要一个相当大的空间用于计算

有几种架构用于优化

**MQA(Multi Query Attention)**: 在多头注意力中,所有头都使用同样的 K V 矩阵,但是使用不同的 Q

**GQA(Group Query Attention)**: 在多头注意力中,分组使用同样的 K V 矩阵,所有的 Q 都不同,不同组间的 K V 不同

## post-norm && pre-norm

在层与层间归一化内调换归一化顺序

$$
\begin{align}
&post-norm: Y=Normal(X+F(X))\\ 
&pre-norm: Y=X+Normal(F(X))\\
&这里 F(X) 指代的是注意力过程或 FFN 过程\\
\end{align}
$$

两者的区别在于,pre-norm 的梯度形式更简便,比较好计算反向梯度,而 post-norm 需要计算整体的 jacobi

## layer-norm && rms-norm

norm 的过程是,将上一层的输出拿来,经过归一化后,通过两个可学习的因子,完成放缩和偏移,再丢进下一层

$$
y=\alpha \hat{x}+\beta
$$

layer-norm 将每层输出放缩至均值为 0,方差为 1

现在普遍使用 rms-norm,即只控制方差,而不限制均值

## predict next token

怎么使用 decoder 完成下一个 token 的预测

1. 将 decoder 输出的最大概率作为下一个 token,但贪心地选择最高概率,不代表联合概率也最高
2. **k beam**: 将每次输出的 k 个最大概率 token 作为下次输出,每次输出后始终保持 k 条 sequence 并行比较.问题在于计算量乘 k 倍,且在问题一致时得到的结果完全一致
3. **top k**: 将每次输出的 k 个最大概率 token 保留,去掉其他选项,然后归一化并按照概率抽取
4. **top p**: 给定上限概率 p,从高到低不断将 token 添加进候选池子,直到 token 概率总和达到上限.好处是当某次有几个 token 概率非常高,那么候选池比较小,而当 token 概率比较分散,候选池就会动态添加.比起 top k 更加灵活

## probability computation

如何计算 token 概率,简单来说,在一个 decoder 的完整输出后,应该是一个 d 长度,即 embedding 长度的向量,通过一个线性层将其转换为 vocabulary 下每个 token 的某种价值,最后再通过一层 softmax 将其归一化成各个词汇下的概率

在归一化时,有一个参数可以调整

$$
P=\frac{\mathrm{exp}(\frac{x_j}{T})}{\sum_{i=1}^{n}\mathrm{exp}(\frac{x_i}{T})}
$$

其中 T 称为温度参数,当 T 变大,每个指数都随之变小,最终结果趋近于平均的概率

当 T 变小,最大的那个指数占比变得更大,最终结果趋近于尖端概率

## in context learning

在 prompt 中给出示例,让 llm 在上下文中学习,但是其参数保持不变

## self consistency

自一致性代表对于一个问题,通过上述温度控制,采样多个推理过程,然后通过各个推理过程总结统计最终答案