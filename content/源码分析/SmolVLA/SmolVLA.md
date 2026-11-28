# SmolVLA

## 代码架构

SmolVLAPolicy 
├── Configuration（模型配置）
│   ├── SmolVLAConfig
│   │   └── 定义模型结构、输入输出及推理参数
│   ├── Input Features（输入特征）
│   │   ├── Camera Features
│   │   │   └── 定义相机图像的名称、形状及数量
│   │   ├── State Features
│   │   │   └── 定义机器人本体状态的维度和类型
│   │   └── Language Features
│   │       └── 定义语言任务指令的输入格式
│   ├── Output Features（输出特征）
│   │   └── Action Features
│   │       └── 定义机器人动作向量的维度和含义
│   ├── Model Architecture Parameters（网络结构参数）
│   │   ├── VLM Layers
│   │   │   └── 配置视觉语言模型的 Transformer 层数
│   │   ├── Action Expert Layers
│   │   │   └── 配置动作专家网络的 Transformer 层数
│   │   └── Hidden Dimensions
│   │       └── 配置模型各模块的隐藏特征维度
│   └── Inference Parameters（推理参数）
│       ├── Chunk Size
│       │   └── 每次预测的动作序列长度
│       ├── Num Action Steps
│       │   └── 每次从动作块中选取的执行步数
│       ├── Flow Matching Steps
│       │   └── 从噪声生成动作所需的积分迭代步数
│       └── KV Cache Config
│           └── 配置注意力 Key / Value 缓存机制
│
├── Preprocessor（输入预处理）
│   ├── Observation Mapping
│   │   └── 将机器人原始观测映射到模型输入字段
│   ├── Image Processing
│   │   ├── Image Resize / Padding
│   │   │   └── 调整图像尺寸并进行必要的填充
│   │   ├── Image Normalization
│   │   │   └── 将图像像素转换到模型要求的数值范围
│   │   └── Image Mask
│   │       └── 标记有效图像区域及视觉输入
│   ├── State Processing
│   │   ├── State Normalization
│   │   │   └── 根据训练统计量对机器人状态归一化
│   │   └── State Padding
│   │       └── 将状态向量补齐到模型要求的维度
│   └── Language Processing
│       ├── Tokenization
│       │   └── 将自然语言指令转换为 Token IDs
│       └── Attention Mask
│           └── 标记有效语言 Token 和 Padding Token
│
├── SmolVLAPolicy（策略模型）
│   ├── VLAFlowMatching（核心动作生成模型）
│   │   │
│   │   ├── SmolVLMWithExpertModel（底层网络架构）
│   │   │   ├── Vision Encoder
│   │   │   │   └── SigLIP：提取图像中的视觉特征
│   │   │   ├── Vision-Language Backbone
│   │   │   │   └── SmolVLM / SmolLM2：处理视觉与语言上下文
│   │   │   └── Action Expert Transformer
│   │   │       ├── Self-Attention
│   │   │       │   └── 建模动作序列内部的时序关系
│   │   │       ├── Cross-Attention
│   │   │       │   └── 利用 VLM 提供的上下文条件
│   │   │       └── Feed Forward Network
│   │   │           └── 对 Transformer 特征进行非线性变换
│   │   │
│   │   ├── Embedding Modules（特征投影模块）
│   │   │   ├── state_proj
│   │   │   │   └── 将机器人状态映射到模型隐藏维度
│   │   │   ├── action_in_proj
│   │   │   │   └── 将带噪动作映射到 Expert 隐藏维度
│   │   │   ├── action_out_proj
│   │   │   │   └── 将 Expert 输出映射回动作维度
│   │   │   ├── action_time_mlp_in
│   │   │   │   └── 融合动作特征与时间嵌入的输入映射
│   │   │   └── action_time_mlp_out
│   │   │       └── 将融合特征映射到 Expert 隐藏维度
│   │   │
│   │   ├── Prefix Encoding（条件信息编码）
│   │   │   ├── Image Embedding
│   │   │   │   └── 将相机图像转换为视觉 Token
│   │   │   ├── Language Embedding
│   │   │   │   └── 将语言 Token 转换为语义特征
│   │   │   ├── State Embedding
│   │   │   │   └── 将机器人状态转换为状态特征
│   │   │   └── Prefix Attention Mask
│   │   │       └── 控制 Prefix 内部的注意力连接关系
│   │   │
│   │   ├── Suffix Encoding（动作信息编码）
│   │   │   ├── Noisy Action Embedding
│   │   │   │   └── 对当前带噪动作序列进行特征映射
│   │   │   ├── Time Embedding
│   │   │   │   └── 编码 Flow Matching 当前时间步
│   │   │   └── Action-Time Fusion
│   │   │       └── 融合动作特征与时间特征
│   │   │
│   │   ├── Attention Mechanism（注意力机制）
│   │   │   ├── Prefix / Suffix Attention
│   │   │   │   └── 建立环境条件与动作 Token 之间的信息交互
│   │   │   ├── Position IDs
│   │   │   │   └── 为有效 Token 分配序列位置索引
│   │   │   └── KV Cache
│   │   │       └── 缓存 Prefix 的 Key / Value，避免重复计算
│   │   │
│   │   ├── Training（训练流程）
│   │   │   ├── Noise Sampling
│   │   │   │   └── 采样高斯随机噪声
│   │   │   ├── Time Sampling
│   │   │   │   └── 随机采样 Flow Matching 时间步
│   │   │   ├── Flow Matching Inputs
│   │   │   │   └── 构造带噪动作及其目标速度
│   │   │   ├── Velocity Prediction
│   │   │   │   └── 预测当前时间步的动作速度场
│   │   │   └── MSE Loss
│   │   │       └── 计算预测速度与目标速度之间的误差
│   │   │
│   │   └── Inference（推理流程）
│   │       ├── sample_actions()
│   │       │   └── 动作生成入口，初始化噪声并组织推理过程
│   │       ├── Prefix KV Cache
│   │       │   └── 计算并缓存视觉语言条件特征
│   │       ├── denoise_step()
│   │       │   └── 执行一次动作去噪及速度预测
│   │       ├── Velocity Prediction
│   │       │   └── 根据当前动作和时间步预测速度
│   │       ├── Euler Integration
│   │       │   └── 根据预测速度迭代更新动作状态
│   │       └── Action Chunk Generation
│   │           └── 输出完整的连续动作序列
│   │
│   ├── Action Queue（动作队列）
│   │   ├── Action Chunk Buffer
│   │   │   └── 缓存模型生成的动作块
│   │   ├── Action Step Selection
│   │   │   └── 从动作块中取出当前需要执行的动作
│   │   └── Queue Reset
│   │       └── 清空队列，重置动作执行状态
│   │
│   └── Policy Interface（策略接口）
│       ├── select_action()
│       │   └── 获取当前动作，必要时触发新一轮动作生成
│       └── reset()
│           └── 重置策略内部状态
│
├── Postprocessor（输出后处理）
│   ├── Action Unnormalization
│   │   └── 将归一化动作恢复到原始数值尺度
│   ├── Action Feature Mapping
│   │   └── 将动作向量映射到机器人关节或控制字段
│   └── Action Output Formatting
│       └── 转换为机器人接口要求的输出格式
│
└── Robot Controller（机器人运行控制层）
    ├── Observation Acquisition
    │   ├── RGB Cameras
    │   │   └── 获取机器人周围环境的视觉图像
    │   ├── Robot State
    │   │   └── 获取关节位置、夹爪状态等本体信息
    │   └── Task Instruction
    │       └── 提供当前任务的自然语言描述
    ├── Action Conversion
    │   └── 将策略输出转换为底层机器人控制指令
    ├── Action Execution
    │   └── 将动作指令发送给机器人执行
    ├── Action Chunk Scheduling
    │   └── 管理动作块的执行顺序和控制频率
    ├── Async Inference / RTC (Optional)
    │   └── 协调模型推理与动作执行，处理动作块衔接
    └── Next Observation
        └── 采集执行后的新观测，进入下一轮闭环推理
