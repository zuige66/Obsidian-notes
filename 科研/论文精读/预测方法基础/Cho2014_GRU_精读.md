# Cho 2014 GRU / RNN Encoder-Decoder 精读

## 0. 文献信息

| 项 | 内容 |
| --- | --- |
| 标题 | Learning Phrase Representations using RNN Encoder–Decoder for Statistical Machine Translation |
| 作者 | Kyunghyun Cho、Bart van Merriënboer、Caglar Gulcehre、Dzmitry Bahdanau、Fethi Bougares、Holger Schwenk、Yoshua Bengio |
| 单位 | 蒙特利尔大学、雅各布大学、缅因大学（LIUM） |
| 出处 | EMNLP 2014 |
| 预印本 | arXiv:1406.1078v3 |
| 本地文件 | `Cho2014_GRU_译文.pdf`（译文 15 页） |

## 1. 一句话概括

提出 **RNN Encoder–Decoder** 框架：一个 RNN 把变长源序列编码成固定长度向量，另一个 RNN 解码成变长目标序列，两者联合训练最大化条件概率；同时提出 **GRU** 隐藏单元（重置门 + 更新门），比 LSTM 更简单，成为此后序列建模的标准组件。

## 2. 研究问题与动机

- 统计机器翻译（SMT）中，短语对打分依赖传统模型；神经网络可用于给短语对打分。
- 需要一种能学习「变长序列 → 变长序列」条件分布的通用模型：
  $$
  p(y_1,\dots,y_{T'}\mid x_1,\dots,x_T)
  $$
- 已有 RNN 可建模序列，但输入输出长度不同时需 encoder-decoder 结构；LSTM 门控有效但计算复杂，作者想设计更简单的门控单元。

## 3. 方法

### 3.1 RNN 基础

$$
h^{\langle t\rangle}=f(h^{\langle t-1\rangle},x_t)
$$

输出下一符号分布（softmax）：
$$
p(x_{t,j}=1\mid x_{t-1},\dots,x_1)=\frac{\exp(w_j h^{\langle t\rangle})}{\sum_{j'=1}^K\exp(w_{j'}h^{\langle t\rangle})}
$$

序列概率 $p(x)=\prod_{t=1}^T p(x_t\mid x_{t-1},\dots,x_1)$。

### 3.2 RNN Encoder–Decoder

- **编码器**：顺序读输入 $x_1,\dots,x_T$，读到结束符后，最后隐藏状态即整个输入摘要 $c$。
- **解码器**：另一 RNN，隐藏状态依赖上一输出、上一隐状态和摘要 $c$：
  $$
  h^{\langle t\rangle}=f(h^{\langle t-1\rangle},y_{t-1},c)
  $$
  $$
  P(y_t\mid y_{t-1},\dots,y_1,c)=g(h^{\langle t\rangle},y_{t-1},c)
  $$
- **联合训练**：最大化条件对数似然
  $$
  \max_\theta\frac1N\sum_{n=1}^N\log p_\theta(y^n\mid x^n)
  $$
  可用梯度法（解码器输出对输入可微）。
- 训练后两种用法：① 给定输入生成目标序列；② 给输入输出对打分 $p_\theta(y\mid x)$（用于 SMT 短语表重打分）。

### 3.3 GRU 隐藏单元

受 LSTM 启发但更简单，只有两个门：

**重置门**：
$$
r_j=\sigma\left([W_r x]_j+[U_r h^{\langle t-1\rangle}]_j\right)
$$

**更新门**：
$$
z_j=\sigma\left([W_z x]_j+[U_z h^{\langle t-1\rangle}]_j\right)
$$

**候选隐藏状态**：
$$
\tilde h_j^{\langle t\rangle}=\phi\left([W x]_j+[U(r\odot h^{\langle t-1\rangle})]_j\right)
$$

**实际隐藏状态**：
$$
h_j^{\langle t\rangle}=z_j h_j^{\langle t-1\rangle}+(1-z_j)\tilde h_j^{\langle t\rangle}
$$

- $r_j\to0$：忽略历史，用当前输入重置；$r_j\to1$：保留历史。
- $z_j$ 控制保留多少旧状态、加入多少新候选。
- 每个隐藏单元有独立的重置/更新门，可学不同时间尺度依赖。
- 与 LSTM 对比：LSTM 有记忆细胞 + 输入/遗忘/输出三门；GRU 只有两个门、无独立细胞状态，参数更少、训练更容易。

## 4. 实验

### 4.1 任务与数据

- 英语→法语短语翻译：从双语语料抽短语对（348M 词构建的短语表），训练 RNN Encoder–Decoder 给短语对打分，再作为附加特征加入 Moses SMT 系统。
- 数据：Europarl 等平行语料；词汇表限制为最频繁词，OOV 映射到 [UNK]。
- 训练：编码器/解码器各 1000 隐藏单元，都用 GRU；输入/输出矩阵低秩近似（秩 100，等价 100 维词嵌入）；解码器输出用带 500 个 maxout 单元的中间层；权重初始化白高斯（循环权重用左奇异向量）；Adadelta + SGD，$\epsilon=10^{-6}$，$\rho=0.95$；每次更新从短语表随机选 64 个短语对；训练约 3 天。

### 4.2 结果

| 模型 | dev BLEU | test BLEU |
| --- | ---: | ---: |
| 基线 Moses | 30.64 | 33.30 |
| + RNN 短语分数 | 31.20 | 33.87 |
| + CSLM + RNN | 31.48 | 34.64 |
| + CSLM + RNN + WP | 31.50 | 34.54 |

- 加入 RNN Encoder–Decoder 短语分数后 BLEU 提升（test 33.30→33.87；加 CSLM 到 34.64）。
- 定性分析：模型学到的短语表示保留语义/句法结构（如相似短语在向量空间靠近、能捕捉时态/单复数）。

## 5. 贡献

1. 提出 RNN Encoder–Decoder：变长序列到变长序列的条件分布学习框架，后来成为 seq2seq 范式的起点。
2. 提出 GRU 门控单元：比 LSTM 简单，性能相当，广泛用于 RNN/图时序模型。
3. 将神经短语打分融入 SMT，验证有效性；展示学到的短语表示有语义/句法结构。

## 6. 局限与可改进点

1. **固定长度向量 $c$ 是瓶颈**：长句信息压缩到一个向量会丢信息；Bahdanau 2015 用注意力解决（本论文作者之一也参与）。
2. **RNN 串行**：训练难并行、长序列慢。
3. **短语级任务**：未做整句端到端翻译；后续 Sutskever 2014、Bahdanau 2015 推进。
4. **GRU 与 LSTM 谁更好无定论**：不同任务/数据结果不同；Chung 2014 等有比较。
5. 实验规模较小（BLEU 提升约 0.5–1.3），主要贡献是架构而非 SOTA。

## 7. 与本项目的关系

- **基础概念**：理解 LSTM/GRU/seq2seq 的起点；PIAST 的 LSTM 时序模块、PAG 的 TPA-LSTM 都建立在此。
- **GRU 在时空模型里**：TGCN、GCN-LSTM、DCRNN 等常用 GRU/LSTM 做时间单元。
- **EVMamba 的对比**：EVMamba 用双流 Mamba encoder-decoder 替代 RNN encoder-decoder，动机之一就是避免递归误差累积、提高并行度。
- **写论文时**：作为「循环网络基线」引用；说明 GRU 是 LSTM 的简化版，参数量少。

## 8. 关键数字速记

| 项 | 值 |
| --- | --- |
| 隐藏单元 | 编码器/解码器各 1000 |
| 词嵌入/低秩 | 100 维 |
| 输出层 | 500 个 maxout 单元（2 输入池化） |
| 优化 | Adadelta + SGD，ε=1e−6，ρ=0.95 |
| batch | 64 短语对 |
| 训练 | 约 3 天 |
| BLEU | 基线 30.64/33.30；+RNN 31.20/33.87；+CSLM+RNN 31.48/34.64 |

## 9. 译文质量与易错点

1. 作者名音译且排版混乱（「Bart vanMerriënboer」「CaglarGulcehre」连写），著录用英文。
2. 公式 (5)–(8) 的 $h^{\langle t\rangle}$、$r_j$、$z_j$ 在译文中可能 OCR 成 $h\langle t\rangle$；以原文为准。
3. 术语：reset gate → 重置门；update gate → 更新门；maxout → maxout 单元；BLEU → BLEU。
4. 译文「隐藏单元」与「隐藏状态」混用，注意区分。

## 10. 关键术语

RNN Encoder–Decoder、seq2seq、GRU、重置门、更新门、隐藏状态、条件概率、短语表示、SMT、BLEU、Adadelta。
