# Transformer

主要由 [Stanford CME925](https://www.youtube.com/watch?v=114i2Kz-LZA) 中总结

## Tokenization

模型无法理解文字,需要将文本转为模型能理解的数学序列,这一过程称为分词处理

例如

$$
\begin{align}
&A\space cute\space teddy\space bear\space is\space reading\\
&\boxed{A}\boxed{cute}\boxed{teddy\space bear}\boxed{is}\boxed{reading} 
\end{align}
$$

其中每个元素称为一个 **token**,将每个 token 转化为个向量,就能在数学上表示这段文字.

为了明确有哪些 token 能被使用,通过 **vocabulary** 给出所有能使用的 token.

可以判断的是,根据 tokenization 的风格,可以出现不同的 token

### word-level

词级分词单纯将每个空格视为一个 token 的分界线

$$
\begin{align}
&A\space cute\space teddy\space bear\space is\space reading\\
&\boxed{A}\boxed{cute}\boxed{teddy}\boxed{bear}\boxed{is}\boxed{reading} 
\end{align}
$$

**问题**: 

+ 需要一个庞大的 vocabulary 对应每个单词的不同变体
+ 无法保证两个相近单词对应的 token 表示也相近
+ 无法保证对每个 token 都能学习到 

### character-level

直接暴力将每个字符拆开当作 token

$$
\begin{align}
&A\space cute\space teddy\space bear\space is\space reading\\
&\boxed{A}\boxed{c}\boxed{u}\boxed{t}\boxed{e}\boxed{t}\boxed{e}\boxed{d}\boxed{d}\boxed{y}\boxed{b}\boxed{e}\boxed{a}\boxed{r}\boxed{i}\boxed{s}\boxed{r}\boxed{e}\boxed{a}\boxed{d}\boxed{i}\boxed{n}\boxed{g}
\end{align}
$$

**问题**: 

+ token 序列过长,模型臃肿
+ embedding 过于抽象无法理解

### subword-level

合理利用前后缀进行分词


$$
\begin{align}
&A\space cute\space teddy\space bear\space is\space reading\\
&\boxed{A}\boxed{cute}\boxed{ted}\boxed{..dy}\boxed{bear}\boxed{is}\boxed{read}\boxed{..ing} 
\end{align}
$$

最著名的实现是 BPE 算法,BPE 思想是给定一组初始 vocabulary,不断向其添加数据集,BPE 在其中探索经常出现的 token 配合,并将其作为一个新的 token 加入 vocabulary 中.

### 特殊 token

某些特殊术语或者拼写中的错误,导致对应 token 不在 vocabulary 中,使用一个特殊 token **[UNK]** 表示 

token 序列的开头和末尾使用 **[BOS]** 和 **[EOS]** 标记 

为了提高效率,假如两句话对应的 token 序列长度不同,对于硬件而言处理困难,假如各序列长度一致,那么就有可能将其转化为矩阵进行处理,通过塞入 **[PAD]** 填充 token 完成

## Word Representation

如何对划分 token 进行数学表示?


### one-hot

其中一种想法为 **one-hot**,即

$$
token=[1, \cdots,0]^T
$$

这样的表述存在的问题是,每个 token 互相垂直,无法表述相关联的信息,且随着 vocabulary 变大,向量维度无限增长,且对于同一个 token,其表述一致但是可能代表不一眼的意思

### Word2Vec

通过大量样本学习一个 token 的合理向量表示

**proxy task**: 当所需要的任务难以评估或训练时,将一个较为简单的任务作为中间训练目标,通过代理任务完成学习培养

**skip-gram**: 一种 proxy task,给定一个中间单词,预测完整句子,并和训练数据比对

**cbow**: 一种 proxy task,给定一个缺漏的句子,预测中间单词,并和训练数据比对

## RNN

RNN 是一种神经网络,和普通的神经网络不同,它为每个时刻下的输入保存了一个隐藏状态,接着使用这个隐藏状态为下一个时刻当作输入,RNN 使得神经网络有了时间前后上的学习能力

![RNN](../.assets/transformer/rnn.png)

RNN 的一个问题在于,面对时间序列过长的情况,很难从上一个隐藏状态中提取非常久远之前的信息

## Attention

为了解决 RNN 的问题,比起仅使用上个预测的隐藏状态, Attention 机制允许使用过往所有预测的隐藏状态来预测下一个 token.

## Self-Attention


**QKV**: RNN 和 Attention 都有各自的问题,RNN的问题是难以得到过去很久的信息,而 Attention 的问题是对应各个隐藏状态无法拥有侧重

自注意力的关键在于引入 QKV 机制,让其既能够和各个 token 进行交互,又能 带上一定的权重,简单而言

+ **q(uery)** 代表当前查询 token
+ **k(ey)** 代表被查询的那个 token
+ **v(alue)** 代表被查询 token 的价值

那么对于一个 token,可以使用如下对其价值进行估计

$$
\sum_i (qk_i^T)v_i = \sum_i<q, k_i^T>v_i
$$

其中 $qk_i^T$ 代表两个 token 之间的相关程度,最后乘以其 $v$ 价值 

将其表示成多个 token 的矩阵聚合形式

$$
\begin{align}
&Q=\begin{bmatrix}
q_1\\q_2\\ \vdots \\ q_n
\end{bmatrix},
K=\begin{bmatrix}
k_1\\k_2\\ \vdots \\ k_n
\end{bmatrix},
V=\begin{bmatrix}
v_1\\v_2\\ \vdots \\ v_n
\end{bmatrix}\\
&其中 q_i,k_i,v_i均为对应 token 向量\\
&QK^T=\begin{bmatrix}
<q_1,k_1^T> & <q_1, k_2^T> & \cdots & <q_1, k_n^T> \\
<q_2,k_1^T> & <q_2, k_2^T> & \cdots & <q_2, k_n^T> \\
\vdots & \vdots & \ddots & \vdots \\
<q_n,k_1^T> & <q_n, k_2^T> & \cdots & <q_n, k_n^T> \\
\end{bmatrix}\\
&计算完点积后,还需对每一个 token 进行归一化处理,这里的问题是\\
&\boxed{随token数增加,方差变大,而softmax对于波动数据效果并不好}\\
&假设各个token对应q_i,k_i独立,且满足\\
&\mathbb{E}[q_i]=\mathbb{E}[k_i]=0;\mathrm{Var}[q_i]=\mathrm{Var}[k_i]=1\\
&则对于每一行而言\\
&其总和,\sum_i^{d_k}q_jk_i^T,\mathbb{E}[\sum_i^{d_k}q_jk_i^T]=0,\mathrm{Var}[\sum_i^{d_k}q_jk_i^T]=\sum_1^{d_k}=d_k\\
&\mathrm{Std}[\sum_i^{d_k}q_jk_i^T]=\sqrt{d_k},其中 d_k 代表token总数或列长度,QK^T\in R^{d_k\times d_k}\\
&由此得到最经典的Attention公式\\
&Attention(Q,K,V)=\mathrm{softmax}(\frac{QK^T}{\sqrt{d_k}})V 
\end{align}
$$

## Embedding(单独添加)

Embedding 是一个用于转换的矩阵,大体来说,每个 token 本身只代表一个 id,而 id 无法表述 token 特征,因此使用一个 embedding 矩阵转换为有意义的向量 

$$
E\in R^{V\times d},V:vocabulary 数量;d:向量维数
$$

其中 V 和 d 都是每个模型独立的特征,当给定一个 token,其 embedding 也就在矩阵中对应确定了,对于一个训练好的模型,其 embedding 也是固定的,给定一个句子,其对应 embedding 矩阵

$$
X\in R^{n\times d},n:句子 token 数量;d:向量维数
$$



## Transformer-Architecture

![transformer](../.assets/transformer/transformer.png)

其结构主要由左侧的 encoder 和右侧的 decoder 组成

**encoder input**
encoder 负责对输入文本进行 tokenization,并且将每个 token 转化为一个对应的 embedding 向量并拼接成 embedding 矩阵

$R^{V\times d},V代表vocabulary数量,d代表每个token对应embedding向量维度$

**poisitional encoding**

为什么需要对位置进行编码,对于每个 embedding 我们都使用 qkv 进行计算,假设两个句子

*狗/追/猫* 和 *猫/追/狗*,其 vocabulary 一致,token 一致,自然 embedding 也一致,那么 qkv 计算结果也一致.这意味着仅改变句子语序结果仍不变,所以对位置进行编码是有必要的 

**encoder**

主要进行

+ Self-Attention 计算
+ FFN(Feed Forward NerualNetwork)
+ Norm Layer

**decoder-input**

和 encoder 类似,进行编码和 embedding

**poisitional encoding**

和 encoder 类似

**decoder**

+ Self-Attention 计算
+ FFN 

**decoder-output**

得到一个有意义的 embedding 矩阵表示,依据最大概率选择下一个 token,将下一个 token 拼接至输入,然后自递归式不断循环得到结果

### residual connections

transformer 使用**残差连接**

$$
y=f(x)+x
$$

而不是 

$$
y=f(x)
$$

更好地避免梯度消失或爆炸问题 

### layer normalization

在每次完成后添加归一化过程,加快收敛和避免梯度问题

### masked attention

masked attention 也叫 casual attention **不是CA(Cross Attention)**

对于 decoder,未来还没有生成的 embedding 不能也不需要关注,所以添加一个掩码,在计算 softmax 时将其变为 0

### multihead attention

通俗来说,就是用不同 QKV 对同一个 embedding 计算,不同 QKV 可以看作对同一个事物不同性质下的考量

### dropout 

训练时生成一个掩码将某些输出项抹去,防止某些特征被学习后过拟合,用来得到更好的泛化可能

### label smoothing

作用与训练数据,给定训练数据 *我喜欢吃苹果*

当对序列 *我喜欢吃* 进行 decoder 并计算 loss,不将 *苹果* 当作唯一目标,而是将概率平摊至其他 token 比如 *香蕉*,*汽车*,但保证 *苹果* 是概率最大项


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