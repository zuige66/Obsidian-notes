# L10 EVMamba 精读

## 0. 文献信息

| 项 | 内容 |
| --- | --- |
| 标题 | EVMamba: An Efficient Spatio-Temporal-Frequency State-Space Model for Electric Vehicle Charging Load Forecasting |
| 作者 | Peiming Luo（罗配明）、Liwei Luo、Zheng Zhou、Panshuo Li（李攀硕，通讯作者） |
| 单位 | 广东工业大学自动化学院；广州大学电子与通信工程学院 |
| 出处 | IEEE Transactions on Industrial Informatics, 2026, 22(10): 9582–9593 |
| DOI | 10.1109/TII.2026.3702750 |
| 本地文件 | `L10_罗配明2026_EVMamba_译文.pdf`（原文 12 页，译文 12 页） |
| 课题编号 | L10 |

## 1. 一句话概括

首次把 Mamba（选择性状态空间模型）用于 EV 充电负荷预测：用小波时空（WST）嵌入显式分解多频特征，用并行双流 Mamba encoder-decoder 双向建模长程依赖，在 PALO 与 Perth 两个数据集上取得 SOTA，参数量仅 5.35M、复杂度 $O(L)$。

## 2. 研究问题与动机

**问题**：EV 充电需求的聚合给电网带来不确定性和波动，准确的**长期负荷预测**是调度与规划的前提。传统数据驱动模型在非线性、长距离依赖上表现不佳。

作者指出现有方法有两个瓶颈：

1. **频域解耦不足**：多尺度频率特征在时空建模中被忽略，噪声难分离，非平稳变化难捕捉。
2. **标准 SSM 的结构限制**：标准 Mamba 是单向递归推理，长序列误差传播；且没有 decoder 机制，表征学习次优。

对照：
- RNN/LSTM：难捕捉长期依赖；
- Transformer：$O(N^2)$ 时间复杂度和高内存，长序列/高分辨率下效率差；
- 现有 Mamba 变体（MGCN、Mamba-UNet、Transfer-Mamba、ST-MambaSync、STMAGRN、PAKMamba）：尚未用于 EV 充电负荷。

## 3. 方法

整体是**双流编码器-解码器**，四个组件：多域特征嵌入层、层级 encoder-decoder、并行 Mamba 流、预测输出头。

### 3.1 WST 嵌入（Wavelet-Spatio-Temporal Embedding）

三个子组件：

1. **多尺度小波变换**：选 **Haar 小波**（阶跃基，能定位突变；计算简单，与 Mamba 线性效率匹配）。将负荷序列分解为高频分量 $X_{HF}(t)$ 与低频分量 $X_{LF}(t)$，再与原始 $X(t)$ 拼接：
   $$
   X_w(t)=\text{Concat}\big(X(t),X_{HF}(t),X_{LF}(t)\big)
   $$
   实验取 1 级分解（$j_0=1$）：更高尺度会过度平滑、抹掉峰值尖峰。
2. **空间嵌入**：线性投影 + LayerNorm 把 $S$ 维原始特征映射到 $D$ 维隐空间：
   $$
   E_s=\text{LayerNorm}(X_w(t)W_e+b_e)
   $$
3. **时间嵌入**：对时间特征（如小时、星期等）做 one-hot 嵌入后求和：
   $$
   E_t=\sum_{i=1}^n W_i\cdot o(t_i)
   $$
4. **融合**：
   $$
   X_{WST}=\text{Linear}\big(\text{Concat}(E_s,E_t,\text{Linear}(X_w(t)))\big)
   $$

> ⚠ 译文式 (5)(6) 的下标/系数可能被排版串位（式 (5) 写成 $X_{HF}$ 用近似系数 $c_{j_0,k}$、式 (6) 写成 $X_{LF}$ 用细节系数 $d_{j,k}$），按标准 DWT 定义：低频用近似系数、高频用细节系数，引用时以原文为准。

### 3.2 并行双 Mamba 编码器

- 正向 Mamba 流按时间顺序处理，反向 Mamba 流按逆时间顺序处理历史窗口；两路输出沿特征维拼接：
  $$
  Y_{dual}=\text{Concat}(\overrightarrow Y,\overleftarrow Y)
  $$
- 再经卷积 + LayerNorm + 残差：
  $$
  R=\text{LayerNorm}\big(\text{Conv}(\text{LayerNorm}(Y_{dual}))+Y_{dual}\big)
  $$
- 层级结构：编码器多层下采样，提取从局部到全局的多分辨率模式。

### 3.3 并行双 Mamba 解码器

- 对称解码器，上采样 + **跳跃连接**融合编码器各层特征（线性投影统一到 $D$ 维）：
  $$
  H_{fused}^l=f_{fuse}\big(\text{Concat}(H_{enc}^l,H_{dec}^{l+1})\big)
  $$
