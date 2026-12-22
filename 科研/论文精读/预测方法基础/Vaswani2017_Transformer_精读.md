# Vaswani 2017 Transformer 精读

## 0. 文献信息

| 项 | 内容 |
| --- | --- |
| 标题 | Attention Is All You Need |
| 作者 | Ashish Vaswani、Noam Shazeer、Niki Parmar、Jakob Uszkoreit、Llion Jones、Aidan N. Gomez、Łukasz Kaiser、Illia Polosukhin |
| 单位 | Google Brain / Google Research / University of Toronto |
| 出处 | NeurIPS 2017（第 31 届 NIPS） |
| 预印本 | arXiv:1706.03762v7 |
| 本地文件 | `Vaswani2017_Transformer_译文.pdf`（15 页） |

## 1. 一句话概括

提出**完全基于注意力机制**的序列转导模型 Transformer，抛弃循环与卷积：编码器/解码器各堆 6 层，每层用多头自注意力 + 前馈网络，位置编码补顺序；在 WMT 2014 英德/英法翻译上刷新 SOTA（big 28.4 / 41.8 BLEU），训练更可并行、成本更低。

## 2. 研究问题与动机

- RNN/LSTM/GRU 是序列建模主流，但**按时间步串行**，训练难并行；长序列受内存限制。
- 注意力机制常与 RNN 搭配，但没人证明「只靠注意力」就能做好序列转导。
- 卷积方案（ByteNet、ConvS2S）可并行，但任意两位置建立联系需要 $O(n)$ 或 $O(\log n)$ 层，长程依赖难学。
- Transformer 的目标：**任意两位置之间的路径长度 O(1)**，同时可并行。

## 3. 模型架构

### 3.1 编码器与解码器

- **编码器**：$N=6$ 个相同层；每层两个子层：
  1. 多头自注意力（所有 Q/K/V 来自上一层输出）；
  2. 位置式前馈网络（逐位置两层线性 + ReLU）。
  - 每个子层：残差连接 + LayerNorm，即 $\text{LayerNorm}(x+\text{Sublayer}(x))$。
- **解码器**：$N=6$ 层；每层三个子层：
  1. 掩码多头自注意力（防止看到未来）；
  2. 编码器-解码器注意力（Q 来自解码器，K/V 来自编码器输出）；
  3. 前馈网络。
- 所有子层和嵌入输出维度 $d_{model}=512$。

### 3.2 缩放点积注意力

$$
\text{Attention}(Q,K,V)=\text{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}\right)V
$$

- 输入：查询 $Q\in\mathbb R^{n\times d_k}$、键 $K$、值 $V$。
- 除以 $\sqrt{d_k}$：若 $q,k$ 各分量独立均值 0 方差 1，点积方差为 $d_k$；$d_k$ 大时点积过大，softmax 进入梯度极小区域。
- 对比加性注意力：理论复杂度相近，但点积可用高度优化的矩阵乘法，更快更省空间。

### 3.3 多头注意力

$$
\text{MultiHead}(Q,K,V)=\text{Concat}(\text{head}_1,\dots,\text{head}_h)W^O
$$
$$
\text{head}_i=\text{Attention}(QW_i^Q,KW_i^K,VW_i^V)
$$

- $h=8$，$d_k=d_v=d_{model}/h=64$；总计算量与全维单头相近。
- 作用：让模型在多个表示子空间同时关注不同位置的信息；单头平均会抑制这种能力。

### 3.4 位置式前馈网络

$$
\text{FFN}(x)=\max(0,xW_1+b_1)W_2+b_2
$$

- 两层线性 + ReLU；$d_{model}=512$，内部 $d_{ff}=2048$；等价于两个 $1\times1$ 卷积；逐位置独立。

### 3.5 位置编码

$$
PE_{(pos,2i)}=\sin(pos/10000^{2i/d_{model}}),\qquad
PE_{(pos,2i+1)}=\cos(pos/10000^{2i/d_{model}})
$$

- 与嵌入相加；波长从 $2\pi$ 到 $10000\cdot2\pi$ 几何级数。
- 选择正弦版本：对固定偏移 $k$，$PE_{pos+k}$ 是 $PE_{pos}$ 的线性函数，模型易学相对位置；可能泛化到比训练更长的序列。
- 学习位置嵌入效果几乎相同（表 3 行 E）。

### 3.6 为什么用自注意力（表 1）

| 层类型 | 每层复杂度 | 顺序操作 | 最大路径长度 |
| --- | --- | --- | --- |
| 自注意力 | $O(n^2 d)$ | $O(1)$ | $O(1)$ |
| 循环 | $O(n d^2)$ | $O(n)$ | $O(n)$ |
| 卷积 | $O(k n d^2)$ | $O(1)$ | $O(\log_k n)$ |
| 受限自注意力 | $O(r n d)$ | $O(1)$ | $O(n/r)$ |

- 当 $n<d$ 时自注意力比循环快；长序列可做局部/受限注意力（$O(n/r)$ 路径）。
- 可分离卷积可把复杂度降到 $O(k n d+n d^2)$，但 $k=n$ 时与自注意力+FFN 相当。
- 副作用：注意力分布可解释，不同头学到句法/语义相关行为。

