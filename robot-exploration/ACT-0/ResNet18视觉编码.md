# ResNet18 视觉编码

> 2026-12-03；对应 [[ACT原理与数据流]]、[[PyTorch与深度学习基础]]。

## 1. CNN 卷积

RGB 图像是 [3,H,W] 的数值数组。卷积网络（CNN）通过可学习的卷积核提取空间局部特征。PyTorch Conv2d 实际实现的是不翻转卷积核的互相关。

$$Y_{c_o,i,j}=b_{c_o}+\sum_{c_i,m,n}W_{c_o,c_i,m,n}X_{c_i,si+m-p,sj+n-p}.$$

对于 3×3 边缘核
$$W=\begin{bmatrix}-1&0&1\\-1&0&1\\-1&0&1\end{bmatrix},$$
若三行像素均为 [10,10,50]，输出是 $3(50-10)=120$。若灰度一致则为0。传统边缘核由人工设定；CNN 核在训练中学习。不同层可以组合纹理、形状、空间信息，但不保证某个通道专门表示污渍。

用户编辑后保留的卷积示例：

~~~python
import torch
import torch.nn as nn

conv = nn.Conv2d(
    in_channels=3,
    out_channels=64,
    kernel_size=7,
    stride=2,
    padding=3
)

image = torch.randn(8, 3, 480, 640)

feature = conv(image)

print(feature.shape)
# torch.Size([8, 64, 240, 320])
~~~

权重 shape=[64,3,7,7]；标准 dilation=1 下输出空间尺寸 $\lfloor (n+2p-k)/s\rfloor+1$。

## 2. 残差连接

ResNet = Residual Network。典型块 $y=\operatorname{ReLU}(F(x)+x)$；忽略末端激活时 Jacobian 为 $\partial F/\partial x+I$，为梯度提供直接传播路径。若通道数/分辨率不同，shortcut 需要投影或下采样。ResNet 的特征空间残差与机器人残差控制 $u=u_{\rm nominal}+\Delta u$ 思想相似，但不是同一种算法。

~~~python
class BasicBlock(nn.Module):
    def __init__(self, channels):
        super().__init__()
        self.conv1 = nn.Conv2d(channels, channels, 3, padding=1)
        self.bn1 = nn.BatchNorm2d(channels)
        self.conv2 = nn.Conv2d(channels, channels, 3, padding=1)
        self.bn2 = nn.BatchNorm2d(channels)
        self.relu = nn.ReLU()
    def forward(self, x):
        y = self.relu(self.bn1(self.conv1(x)))
        y = self.bn2(self.conv2(y))
        return self.relu(x + y)
~~~

教学块仅适用于输入输出形状相同。

## 3. ResNet18 特征图

18 层的传统计数包含 17 个卷积层和最终 1 个全连接层（不计 shortcut 投影）。标准下采样配置下，输入 C×H×W：

| stage | 输出 |
|---|---|
| input | 3×480×640 |
| conv1 | 64×240×320 |
| maxpool | 64×120×160 |
| layer1 (2 blocks) | 64×120×160 |
| layer2 (2 blocks) | 128×60×80 |
| layer3 (2 blocks) | 256×30×40 |
| layer4 (2 blocks) | 512×15×20 |

ACT 不需要分类概率，而需要保留空间信息，故截取最后一层空间特征图，不使用全局平均池化和分类头。

~~~python
from torchvision.models import resnet18, ResNet18_Weights
resnet = resnet18(weights=ResNet18_Weights.DEFAULT)
backbone = nn.Sequential(*list(resnet.children())[:-2])
feature = backbone(image)             # [8,512,15,20]
tokens = feature.flatten(2).transpose(1, 2) # [8,300,512]
~~~

预训练权重可能需联网下载；真实图像应使用匹配的预处理和归一化。原版 ACT 使用 Frozen BatchNorm、视觉位置编码与 1×1 卷积投影至 Transformer hidden dim。双相机在本示例共 600 个 Token，每个位置具有较大感受野，并不等于单个原始像素。backbone 编码视觉，不解码 RGB、不直接生成动作。

## 参考
- [ResNet 论文](https://arxiv.org/abs/1512.03385)
- [ACT backbone.py](https://github.com/tonyzhaozh/act/blob/main/detr/models/backbone.py)
- [ACT position_encoding.py](https://github.com/tonyzhaozh/act/blob/main/detr/models/position_encoding.py)
