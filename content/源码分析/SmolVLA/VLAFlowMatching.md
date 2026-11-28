# VLAFlowMatching

```
    SmolVLA

    Designed by Hugging Face.
    ┌──────────────────────────────┐
    │                 actions      │
    │                    ▲         │
    │ ┌─────────┐      ┌─|────┐    │
    │ |         │────► │      │    │
    │ |         │ kv   │      │    │
    │ |         │────► │Action│    │
    │ |   VLM   │cache │Expert│    |
    │ │         │────► |      │    │
    │ │         │      │      │    │
    │ └▲──▲───▲─┘      └───▲──┘    |
    │  │  |   |            │       |
    │  |  |   |          noise     │
    │  │  │ state                  │
    │  │ language tokens           │
    │  image(s)                    │
    └──────────────────────────────┘
```

## init

### 视觉语言主干部分: 

[SmolVLMWithExpertModel](./SmolVLMWithExpertModel.md)

```
self.vlm_with_expert = SmolVLMWithExpertModel(
    model_id=self.config.vlm_model_name,
    freeze_vision_encoder=self.config.freeze_vision_encoder,
    train_expert_only=self.config.train_expert_only,
    load_vlm_weights=self.config.load_vlm_weights,
    attention_mode=self.config.attention_mode,
    num_expert_layers=self.config.num_expert_layers,
    num_vlm_layers=self.config.num_vlm_layers,
    self_attn_every_n_layers=self.config.self_attn_every_n_layers,
    expert_width_multiplier=self.config.expert_width_multiplier,
    device=self.config.device if self.config.device is not None else "auto",
)
```

| 参数 | 作用 |
|--- | ---|
| `model_id` | 指定加载的预训练视觉语言模型 |
| `freeze_vision_encoder` | 控制 Vision Encoder 是否参与梯度更新 |
| `train_expert_only` | 控制是否只训练 Action Expert |
| `load_vlm_weights` | 控制是否加载预训练 VLM 参数 |
| `attention_mode` | 控制 Transformer 注意力的实现方式 |
| `num_expert_layers` | 控制 Action Expert 的 Transformer 深度 |
| `num_vlm_layers` | 控制使用的 VLM Transformer 层数 |
| `self_attn_every_n_layers` | 控制 Expert 与 VLM 之间自注意力模块的配置间隔 |
| `expert_width_multiplier` | 控制 Action Expert 的隐藏维度相对于 VLM 的比例 |
| `device` | 指定模型加载设备，未指定时使用 `auto` |

### 状态与动作映射层

```
self.state_proj = nn.Linear(
    self.config.max_state_dim,
    self.vlm_with_expert.config.text_config.hidden_size
)

self.action_in_proj = nn.Linear(
    self.config.max_action_dim,
    self.vlm_with_expert.expert_hidden_size
)

self.action_out_proj = nn.Linear(
    self.vlm_with_expert.expert_hidden_size,
    self.config.max_action_dim
)
```

| Module | 输入维度 | 输出维度 | 作用 |
|---|---|---|---|
| `state_proj` | `max_state_dim` | `VLM hidden_size` | 将机器人状态映射到 VLM 隐藏空间 |
| `action_in_proj` | `max_action_dim` | `expert_hidden_size` | 将动作映射到 Expert 隐藏空间 |
| `action_out_proj` | `expert_hidden_size` | `max_action_dim` | 将 Expert 特征映射回动作空间 |

### 流匹配时间处理

```
self.action_time_mlp_in = nn.Linear(
            self.vlm_with_expert.expert_hidden_size * 2, 
            self.vlm_with_expert.expert_hidden_size
        )
self.action_time_mlp_out = nn.Linear(
            self.vlm_with_expert.expert_hidden_size, 
            self.vlm_with_expert.expert_hidden_size
        )
```

| Module | 输入维度 | 输出维度 | 作用 |
|---|---|---|---|
| `action_time_mlp_in` | `2 × expert_hidden_size` | `expert_hidden_size` | 融合动作特征与时间条件特征 |
| `action_time_mlp_out` | `expert_hidden_size` | `expert_hidden_size` | 进一步映射时间条件特征 |

### 特殊图像 token 获取