## 4. 训练与实验

### 4.1 数据与硬件

- WMT 2014 英德：约 450 万句对，BPE 共享词表约 37 000；英法：3 600 万句，32 000 词块。
- 8 块 NVIDIA P100：base 每步 0.4 s，100 000 步 / 12 h；big 每步 1.0 s，300 000 步 / 3.5 天。

### 4.2 优化与正则

- Adam：$\beta_1=0.9$、$\beta_2=0.98$、$\epsilon=10^{-9}$。
- 学习率：
  $$
  lrate=d_{model}^{-0.5}\cdot\min(step^{-0.5},\ step\cdot warmup^{-1.5}),\quad warmup=4000
  $$
  前 4000 步线性升温，之后按步数平方根倒数下降。
- Dropout $P_{drop}=0.1$（子层输出、嵌入+位置编码和）；标签平滑 $\epsilon_{ls}=0.1$。
- 推理：beam size 4，长度惩罚 $\alpha=0.6$；base 平均最后 5 个 checkpoint，big 平均最后 20 个。

### 4.3 结果

- WMT 2014 英德：big **28.4 BLEU**，比此前最佳（含集成）高 2.0+；base 27.3。
- WMT 2014 英法：big **41.8 BLEU**（单模型新 SOTA），训练成本不到此前最佳模型的 1/4。
- 泛化：英语依存句法分析上也有效。

### 4.4 消融（表 3，newstest2013 英德 dev）

- base：$N=6,d_{model}=512,d_{ff}=2048,h=8,d_k=d_v=64,P_{drop}=0.1,\epsilon_{ls}=0.1$，100K 步，PPL 4.92，BLEU 25.8，65M 参数。
- 单头（$h=1$）变差；头数 8 好；$d_{model}$ 大更好；dropout 有用；正弦 vs 学习位置编码差不多；标签平滑提升 BLEU。

## 5. 贡献

1. 提出完全基于自注意力的 Transformer，首次在序列转导中抛弃循环和卷积。
2. 多头注意力 + 缩放点积 + 正弦位置编码的完整设计。
3. 训练可高度并行、长程依赖路径 $O(1)$、在翻译上 SOTA 且训练成本低。
4. 为后续 BERT/GPT/ViT/时序 Transformer 奠定基础。

## 6. 局限与可改进点

1. **二次复杂度** $O(n^2 d)$：长序列（高分辨率负荷、长历史）内存/计算代价高；后续 Informer、Linformer、FlashAttention 等改进。
2. **位置编码外推有限**：正弦编码理论上可外推，但实际对超长序列仍有限。
3. **数据/算力需求大**：base 65M 参数、8×P100 训练 12 h；小数据场景易过拟合。
4. **翻译任务专用结构**（encoder-decoder、beam search），用于时序预测需改造为 decoder-only 或 encoder + 回归头。
5. 注意力可解释性只是初步定性分析。

## 7. 与本项目的关系

- **强基线/主干候选**：预测层对比 L0 统计基线 → Transformer → Mamba → 时空图 → Graph Mamba；Transformer（含 PatchTST/Informer 变体）是必备对照。
- **Mamba 的对照**：EVMamba 明确指出 Transformer 的 $O(N^2)$ 复杂度与高内存是长序列瓶颈，Mamba 用 $O(L)$ 选择性 SSM 替代自注意力。
- **组件复用**：缩放点积注意力被 PIAST 用作时序注意力；多头注意力思想被 GAT 借鉴。
- **写论文时**：引用 Transformer 说明自注意力是时序预测的默认强基线，同时指出其复杂度限制，引出 Mamba/线性复杂度方法。

## 8. 关键数字速记

| 项 | 值 |
| --- | --- |
| 层数 | encoder 6 + decoder 6 |
| $d_{model}$ / $d_{ff}$ / $h$ / $d_k$ | 512 / 2048 / 8 / 64 |
| 优化器 | Adam β1=0.9, β2=0.98, ε=1e−9 |
| warmup | 4000 |
| dropout / label smoothing | 0.1 / 0.1 |
| base 训练 | 100K 步，12 h，8×P100 |
| big 训练 | 300K 步，3.5 天 |
| 结果 | 英德 28.4 BLEU，英法 41.8 BLEU |
| 参数量（base） | 65M |

## 9. 译文质量与易错点

1. 译文把「Attention Is All You Need」标题保留英文，正文混排公式有 OCR 乱码（如 $d_{model}$ 写成 dmodel、softmax 断行）；公式以原文为准。
2. 术语：scaled dot-product attention → 缩放点积注意力；multi-head attention → 多头注意力；positional encoding → 位置编码；label smoothing → 标签平滑。
3. 作者名：Łukasz Kaiser 译作「卢卡斯·凯泽」等，著录用英文。
4. 表中训练成本单位 FLOPs 的指数在译文中可能丢上标（如 $3.3\cdot10^{18}$），查原文表 2。

## 10. 关键术语

自注意力、缩放点积注意力、多头注意力、位置编码、编码器-解码器、掩码、残差连接、LayerNorm、前馈网络、标签平滑、warmup、beam search、BLEU。
