# CVAE 潜变量建模

> 2026-12-03；相关 [[ACT原理与数据流]]、[[Transformer与Attention]]。

## 1. 动机：多种合理示范

相同污渍和机器人状态下，向左/向右擦拭都可能正确。MSE 确定性回归趋向条件均值，可能预测不动；L1 通常趋向条件中位数，也不保证选到有效模式。CVAE 旨在学习条件动作分布，不保证原版 z=0 推理能选择所有模式。

## 2. AE → VAE → CVAE

AE（Autoencoder，自编码器）：$z=E(A),\ \hat A=D(z)$，通过重建损失学习压缩表示。示例 30×2 轨迹展开 60 维，经 MLP 压缩至 8 维再重建。潜变量可能编码速度、方向、节奏等，但维度无预设语义。

VAE（Variational Autoencoder）：编码器预测对角高斯分布的均值与 log variance：
$$q_\phi(z|A)=\mathcal N(\mu,\operatorname{diag}(\sigma^2)),\quad \ell=\log\sigma^2.$$
重参数化将随机性隔离至 $\epsilon$，使采样路径可微：
$$\epsilon\sim\mathcal N(0,I),\quad z=\mu+\exp(\ell/2)\odot\epsilon.$$
标准正态先验下：
$$D_{\rm KL}(q\Vert p)=\tfrac12\sum_j(\mu_j^2+\exp(\ell_j)-1-\ell_j).$$
均值为0、标准差为1时 KL=0。重建损失鼓励保留信息，KL 约束后验接近先验。权重过小可能导致训练依赖专家信息，过大则可能使 decoder 忽略 z（posterior collapse）。

CVAE 增加条件 c：$q_\phi(z|A,c)$ 和 $p_\theta(A|z,c)$。原版 ACT 的后验仅接收动作与关节状态，条件解码器额外接收图像。相同潜变量在不同视觉条件下可生成不同轨迹，但此性质不是硬约束。

## 3. 原版 ACT 的 CVAE Encoder

训练输入：当前关节状态、未来 K 步专家动作。分别用 Linear 投影至 hidden dim，拼接可训练 CLS Token，加入固定正弦位置编码，经 Transformer Encoder。CLS 的输出汇聚有利于分布预测的信息；Linear 将其映射到 2×latent_dim，拆为 mu 与 logvar。动作 padding 位置需要 mask；CLS 与状态位置有效。

示例 B=8，K=30，q_dim=7，a_dim=2，hidden=512，latent=32：

~~~python
import torch
import torch.nn as nn

class ACTVAEEncoder(nn.Module):
    def __init__(self):
        super().__init__()
        self.action_proj = nn.Linear(2, 512)
        self.state_proj = nn.Linear(7, 512)
        self.cls = nn.Parameter(torch.randn(1, 1, 512))
        self.pos = nn.Parameter(torch.randn(1, 32, 512) * 0.02)
        layer = nn.TransformerEncoderLayer(512, 8, batch_first=True)
        self.encoder = nn.TransformerEncoder(layer, num_layers=4)
        self.latent_proj = nn.Linear(512, 64)

    def forward(self, q, actions, is_pad=None):
        B = q.shape[0]
        a = self.action_proj(actions)            # [B,30,512]
        q_tok = self.state_proj(q).unsqueeze(1)  # [B,1,512]
        cls = self.cls.expand(B, -1, -1)
        x = torch.cat([cls, q_tok, a], dim=1)     # [B,32,512]
        mask = None
        if is_pad is not None:
            prefix = torch.zeros(B, 2, dtype=torch.bool, device=q.device)
            mask = torch.cat([prefix, is_pad], dim=1)
        x = self.encoder(x + self.pos, src_key_padding_mask=mask)
        mu, logvar = self.latent_proj(x[:, 0]).chunk(2, dim=-1)
        std = torch.exp(0.5 * logvar)
        z = mu + std * torch.randn_like(std)
        return z, mu, logvar
~~~

教学版本固定 K=30，使用可训练位置参数并直接加到输入，非原版的固定正弦位置编码及逐层 Q/K 注入方式。代码未实机或数据集验证。

## 4. 推理时 z 为什么取 0

未来专家轨迹不可用，所以 CVAE Encoder 不运行。先验为标准正态，原版 ACT 取先验均值 z=0，进行确定性预测。注意全零向量并非后验采样结果，也不是最优动作的理论保证。视觉与当前状态仍经策略 Transformer Encoder、Decoder。对程序化专家数据可对比 CVAE 与无 CVAE 基线，检查 KL 值、重建误差以及 z=0 推理表现。

## 参考
- [VAE 论文](https://arxiv.org/abs/1312.6114)
- [ACT detr_vae.py](https://github.com/tonyzhaozh/act/blob/main/detr/models/detr_vae.py)
- [ACT policy.py](https://github.com/tonyzhaozh/act/blob/main/policy.py)