```
self.fake_image_token = self.vlm_with_expert.processor.tokenizer.fake_image_token_id
self.global_image_token = self.vlm_with_expert.processor.tokenizer.global_image_token_id
```

从 vlm 的 tokenizer 中读取

+ `fake_image` 占位图像 id
+ `global_image` 全局图像 id

### 构造图像 token 序列

```
self.global_image_start_token = torch.tensor(
    [self.fake_image_token, self.global_image_token], dtype=torch.long
)
```

将上一步得到的两个图像 id 合并成 tensor

### Compile 优化

```
# Compile model if requested
if config.compile_model:
    self.sample_actions = torch.compile(self.sample_actions, mode=config.compile_mode)  # type: ignore[method-assign]
    self.forward = torch.compile(self.forward, mode=config.compile_mode)  # type: ignore[method-assign]
```

启用 compile 模式以将推理和采样编译优化提升性能

## forward 

```
def forward(
    self, images, img_masks, lang_tokens, lang_masks, 
    state, actions, noise=None, time=None
) -> Tensor:
```

前向过程,输入

+ `images` 图像
+ `img_masks` 图像掩码
+ `lang_tokens` 语言 token
+ `lang_masks` 语言掩码
+ `state` 机器人状态
+ `actions` 真实动作序列

通过构造真实动作序列的向量场,和动作专家推理得到的向量场比较进行模仿学习

### 噪声和时间步初始化

```
if noise is None:
    noise = self.sample_noise(actions.shape, actions.device)

if time is None:
    time = self.sample_time(actions.shape[0], actions.device)
```

初始化一对 `noise` 和 `time` 用于 flowmatching 生成动作序列

### 构造 FlowMatching batch

```
x_t, u_t, _ = make_flow_matching_inputs(actions, noise, time, convention=FlowConvention.NOISE_AT_ONE)
```

通过前面构造的 `noise` 和 `time`,丢进流匹配中计算各个时间步下的动作状态和向量场

### 编码 prefix VLM输入序列

```
prefix_embs, prefix_pad_masks, prefix_att_masks = self.embed_prefix(
    images, img_masks, lang_tokens, lang_masks, state=state
)
```

将所有信息整合成为 VLM 可识别的 embedding 序列

### 编码 suffix 带噪动作和时间序列

```
suffix_embs, suffix_pad_masks, suffix_att_masks = self.embed_suffix(x_t, time)
```

调用 `embed_suffix`,将流匹配中间状态的动作 `x_t` 和时间 `time` 转换为动作专家输入

### 构造掩码

```
pad_masks = torch.cat([prefix_pad_masks, suffix_pad_masks], dim=1)
att_masks = torch.cat([prefix_att_masks, suffix_att_masks], dim=1)
att_2d_masks = make_att_2d_masks(pad_masks, att_masks)
```

构造有效性掩码和注意力分组信息,并将其转为二维

### VLM + 动作专家 前向推理

```
position_ids = torch.cumsum(pad_masks, dim=1) - 1
(_, suffix_out), _ = self.vlm_with_expert.forward(
    attention_mask=att_2d_masks,
    position_ids=position_ids,
    past_key_values=None,
    inputs_embeds=[prefix_embs, suffix_embs],
    use_cache=False,
)
suffix_out = suffix_out[:, -self.config.chunk_size :]
```

调用 VLM + 动作专家模型推理,提取动作序列中的一个 chunk 大小

### 转换精度并预测向量场

