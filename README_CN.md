# RAM-Net：横截面股票预测项目展示

> 本仓库为脱敏后的项目展示版本。由于项目涉及保密协议，源码、私有数据、内部路径和生产配置不公开。

## 项目简介

RAM-Net 是一个面向横截面股票收益预测的研究框架。项目目标是在每个交易日对股票进行相对排序，提升样本外 IC 稳定性，并通过滚动回测评估预测信号在组合层面的表现。

本公开仓库只展示项目背景、技术架构、本人贡献、方法总结和脱敏后的实验结果，不包含任何可复原内部实现或私有数据的信息。

## 我的工作

- 搭建 walk-forward / static-iterative 滚动训练与评估流程。
- 实现 residual MLP、RNN/GRU 及注意力增强的预测模型。
- 引入 Pearson IC、ListNet、ApproxNDCG 等横截面排序损失。
- 设计 Meta-Weight-Net 风格的样本自适应加权模块。
- 加入风险暴露惩罚、预测中性化和风险因子感知注意力等风险控制组件。
- 使用 EMA、warm-start、余弦学习率、输出约束、权重截断和预测后处理提升训练稳定性。
- 生成包含 IC、换手率、持仓数量、对冲/非对冲收益、回撤等指标的滚动回测结果。

## 架构图

![RAM-Net architecture](assets/ramnet-architecture-v9.png)

![Training and meta-loss flow](assets/train-loss-meta-loss.png)

## 技术要点

| 模块 | 说明 |
| --- | --- |
| 预测模型 | Residual MLP / RNN 变体，支持特征注意力和横截面注意力 |
| 训练目标 | 以横截面排序质量为核心，而不是单纯拟合收益数值 |
| 排序损失 | Pearson IC、ListNet、ApproxNDCG-style top-K loss |
| 元学习 | 用验证反馈学习样本权重，适应市场状态变化 |
| 风险控制 | 风险因子暴露惩罚、预测中性化、因子感知注意力 |
| 滚动评估 | walk-forward 与 static-iterative，多轮/多 seed 集成 |
| 稳定性 | EMA、warm-start LR、cosine schedule、输出约束、权重截断 |

## 回测结果展示

以下图片为脱敏后的研究结果，仅用于展示模型评估流程和实验现象。真实数据来源、股票池构建、交易假设和内部实现细节已省略。

![Backtest result A](assets/backtest-result-a.png)

![Backtest result B](assets/backtest-result-b.png)

## 结果概括

- 模型在滚动样本外实验中取得正的平均 IC。
- 对冲后收益曲线相比非对冲收益有更低的波动和回撤。
- 回测框架支持固定持仓规模和换手率监控。
- 风险控制和元学习加权模块用于降低模型对市场状态变化的敏感性。

## 保密说明

本仓库不包含：

- 私有源码
- 原始数据或中间数据
- 内部文件路径、服务器、数据库或生产配置
- 特征构造细节和完整交易规则
- 密钥、账号、日志、模型 checkpoint

一句话说明：

> 由于项目涉及保密协议，源码、数据集和内部系统细节不便公开。本仓库仅展示项目背景、本人工作内容、技术方案、脱敏架构图与研究结果。
