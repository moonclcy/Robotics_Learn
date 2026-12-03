# Transformer 与 Attention

> 2026-12-03；结合 ACT_0提问的自注意力、Encoder/Decoder 区分。相关 [[ResNet18视觉编码]]、[[CVAE潜变量建模]]。

## 1. Token 与位置编码

Token 是一个特征向量，不一定是文字或图像 patch。示例双相机各 300 个 512 维视觉 Token，关节状态经 Linear(7,512)、潜变量经 Linear(32,512) 各形成 1 个 Token。总输入 [B,602,512]。

Attention 本身没有固有顺序概念，需显式位置编码。正弦位置编码：
$$PE(p,2i)=\sin(p/10000^{2i/d}),\quad PE(p,2i+1)=\cos(p/10000^{2i/d}).$$
视觉使用二维行列位置编码，原版 ACT 的 q、z 使用可学习的位置向量。图像位置编码并不是相机外参或三维坐标。

## 2. QKV 与自注意力

对于输入 $X\in\mathbb R^{N\times d}$，线性投影 $Q=XW_Q,\ K=XW_K,\ V=XW_V$：
$$\operatorname{Attention}(Q,K,V)=\operatorname{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}\right)V.$$
Q 是查询，K 用于匹配，V 是被加权的信息。softmax 沿 key 维度计算，每行权重和为1；缩放降低高维点积幅度。示例某 query 对污渍、抹布、状态的权重为 [0.25,0.65,0.10]，则输出 $0.25V_1+0.65V_2+0.10V_3$。数字仅教学假设，真实 token 并非人工定义的物体。

~~~python
import math
import torch
import torch.nn as nn

def attention(Q, K, V):
    scores = Q @ K.transpose(-2, -1) / math.sqrt(Q.shape[-1])
    weights = torch.softmax(scores, dim=-1)
    return weights @ V

X = torch.randn(8, 602, 512)
Wq, Wk, Wv = (nn.Linear(512, 512) for _ in range(3))
out = attention(Wq(X), Wk(X), Wv(X)) # [8,602,512]
~~~

单头 score=[B,602,602]。多头 attention 将模型维度分配到多个投影子空间：512/8=64 每头；score=[B,8,602,602]。各头输出拼接，再经 Linear。各头不保证具有可解释物理意义。

~~~python
mha = nn.MultiheadAttention(512, 8, batch_first=True)
out, weights = mha(X, X, X, need_weights=True)
~~~

## 3. Encoder Layer

Encoder 中自注意力让各 Token 交换信息，FFN 独立变换每个 Token，残差连接与 LayerNorm 帮助优化。典型 post-norm：
$$X'=\operatorname{LN}(X+\operatorname{MHA}(X)),\quad
Y=\operatorname{LN}(X'+\operatorname{FFN}(X')).$$
FFN 示例 512→2048→512，中间 ReLU。真实实现还包括 dropout。

~~~python
class EncoderLayer(nn.Module):
    def __init__(self):
        super().__init__()
        self.attn = nn.MultiheadAttention(512, 8, batch_first=True)
        self.ffn = nn.Sequential(nn.Linear(512, 2048), nn.ReLU(), nn.Linear(2048, 512))
        self.norm1 = nn.LayerNorm(512)
        self.norm2 = nn.LayerNorm(512)
    def forward(self, x):
        y, _ = self.attn(x, x, x)
        x = self.norm1(x + y)
        return self.norm2(x + self.ffn(x))
~~~

堆叠多个层构成 Transformer Encoder。ACT 策略 Encoder 输出 Memory=[B,602,512]；它是当前观测的融合特征，不是过去 602 帧的机器人记忆。

## 4. Decoder：Action Queries、Self-Attention、Cross-Attention

**自注意力不是只用于 Encoder。** ACT 的 CVAE Encoder、策略 Encoder 均使用自注意力；Decoder 也包含动作槽位之间的自注意力，并通过交叉注意力从 Encoder Memory 获取信息。