- 解码前先做残差卷积块 + LayerNorm；再进双流 Mamba 解码；最后线性投影到预测序列：
  $$
  Y_{out}=\text{Linear}\big(R''+\text{LayerNorm}(\text{Conv}(R''))\big)
  $$
- 渐进式解码替代自回归生成，减轻递归误差累积。

### 3.4 损失与训练

- 损失：MSE
  $$
  \mathcal L_{MSE}=\frac{1}{B\cdot H}\sum_{i=1}^B\sum_{j=1}^H\|\hat y_{i,j}-y_{i,j}\|_2^2
  $$
- Adam 优化器，学习率 $10^{-4}$，余弦退火；早停（验证损失 10 epoch 不降）。
- 算法 1 流程：DWT → WST 嵌入 → 双向 Mamba 编码 → 层级解码 → 线性投影 → MSE 反传。

## 4. 实验

### 4.1 数据

| 数据集 | 地点 | 点数 | 说明 |
| --- | --- | ---: | --- |
| PALO | 美国帕洛阿尔托 | 3 113 | 小时平均充电负荷（kW），4 个月 |
| Perth | 澳大利亚珀斯 | 17 520 | 小时平均充电负荷（kW），24 个月 |

预处理：线性插值补缺失；裁剪超过 3σ 的异常值；min-max 归一化到 [0,1]；步长 1 h 滑动窗口构造输入输出；按时间顺序 7:1:2 划分 train/val/test。

### 4.2 评价指标与超参

指标：MSE、RMSE、MAPE、MAE。

| 超参 | 取值 |
| --- | --- |
| epochs / batch | 200 / 32 |
| 优化器 / lr | Adam / $1\times10^{-4}$ |
| 嵌入维度 $D$ | 512 |
| 小波 | Haar，1 级分解 |
| Mamba 状态维度 / 核宽 | 16 / 16 |
| 扩展因子 | 2 |
| Dropout | 0.1 |
| 层数 $L$ | 2 |
| 硬件 | NVIDIA RTX 4090 |
| 实现 | Python 3.8 + PyTorch 1.13.0 |

### 4.3 基线

ARIMA、Prophet、VAR、LSTM、Transformer、Informer、Probformer、MetaProbformer、SMamba、TimeMachine。

### 4.4 主要结果

**PALO（1 h 预测）**：EVMamba MSE 4.471、RMSE 2.114、MAPE 20.935%、MAE 1.401。

- 相对最佳基线 MetaProbformer：MSE 降 10.72%、RMSE 降 5.54%、MAPE 降 38.41%、MAE 降 6.97%。
- 相对 SMamba：16.43% / 8.6% / 55.6% / 19.91%。

**Perth（1 h 预测）**：MSE 158.678、RMSE 12.597、MAPE 4.026%、MAE 7.931。

- 相对 MetaProbformer：MSE 改善 6.7%、RMSE 3.4%、MAPE 23.21%、MAE 1.2%。
- 相对 SMamba：2.98% / 1.5% / 18.6% / 0.23%。

> ⚠ 译文正文把 PALO 的 RMSE/MAPE 单位写串（RMSE 写成 %、MAPE 写成 kW），以原文表 III/IV 为准：MAPE 是百分比，RMSE/MAE 是 kW 量纲。

**长时程预测**：
- 预测步长 1/12/72/180 h；180 h 时 EVMamba MSE 10.644、RMSE 3.263、MAPE 61.85、MAE 2.276，MAPE 比 SMamba 低 29%。
- 输入长度 48/60/96/168/240/336 h 扫描：**96 h 最佳**；<48 h 误差增 12.6%，>168 h 噪声累积性能降 8.3%。

### 4.5 消融

移除 DE（解码器）、WT（小波）、STE（时空嵌入）、正向/反向 Mamba 等 9 种变体：

- 去解码器 → 误差累积，长期预测下降；
- 去 WT → 多尺度与抗噪能力受损；
- 去 STE → 难捕捉时空相关性；
- 去反向流 → MAPE 从 26.539% 升到 39.153%（双向扫描对误差稳定重要）；
- 完整双流模型在长期预测的 MSE/MAE 上始终最好。

### 4.6 参数敏感性

- $D$：256 → 512 在所有层配置下降 MSE；
- $L$：$L=2$ 最佳，$L=1$ 表征不足，$L=3$ 性能下降（过深引入冗余/过拟合）。

### 4.7 计算效率

- 5.35M 参数，比 Transformer 小约 50%；
- $O(L)$ 线性复杂度，长序列不会像 $O(L^2)$ 模型那样内存爆炸；
- 精度-算力帕累托最优。

