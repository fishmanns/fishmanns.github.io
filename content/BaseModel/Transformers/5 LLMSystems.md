# LLM Systems

## Inference Optimization

**TTFT(Time To First Token)**: 从用户输入到第一个 token 生成的时间

**TPOT(Time Per Output Token)**: 从第一个 token 后,每个 token 平均输出时间

$$
T_{request}=TTFT+(O-1)TPOT
$$

## KV Caching

在因果注意力中,每个 token 只关注自己和自己之前的 token.

因此,**每个 token 的 q 实际上只用一次**,当计算完后,无论后续生成什么 token 都不再计算了

但是 k 和 v 仍然有利用价值,因为后续生成的 token 仍需要和之前所有 token 交互

KV Cache 的核心思想就是将所有 token 的 KV 保存起来,用于重复利用

