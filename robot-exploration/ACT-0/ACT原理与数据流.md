# ACT 原理与数据流

> 2026-12-03 整理。原版 ACT 与面向擦拭任务的教学适配明确区分。相关：[[P01擦拭任务工程方案]]、[[CVAE潜变量建模]]、[[Transformer与Attention]]。

## 1. 行为克隆与动作分块

ACT = Action Chunking with Transformers。它通过专家示范监督学习策略，不依赖强化学习奖励或显式动力学优化。普通单步 BC 学习 $o_t\mapsto a_t$；ACT 学习：

$$\hat A_t=\pi_\theta(o_t,z)=[\hat a_{t|t},\ldots,\hat a_{t+K-1|t}].$$

$o_t$ 是当前观测，$K$ 是预测步数。若策略采样频率为 $f$，预测覆盖约 $K/f$ 秒；首末采样点间隔为 $(K-1)/f$。30 Hz、K=30 约为 1 秒的动作窗口。Chunk 长度与每次执行的步数不是同一个参数。并行输出轨迹可学习动作关联，减少逐步独立预测造成的累积误差，但不保证闭环稳定或泛化。

## 2. 架构：两个 Encoder，不是四个顺序串联模块

原版 ACT 是条件变分自编码器（CVAE）式的策略。训练时，CVAE Encoder 从当前关节状态与未来专家动作编码出高斯分布参数，采样 z；策略网络从图像、状态和 z 生成动作。CVAE Decoder 实际包含视觉 backbone、策略 Transformer Encoder、Transformer Decoder 和动作头。

~~~mermaid
flowchart TD
    A[未来专家动作] --> E1[CVAE Encoder]
    Q[当前机器人状态] --> E1
    E1 --> Z[均值 方差 重参数化 z]
    I[当前 RGB 图像] --> R[ResNet18 特征图]
    R --> T[视觉 Token]
    Q --> P[状态 Linear]
    Z --> L[潜变量 Linear]
    T --> E2[策略 Transformer Encoder]
    P --> E2
    L --> E2
    E2 --> D[Transformer Decoder]
    K[可学习 Action Queries] --> D
    D --> H[Action Head]
    H --> O[未来 K 步动作]
    O --> Loss[L1 重建损失 加 KL]
    A --> Loss
    Z --> Loss
~~~

图中最后一条 z 到 Loss 的连接仅表示潜变量分支参与训练；实际 KL 由均值和 logvar 计算，不是由单次采样 z 直接计算。

| 模块 | 输入 | 输出 |
|---|---|---|
| ResNet18 backbone | RGB | 空间特征图 |
| CVAE Encoder | 专家动作序列、当前状态 | μ、logvar，采样 z |
| 策略 Transformer Encoder | 视觉、状态、z Token | 融合特征 Memory |
| Transformer Decoder | Memory、动作查询位置 | K 个动作特征 |
| Action Head | 动作特征 | K 个物理动作（通常为归一化值） |

## 3. 教学张量维度

示例：B=8，双相机 640×480，7 自由度单臂，动作 XY 维度 2，K=30，hidden dim=512，latent dim=32，8 个注意力头。原版 ACT 使用双臂目标关节位置（参考实现 14 维），以下不是原版固定配置。

| 阶段 | shape |
|---|---|
| images | [8,2,3,480,640] |
| q | [8,7] |
| expert_actions | [8,30,2] |
| CVAE 输入（CLS+状态+动作） | [8,32,512] |
| μ、logvar、z | 各 [8,32] |
| 单相机 ResNet 输出 | [8,512,15,20] |
| 双相机视觉 Token | [8,600,512] |
| 加入 q、z Token | [8,602,512] |
| 策略 Encoder Memory | [8,602,512] |
| Decoder output | [8,30,512] |
| Action Head | [8,30,2] |

## 4. 训练与推理

| 模块 | 训练 | 推理 |
|---|---|---|
| ResNet18 | 是 | 是 |
| CVAE Encoder | 是 | 否 |
| z | 从后验重参数化采样 | 原版取标准正态先验均值，全零 |
| 策略 Transformer Encoder | 是 | 是 |
| Transformer Decoder / Action Head | 是 | 是 |
| Loss / Backward / optimizer | 是 | 否 |
| 发送动作到控制器 | 离线训练不需要 | 是 |

**常见误解：推理时不是只剩 Transformer Decoder；去掉的是 CVAE Encoder。** ResNet 是编码图像特征，不是解码图像；CVAE Encoder 编码专家动作与状态，不是直接解码示教信息；整个条件策略负责根据观测及 z 重建/预测动作。

损失（完整有效 Chunk 的教学表示）：

$$L=L_{\mathrm{L1}}+\beta D_{\mathrm{KL}}(q_\phi(z\mid A,q)\Vert \mathcal N(0,I)).$$

$$L_{\mathrm{L1}}=\frac1{BKd_a}\sum_{b,k,j}|\hat A_{bkj}-A_{bkj}|.$$

训练时对 Episode 尾部 padding 使用 mask；视觉骨干是否更新取决于是否冻结，原版支持训练骨干并设置单独学习率。

~~~python
model.train()
for batch in dataloader:
    pred, mu, logvar = model(batch["images"], batch["qpos"], batch["actions"])
    l1 = (pred - batch["actions"]).abs().mean()  # 仅完整有效 chunk
    kl = -0.5 * (1 + logvar - mu.square() - logvar.exp()).sum(-1).mean()
    loss = l1 + 10.0 * kl
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()

model.eval()
with torch.inference_mode():
    pred, _, _ = model(images, q, actions=None)  # z=0
~~~

这里 beta=10 为示例，代码为教学片段，需模型、数据和归一化等配套实现。

## 5. Temporal Ensembling（时间集成）

每个策略周期可重新预测 K 步。对目标时刻 t，融合不同预测起点所给出的同一时刻动作：
$$a_t=\frac{\sum_i w_i\hat a_{t|s_i}}{\sum_i w_i},\quad w_i=e^{-mi}.$$
原版参考实现按预测由旧到新的顺序索引 i，因此较早的预测权重更高（m>0）。不要把它误解成对相邻时间点直接取平均。若改用新预测权重更高，应标记为工程变体。只融合有效、时间对齐、同坐标系的预测；控制层还需独立限速和安全约束。它不是 MPC：没有在线约束优化。

## 6. 源码入口

- [detr_vae.py](https://github.com/tonyzhaozh/act/blob/main/detr/models/detr_vae.py)：整体 forward、CVAE、动作头。
- [policy.py](https://github.com/tonyzhaozh/act/blob/main/policy.py)：L1、KL、训练与推理。
- [imitate_episodes.py](https://github.com/tonyzhaozh/act/blob/main/imitate_episodes.py)：训练、评估与时间集成。
- [ACT 论文](https://arxiv.org/abs/2304.13705)
