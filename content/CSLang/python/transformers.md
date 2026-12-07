# Transformers

## 加载模型

### 加载裸模型/任务头模型

`AutoConfig` 类定义了模型架构,一个模型架构和对应的预训练参数对应,通过 AutoConfig 加载可以只使用其架构,保证各权重随机

```
config = AutoConfig.from_pretrained(model_id)
model = AutoModelForCausalLM.from_config(config)
or 
model = AutoModel.from_config(config)
```

### 加载预训练裸模型

`AutoModel` 类给出裸模型加载,此时 input token 经过注意力层后输出  embedding 间的隐藏状态,隐藏状态对应 embedding 的维度,需要加入对应层转换才能完成诸如预测 token 等任务

### 加载预训练带任务头模型

使用自带的 `AutoModelFor` 类完成模型加载,类名给出模型任务,可以使用同一个模型对应不同任务,也能针对某一个任务使用不同模型,例如

```
model = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-2-7b-hf")
model = AutoModelForSequenceClassification.from_pretrained("meta-llama/Llama-2-7b-hf")
```

```
model = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-2-7b-hf")
model = AutoModelForCausalLM.from_pretrained("mistralai/Mistral-7B-v0.1")
```

### 可用参数

`offload_folder: string`,指定一个模型过大时将部分权重卸载的位置

`max_memory: dict[string, string]`,指定cpu/gpu上设备填充上限 

`dtype: torch.dtype`,覆盖 config 中的权重类型

---

## 多模态处理器

`AutoProcesser` 类指定了一个多模态处理器.多模态输入需要一个预处理器

使用 `from_pretracined(config)` 加载

---

## 缓存

`DynamicCache` 类提供缓存管理

`StaticCache` 类同样提供缓存管理,和 `DynamicCache` 不同的是,一个随缓存动态增长,一个限制了缓存最大空间

