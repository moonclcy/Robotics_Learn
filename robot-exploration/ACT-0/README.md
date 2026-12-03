# ACT-0

> 总纲第 0 条：ACT（Action Chunking with Transformers）。返回 [[robot-exploration/00-学习总纲|学习总纲]]。
>
> 2026-12-03 阶段归档：综合本项目可见的「总览」「ACT_0」「ACT_0提问」及 ACT 网络模块详解。其他会话仅有部分问题和背景可见，基础问答为依据这些问题重新整理的解释，不是逐字聊天记录。

## 学习内容与问题分支

| 专题 | 内容 |
|---|---|
| [[robot-exploration/ACT-0/ACT原理与数据流|ACT 原理与数据流]] | 动作分块、整体架构、训练与推理、时间集成 |
| [[robot-exploration/ACT-0/PyTorch与深度学习基础|PyTorch 与深度学习基础]] | Tensor、Linear、Forward、Backward、Backbone |
| [[robot-exploration/ACT-0/ResNet18视觉编码|ResNet18 视觉编码]] | CNN、卷积、残差连接、视觉 Token |
| [[robot-exploration/ACT-0/CVAE潜变量建模|CVAE 潜变量建模]] | AE/VAE/CVAE、重参数化、KL、CLS |
| [[robot-exploration/ACT-0/Transformer与Attention|Transformer 与 Attention]] | QKV、自注意力、交叉注意力、Encoder/Decoder、Action Query |
| [[robot-exploration/ACT-0/P01擦拭任务工程方案|P01 擦拭任务工程方案]] | 数据采集、动作空间、力控接口、训练部署及实验设计 |

论文阅读笔记：[[papers/notes/2304.13705-ALOHA-ACT|ALOHA / ACT 论文笔记]]（已有独立论文笔记，不在本次修改范围）。

## 阶段总结

- 已讨论 ACT 核心结构与各模块的输入输出、损失及训练/推理差异；尚不能据此认定已掌握或已完成实验。
- 原版 ACT 的 CVAE Encoder 仅训练时启用；策略中的 ResNet、Transformer Encoder、Transformer Decoder 和 Action Head 在推理时仍运行。
- P01 工程方向：单臂平面擦拭，学习切向轨迹，传统控制维护接触力；具体配置为建议而非已验证结果。
- 后续学习意向：先 ACT，再 Diffusion Policy，再残差学习，最后 π 系列模型微调。这是项目实施顺序意向，不是对总纲新增条目或编号。
- 下一步：确定 P01 的观测/动作空间、专家轨迹与同步数据接口，完成 baseline 后再做实际改造。

## 参考

- [ACT 原论文](https://arxiv.org/abs/2304.13705)
- [原版 ACT 代码](https://github.com/tonyzhaozh/act)
- [LeRobot](https://github.com/huggingface/lerobot)
