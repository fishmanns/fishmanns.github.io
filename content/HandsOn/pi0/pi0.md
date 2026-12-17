# models-pi0-in-pytorch.py

## Class PI0Pytorch

### init

```
def __init__(self, config):
    super().__init__()
    self.config = config
    self.pi05 = config.pi05

    paligemma_config = _gemma.get_config(config.paligemma_variant)
    action_expert_config = _gemma.get_config(config.action_expert_variant)

    self.paligemma_with_expert = PaliGemmaWithExpertModel(
        paligemma_config,
        action_expert_config,
        use_adarms=[False, True] if self.pi05 else [False, False],
        precision=config.dtype,
    )
```

通过 `config` 配置 `PaliGemma` 语言模型和动作专家 

```
self.action_in_proj = nn.Linear(config.action_dim, action_expert_config.width)
self.action_out_proj = nn.Linear(action_expert_config.width, config.action_dim)
```

配置动作噪声映射至隐藏层输入,隐藏层映射流匹配输出

```
if self.pi05:
    self.time_mlp_in = nn.Linear(action_expert_config.width, action_expert_config.width)
    self.time_mlp_out = nn.Linear(action_expert_config.width, action_expert_config.width)
else:
    self.state_proj = nn.Linear(config.action_dim, action_expert_config.width)
    self.action_time_mlp_in = nn.Linear(2 * action_expert_config.width, action_expert_config.width)
    self.action_time_mlp_out = nn.Linear(action_expert_config.width, action_expert_config.width)
```

如果 `pi0.5` 单独生成一个时间向量在各个隐藏层间用于归一化

`pi0` 将当时状态也映射成一个隐藏层状态,拼接后得到 2*隐藏层状态进入模型

```
        torch.set_float32_matmul_precision("high")
        if config.pytorch_compile_mode is not None:
            self.sample_actions = torch.compile(self.sample_actions, mode=config.pytorch_compile_mode)

        # Initialize gradient checkpointing flag
        self.gradient_checkpointing_enabled = False

        msg = "transformers_replace is not installed correctly. Please install it with `uv pip install transformers==4.53.2` and `cp -r ./src/openpi/models_pytorch/transformers_replace/* .venv/lib/python3.11/site-packages/transformers/`."
        try:
            from transformers.models.siglip import check

            if not check.check_whether_transformers_replace_is_installed_correctly():
                raise ValueError(msg)
        except ImportError:
            raise ValueError(msg) from None
```