## 5. 贡献

1. **首次**把 Mamba 用于 EV 充电负荷预测；用 decoder 替代自回归生成，保持 $O(L)$ 同时避免 Transformer/RNN 的局限。
2. **WST 嵌入**：DWT 把负荷分解为正交频率子带，过滤高频噪声、保留趋势。
3. **并行双流 Mamba**：正反向同时建模长程依赖；双流 + 层级 encoder-decoder 在短/长期预测均优。
4. 两个真实数据集 SOTA；参数量小、线性复杂度，适合资源受限的工业场景。

## 6. 局限与可改进点

1. **小波基固定为 Haar、1 级分解**：未学习自适应小波；对其他数据（如平滑曲线）是否最优未知。
2. **双流 Mamba 仍是在历史窗口内双向**：不是真正的未来信息泄漏，但反向流处理的是历史窗口的逆序，需注意实现细节。
3. **单变量负荷输入**：未显式加入价格、天气、日期等外生变量（对比 PIAST 把价格作为输入）。
4. **数据集仅 2 个**，且 PALO 仅 3 113 点；跨城市/跨数据集泛化未充分验证。
5. **只做点预测**：没有概率预测/区间预测，也未评价峰位/峰谷形态。
6. 译文有单位串位、作者名重复等机器翻译问题；引用数字需查原文。

## 7. 与本项目的关系

- **预测主干来源**：本项目 v2 的预测层（论文第 4–6 章）以 EVMamba 的双流 Mamba + 小波嵌入为方法主干之一；L10 是导师组最新工作，属于「模仿超越」的方法基线。
- **数据链复用**：PALO / Perth 两个第二数据集与 EVMamba、MetaProbformer 一致；本项目 `t40` 的窗口定义（PALO 3 113 点、Perth 17 520 点）出自同一数据链。
- **可批评点**：EVMamba 只报 MSE/RMSE/MAPE/MAE 点精度，未评价**峰谷形态**与**峰位**。本项目可以接：
  - 点精度提升是否带来峰位/削峰改善？
  - 小波 1 级分解保留了多少峰形信息？
  - 双向流 + decoder 对峰值的改善是否只在平均指标上？
- **方法借鉴**：WST 嵌入（小波 + 时空嵌入）可用于本项目特征工程；$L=2,D=512$ 的轻量配置适合算力有限场景。
- **引用定位**：作为「Mamba 在 EV 负荷预测的 SOTA」和「长时程线性复杂度」的依据；同时用它引出「点精度与峰位精度背离」的问题。

## 8. 关键数字速记

| 项 | 值 |
| --- | --- |
| 参数量 | 5.35M（比 Transformer 小约 50%） |
| 复杂度 | $O(L)$ |
| 小波 | Haar，1 级 |
| $D$ / $L$ | 512 / 2 |
| Mamba 状态维 / 核宽 / 扩展 | 16 / 16 / 2 |
| 训练 | 200 epoch，batch 32，Adam $10^{-4}$ |
| PALO | 3 113 点；MSE 4.471、RMSE 2.114、MAPE 20.935%、MAE 1.401 |
| Perth | 17 520 点；MSE 158.678、RMSE 12.597、MAPE 4.026%、MAE 7.931 |
| 最佳输入长度 | 96 h |
| 180 h 预测 | MSE 10.644、MAPE 61.85% |
| 去反向流 MAPE | 26.539% → 39.153% |

## 9. 译文质量与易错点

1. **作者名重复**：首页译文显示「罗配明 罗配明、Liwei Luo、Zheng Zhou、李攀硕」——第一位作者重复；正确作者为 Peiming Luo、Liwei Luo、Zheng Zhou、Panshuo Li。通讯作者是 **Panshuo Li（李攀硕）**，不是罗配明。
2. **wavelet 被译成「波浪」**：应统一为「小波」；「波浪时空嵌入」应为「小波时空嵌入」。
3. **单位串位**：PALO 段 RMSE 写成 %、MAPE 写成 kW；Perth 段类似。引用数字以原文表 III/IV 为准。
4. **公式 (5)(6) 高低频与系数可能颠倒**：按 DWT 标准理解，引用公式查原文。
5. 参考文献人名被大量音译（如「王铮」「顾阿」等），著录以英文原文为准。
6. 「元训练和微调阶段 10/30 epoch」出现在超参段，但正文又说总 200 epoch；以原文表 II 为准，引用时注明。

## 10. 关键术语

Mamba、SSM、S4、选择性扫描、Haar 小波、DWT、WST 嵌入、双流编码器-解码器、跳跃连接、PALO、Perth、MetaProbformer、SMamba、TimeMachine、线性复杂度、MSE/RMSE/MAPE/MAE。