| 类型 | Q | K/V | 作用 |
|---|---|---|---|
| Encoder self | 观测 token | 同一观测 token | 多模态融合 |
| CVAE Encoder self | CLS/状态/动作 | 同一序列 | 潜变量编码 |
| Decoder self | 动作槽位 | 同一动作槽位 | 未来动作之间交互 |
| Decoder cross | 动作槽位 | Encoder Memory | 根据观测生成动作 |

Action Query 是可训练的位置向量，不是初始轨迹或专家标签。K=30 时有 30 个 512 维 Query，对应 30 个相对时间槽位。原版 DETR 风格实现以零内容 tgt 初始化，把学习到的 Query 位置向量加到各层注意力相关 Q/K 输入中。教学简化可以直接用 Query 作为 tgt，但不等价于逐层位置注入。

Cross-Attention 中 score 单头为 [B,30,602]；与 V 相乘后输出 [B,30,512]。Decoder Layer 依次进行 self-attention、cross-attention 和 FFN，均伴随残差及归一化。

~~~python
queries = nn.Embedding(30, 512)
tgt = queries.weight.unsqueeze(0).expand(8, -1, -1)
memory = torch.randn(8, 602, 512)
cross = nn.MultiheadAttention(512, 8, batch_first=True)
out, _ = cross(tgt, memory, memory)
# [8,30,512]
~~~

ACT 是非自回归生成：不必将 a0 作为输入再生成 a1；动作槽位可以双向自注意力，不需要自回归因果 mask。一次 forward 并行输出 K 个动作。Action Head 将每个 512 维特征映射到 2 维 XY（本项目示例），归一化输出需反归一化。

## 5. 策略网络教学实现（与 CVAE 笔记配套）

~~~python
from torchvision.models import resnet18, ResNet18_Weights
# ACTVAEEncoder 见 CVAE潜变量建模.md
class SimpleACT(nn.Module):
    def __init__(self):
        super().__init__()
        r = resnet18(weights=ResNet18_Weights.DEFAULT)
        self.backbone = nn.Sequential(*list(r.children())[:-2])
        self.image_proj = nn.Conv2d(512, 512, 1)
        self.vae_encoder = ACTVAEEncoder()
        self.state_proj = nn.Linear(7, 512)
        self.latent_proj = nn.Linear(32, 512)
        self.obs_pos = nn.Parameter(torch.randn(1, 602, 512) * .02)
        enc = nn.TransformerEncoderLayer(512, 8, 2048, batch_first=True)
        self.encoder = nn.TransformerEncoder(enc, 4)
        dec = nn.TransformerDecoderLayer(512, 8, 2048, batch_first=True)
        self.decoder = nn.TransformerDecoder(dec, 7)
        self.queries = nn.Embedding(30, 512)
        self.action_head = nn.Linear(512, 2)

    def forward(self, images, q, actions=None, is_pad=None):
        B = q.shape[0]
        if actions is not None:
            z, mu, logvar = self.vae_encoder(q, actions, is_pad)
        else:
            z = q.new_zeros(B, 32)
            mu = logvar = None
        vis = []
        for i in range(images.shape[1]):
            f = self.image_proj(self.backbone(images[:, i]))
            vis.append(f.flatten(2).transpose(1, 2))
        tokens = torch.cat([
            self.latent_proj(z).unsqueeze(1),
            self.state_proj(q).unsqueeze(1), *vis
        ], dim=1)
        memory = self.encoder(tokens + self.obs_pos)
        tgt = self.queries.weight.unsqueeze(0).expand(B, -1, -1)
        return self.action_head(self.decoder(tgt, memory)), mu, logvar
~~~

仅用于固定双相机640×480、30步、7维状态、2维动作的学习；位置编码、query 处理、Frozen BatchNorm 等与原版不同。尚未运行验证，也未包括完整归一化、训练/验证数据接口。原版多个14维假设需要同时修改，不能只改 Action Head。

## 参考
- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [ACT transformer.py](https://github.com/tonyzhaozh/act/blob/main/detr/models/transformer.py)
- [ACT detr_vae.py](https://github.com/tonyzhaozh/act/blob/main/detr/models/detr_vae.py)
