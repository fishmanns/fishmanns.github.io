# SmolVLAPolicy 架构

[原文](../../VLA/smolvla.md)

- **Configuration（模型配置）**
    
    - SmolVLAConfig：定义模型结构、输入输出及推理参数
        
    - Input / Output Features：定义相机、机器人状态、语言和动作特征
        
    - Model Parameters：配置 VLM、Action Expert 层数及隐藏维度
        
    - Inference Parameters：配置 Chunk Size、Flow Matching Steps 和 KV Cache
        
- **Preprocessor（输入预处理）**
    
    - Observation Mapping：映射机器人原始观测
        
    - Image Processing：图像缩放、填充及归一化
        
    - State Processing：机器人状态归一化及维度补齐
        
    - Language Processing：语言 Tokenization 及 Attention Mask
        
- **SmolVLAPolicy（策略模型）**
    
    - **[[VLAFlowMatching(核心动作生成模型)]]** 
        
        - [[SmolVLMWithExpertModel]]：视觉语言主干与动作专家网络
            
            - Vision Encoder（SigLIP）
                
            - Vision-Language Backbone（SmolVLM / SmolLM2）
                
            - Action Expert Transformer
                
        - Embedding Modules：状态、动作及时间特征投影
            
        - Prefix Encoding：编码图像、语言和机器人状态
            
        - Suffix Encoding：编码带噪动作及时间步
            
        - Attention Mechanism：Prefix / Suffix Attention、KV Cache
            
        - Training：噪声采样、速度预测及 MSE Loss
            
        - Inference：动作采样、速度预测及 Euler Integration
            
    - **Action Queue（动作队列）**
        
        - Action Chunk Buffer：缓存预测动作块
            
        - Action Step Selection：选择当前执行动作
            
    - **Policy Interface（策略接口）**
        
        - select_action()：获取当前动作，必要时触发推理
            
        - reset()：重置策略内部状态
            
- **Postprocessor（输出后处理）**
    
    - Action Unnormalization：动作反归一化
        
    - Action Feature Mapping：动作维度映射
        
    - Action Output Formatting：输出格式转换
        
- **Robot Controller（机器人运行控制层）**
    
    - Observation Acquisition：获取图像、机器人状态及任务指令
        
    - Action Execution：执行模型预测的机器人动作
        
    - Action Chunk Scheduling：管理动作块执行顺序及控制频率
        
    - Async Inference / RTC：协调异步推理与动作执行
        
    - Next Observation：获取下一时刻观测，形成闭环控制