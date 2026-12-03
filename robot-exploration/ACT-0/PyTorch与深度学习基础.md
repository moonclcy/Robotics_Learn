# PyTorch 与深度学习基础

> 2026-12-03；合并 ACT_0提问中的 Tensor、Linear、Forward、Backward、Backbone 等可见问题。对应 [[ACT原理与数据流]]。

## 1. Tensor（张量）

Tensor 是 PyTorch 中表示多维数组、参数与梯度的主要类型。标量为 0 维，向量为 1 维，矩阵为 2 维，图像和批量序列通常更高维。shape 说明各轴长度，dtype 说明数值类型，device 表示 CPU/GPU 等存放位置。张量不是神经网络层。

~~~python
import torch
import torch.nn as nn

q = torch.randn(8, 7)              # 8 个样本，每个 7 个关节
a = torch.randn(8, 30, 2)          # 批量、时间步、动作分量
images = torch.randn(8, 2, 3, 480, 640) # B, camera, C, H, W
print(q.shape, q.dtype, q.device)
~~~

常见操作：

| 操作 | 意义 |
|---|---|
| shape | 查看各轴长度 |
| unsqueeze(1) | 插入长度为 1 的轴，例如 [B,7]→[B,1,7] |
| flatten(2) | 合并第 2 轴至末尾 |
| transpose(1,2) | 交换两轴 |
| cat(xs,dim=1) | 沿指定轴拼接 |
| reshape | 改变形状，元素总数不变 |
| to(device) | 转移设备 |

## 2. Linear（线性层）

数学形式 $y=Wx+b$。PyTorch 中 nn.Linear(in_features,out_features) 的 weight 形状为 [out_features,in_features]，作用于输入最后一个轴。其他轴保留。

~~~python
proj = nn.Linear(7, 512)
q_token = proj(q).unsqueeze(1)  # [8,1,512]

action_head = nn.Linear(512, 2)
h = torch.randn(8, 30, 512)
pred = action_head(h)          # [8,30,2]
~~~

Linear 权重在初始化后由训练更新；不意味着 512 个分量各有人工规定的物理含义。多个 Linear 若不加入非线性，仍可合成为一个仿射变换。ReLU 等激活提供非线性表达能力。

## 3. nn.Module、Forward 与 Backward

nn.Module 封装子层及参数；forward 定义输入如何流向输出。model(x) 会调用 forward（并执行框架的其他机制）。前向传播只是计算，不等于参数更新。

Backward 是自动微分：对标量 loss 按链式法则计算参数梯度，累积至 parameter.grad。真正更新参数的是 optimizer.step()。optimizer.zero_grad() 清理上一步累积梯度。

~~~python
model = nn.Linear(2, 1)
opt = torch.optim.SGD(model.parameters(), lr=0.1)
x = torch.tensor([[1., 2.]])
target = torch.tensor([[3.]])

opt.zero_grad()
pred = model(x)                       # Forward
loss = (pred - target).square().mean()
loss.backward()                       # Backward
print(model.weight.grad)
opt.step()                            # 更新权重
~~~

对简单标量模型 $\hat y=wx+b,\ L=(\hat y-y)^2$：
$$\frac{\partial L}{\partial w}=2(\hat y-y)x,\qquad w\leftarrow w-\eta\frac{\partial L}{\partial w}.$$
与控制系统的梯度概念相通，但训练中的自变量是神经网络参数，不需要对真实机器人动力学求导。

## 4. Backbone（骨干网络）

Backbone 指负责通用特征提取的主体网络，并不是某一种固定算法。在 ACT 中，视觉 backbone 通常为 ResNet18；Action Head 是把下游特征映射到动作维度的任务专用输出层。

预训练是使用已有模型权重初始化，不等于冻结。冻结参数通常设置 requires_grad=False 并排除优化；若使用 BatchNorm，还需注意其训练/推理状态与统计量。原版 ACT 视觉实现采用 Frozen BatchNorm。

## 5. 训练模式与推理模式

model.train()/eval() 改变 Dropout、BatchNorm 等模块行为；不等同于启用或关闭梯度。torch.inference_mode() 在推理中关闭自动微分相关开销。训练通常同时需要 forward、loss、backward、optimizer；推理只需要 forward 与必要后处理。

## 参考
- [PyTorch Tensor](https://docs.pytorch.org/docs/stable/tensors.html)
- [nn.Linear](https://docs.pytorch.org/docs/stable/generated/torch.nn.Linear.html)
- [Autograd 教程](https://docs.pytorch.org/tutorials/beginner/basics/autogradqs_tutorial.html)
