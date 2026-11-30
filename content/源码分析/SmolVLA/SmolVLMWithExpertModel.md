# SmolVLMWithExpertModel

## init

```
def __init__(
    self,
    model_id: str = "HuggingFaceTB/SmolVLM2-500M-Video-Instruct",
    load_vlm_weights: bool = True,
    train_expert_only: bool = True,
    freeze_vision_encoder: bool = False,
    attention_mode: str = "self_attn",
    num_expert_layers: int = -1,
    num_vlm_layers: int = -1,
    self_attn_every_n_layers: int = -1,
    expert_width_multiplier: float = 0.5,
    device: str = "auto",
):
```

参数|作用|默认值
---|---|---
model_id|	指定预训练 VLM|	SmolVLM2-500M
load_vlm_weights|	是否加载预训练权重|	True
train_expert_only|	是否只训练 Expert|	True
freeze_vision_encoder|	是否冻结视觉编码器|	False
attention_mode|	Expert 与 VLM 的注意力交互模式|	self_attn
num_expert_layers|	Expert 的 Transformer 层数|	-1（跟随 VLM）
num_vlm_layers|	VLM 使用的 Transformer 层数|	-1（不裁剪）
self_attn_every_n_layers|	每隔多少层使用 Self Attention|	-1
expert_width_multiplier	Expert| 隐藏层宽度缩放比例|	0.5
device|	设备配置|	auto

`expert_width_multiplier=0.5` 是[论文](../../VLA/smolvla.md)中提出的动作专家只使用一半的 VLM 参数

### 加载预训练 VLM

```
super().__init__()
require_package("transformers", extra="smolvla")
if load_vlm_weights:
    print(f"Loading  {model_id} weights ...")
    self.vlm = AutoModelForImageTextToText.from_pretrained(
        model_id,
        torch_dtype="bfloat16",
        low_cpu_mem_usage=True,
    )
    config = self.vlm.config
else:
    config = AutoConfig.from_pretrained(model_id)
    self.vlm = SmolVLMForConditionalGeneration(config=config)
```

`bfloat16` 为原文中提出的精度优化,有两种初始化方式,第一种加载预训练参数,第二种仅加载模型,参数随机初始化

### 裁剪 VLM 层数

```
self.processor = AutoProcessor.from_pretrained(model_id)
if num_vlm_layers > 0:
    print(f"Reducing the number of VLM layers to {num_vlm_layers} ...")
    self.get_vlm_model().text_model.layers = self.get_vlm_model().text_model.layers[:num_vlm_layers]
self.num_vlm_layers = len(self.get_vlm_model().text_model.layers)
self.config = config
```

这里完成[通过跳层实现更快推理](../../VLA/smolvla.md#31-模型架构)设计,将 VLM 层数削减至指定层数

### 创建小型动作专家

```
# Smaller lm expert
lm_expert_config = copy.deepcopy(config.text_config)
hidden_size = lm_expert_config.hidden_size
lm_expert_config.hidden_size = int(hidden_size * expert_width_multiplier)  # hidden_size // 2
lm_expert_config.intermediate_size = get_intermediate_size(int(hidden_size * expert_width_multiplier))
lm_expert_config.num_hidden_layers = self.num_vlm_layers
if num_expert_layers > 0:
    assert len(self.get_vlm_model().text_model.layers) % num_expert_layers == 0, (
        f"Number of layers in the VLM {len(self.get_vlm_model().text_model.layers)} are not multiple of num_expert_layers {num_expert_layers}"
    )
    lm_expert_config.num_hidden_layers = num_expert_layers
self.lm_expert = AutoModel.from_config(lm_expert_config)
```

先深拷贝配置文件,让动作专家和 VLM 配置独立.随后将动作专家隐藏层维度减半,但是[原文](../../VLA/smolvla.md#43-实现细节)中提出 x0.75d,不知道这里为什么使用减半.

调整中间层维度,设置动作专家层数

调用 `AutoModel` 使用缩减后的参数创建动作专家的 Transformer 模型

### 调整 Attention 结构

```
self.num_expert_layers = len(self.lm_expert.layers)
self.self_attn_every_n_layers = self_attn_every_n_layers
if "cross" in attention_mode:
    # Reshape qkv projections to have the same input dimension as the vlm
    for layer_idx in range(len(self.lm_expert.layers)):
        if self.self_attn_every_n_layers > 0 and layer_idx % self.self_attn_every_n_layers == 0:
            continue
        self.lm_expert.layers[layer_idx].self_attn.k_proj = nn.Linear(
            config.text_config.num_key_value_heads * config.text_config.head_dim,
            lm_expert_config.num_key_value_heads * lm_expert_config.head_dim,
            bias=lm_expert_config.attention_bias,
        )
        self.lm_expert.layers[layer_idx].self_attn.v_proj = nn.Linear(
            config.text_config.num_key_value_heads * config.text_config.head_dim,
            lm_expert_config.num_key_value_heads * lm_expert_config.head_dim,
            bias=lm_expert_config.attention_bias,
        )
```

记录 Expert 层数和注意力配置

随后依据[原文](../../VLA/smolvla.md#47-消融实验)选择使用 CA/SA或交叉项作为自注意力层

### 记录注意力参数

```
# Remove unused embed_tokens
self.lm_expert.embed_tokens = None

self.num_attention_heads = self.config.text_config.num_attention_heads
self.num_key_value_heads = self.config.text_config.num_key_value_heads
```

### 设置训练策略

```
self.freeze_vision_encoder = freeze_vision_encoder
self.train_expert_only = train_expert_only
self.attention_mode = attention_mode
self.expert_hidden_size = lm_expert_config.hidden_size
self.set_requires_grad()
```

依据[训练细节](../../VLA/smolvla.md#43-实现细节),冻结视觉编码,冻结 VLM,仅训练动作专家