[原文](../../VLA/smolvla.md#43-实现细节)

```
suffix_out = suffix_out.to(dtype=torch.float32)
v_t = self.action_out_proj(suffix_out)
losses = F.mse_loss(u_t, v_t, reduction="none")
return losses
```

将 transformer 输出精度转为 float32
随后通过 init 中的线性层将动作专家隐藏特征转至动作维度
将模仿学习的向量场和推理得到的向量场进行误差计算,并返回 `loss` 用于学习

## sample_actions 

```
def sample_actions(
    self,
    images,
    img_masks,
    lang_tokens,
    lang_masks,
    state,
    noise=None,
    **kwargs: Unpack[RTCActionSelectKwargs],
) -> Tensor:
```

推理阶段入口,依据图像\语言指令和机器人状态生成一段未来的动作序列

### 噪声生成

```
bsize = state.shape[0]
device = state.device

if noise is None:
    actions_shape = (bsize, self.config.chunk_size, self.config.max_action_dim)
    noise = self.sample_noise(actions_shape, device)
else:
    noise = noise.to(device=device, dtype=torch.float32)
```

构建一个噪声序列 (B, C, D)

其中 B 代表一个 batch_size

C 代表噪声动作块长度

D 代表一个动作是几维的,即电机个数

### 编码 prefix 序列

```
prefix_embs, prefix_pad_masks, prefix_att_masks = self.embed_prefix(
    images, img_masks, lang_tokens, lang_masks, state=state
)
prefix_att_2d_masks = make_att_2d_masks(prefix_pad_masks, prefix_att_masks)
prefix_position_ids = torch.cumsum(prefix_pad_masks, dim=1) - 1
```

### 计算 prefix KV Cache

```
_, past_key_values = self.vlm_with_expert.forward(
    attention_mask=prefix_att_2d_masks,
    position_ids=prefix_position_ids,
    past_key_values=None,
    inputs_embeds=[prefix_embs, None],
    use_cache=self.config.use_cache,
)
```

调用 VLM + 动作专家的联合模型,冻结动作专家输入,只保留VLm 输入,对 VLM 信息进行前向计算,并生成 `past_key_value` 即 prefix 的 KV Cache

只计算一次,在后续去噪过程中可以重复使用

### 欧拉推理逐步生成动作

```
num_steps = self.config.num_steps

return euler_integrate(
    lambda input_x_t, current_timestep: self.denoise_step(
        x_t=input_x_t,
        prefix_pad_masks=prefix_pad_masks,
        past_key_values=past_key_values,
        timestep=current_timestep,
    ),
    noise,
    num_steps,
    rtc_processor=self.rtc_processor,
    rtc_enabled=self._rtc_enabled(),
    inference_delay=kwargs.get("inference_delay"),
    prev_chunk_left_over=kwargs.get("prev_chunk_left_over"),
    execution_horizon=kwargs.get("execution_horizon"),
)
```

其中 Lambda 表达式定义每一次积分所需要的[去噪函数](VLAFlowMatching.md#denoise_step),每一次传入

+ `input_x_t` 当前时刻状态
+ `current_timestep` 流匹配时间步
+ `past_key_values` 计算好的KV Cache
+ `prefix_pad_masks` 有效 token 掩码

在给定时间步下逐渐积分得到预测动作序列

## denoise_step

```
def denoise_step(
    self,
    prefix_pad_masks,
    past_key_values,
    x_t,
    timestep,
):
```

### 编码 suffix 序列

```
suffix_embs, suffix_pad_masks, suffix_att_masks = self.embed_suffix(x_t, timestep)

suffix_len = suffix_pad_masks.shape[1]
batch_size = prefix_pad_masks.shape[0]
prefix_len = prefix_pad_masks.shape[1]
```

### 构造对应注意力掩码

```
prefix_pad_2d_masks = prefix_pad_masks[:, None, :].expand(batch_size, suffix_len, prefix_len)

suffix_att_2d_masks = make_att_2d_masks(suffix_pad_masks, suffix_att_masks)
full_att_2d_masks = torch.cat([prefix_pad_2d_masks, suffix_att_2d_masks], dim=2)
prefix_offsets = torch.sum(prefix_pad_masks, dim=-1)[:, None]
position_ids = prefix_offsets + torch.cumsum(suffix_pad_masks, dim=1) - 1
```

### 动作专家前向计算

```
outputs_embeds, _ = self.vlm_with_expert.forward(
attention_mask=full_att_2d_masks,
position_ids=position_ids,
past_key_values=past_key_values,
inputs_embeds=[None, suffix_embs],
use_cache=self.config.use_cache,
)
```

### 提取动作专家输出并预测向量场

```
if past_key_values is not None:
    # Self-attention layers append suffix K/V in place; restore the prefix for the next step.
    for layer in past_key_values.layers:
        layer.crop(prefix_len - layer.get_seq_length())
suffix_out = outputs_embeds[1]
suffix_out = suffix_out[:, -self.config.chunk_size :]
suffix_out = suffix_out.to(dtype=torch.float32)
v_t = self.action_out_proj(suffix_out)
return v_t
```