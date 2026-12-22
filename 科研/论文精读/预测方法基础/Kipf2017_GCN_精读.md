# Kipf & Welling 2017 GCN 精读

## 0. 文献信息

| 项 | 内容 |
| --- | --- |
| 标题 | Semi-Supervised Classification with Graph Convolutional Networks |
| 作者 | Thomas N. Kipf、Max Welling（阿姆斯特丹大学；Welling 兼 CIFAR） |
| 出处 | ICLR 2017 |
| 预印本 | arXiv:1609.02907v4 |
| 本地文件 | `Kipf2017_GCN_译文.pdf`（14 页） |
| 代码 | https://github.com/tkipf/gcn |

## 1. 一句话概括

提出**图卷积网络（GCN）**：从谱图卷积的一阶近似出发，得到极简的逐层传播规则 $\tilde D^{-1/2}\tilde A\tilde D^{-1/2}HW$，只需少量标签就能在半监督节点分类（Cora/Citeseer/Pubmed）上显著优于当时方法，复杂度与边数线性。

## 2. 研究问题与动机

- **任务**：图上节点分类（如引文网络中论文分类），只有一小部分节点有标签 → 半监督学习。
- 传统图半监督（标签传播、流形正则）在损失里加图拉普拉斯正则，假设「相连节点标签相同」，限制建模能力。
- 图神经网络早期（Gori 2005、Scarselli 2009）需迭代到不动点，效率低；Duvenaud 2015 需按度数学权重，难扩展。
- 目标：直接用一个神经网络 $f(X,A)$ 编码图结构，只对带标签节点用监督损失训练，让梯度通过邻接矩阵传播到无标签节点。

## 3. 方法

### 3.1 谱图卷积与一阶近似

图上的频谱卷积：
$$
g_\theta\star x=U g_\theta U^\top x
$$
其中 $U$ 是归一化拉普拉斯 $L=I_N-D^{-1/2}AD^{-1/2}=U\Lambda U^\top$ 的特征向量矩阵。直接算 $U$ 代价 $O(N^2)$ 且特征分解贵。

用切比雪夫多项式截断近似（Hammond 2011）：
$$
g_{\theta'}(\Lambda)\approx\sum_{k=0}^K\theta'_k T_k(\tilde\Lambda)
$$
其中 $\tilde\Lambda=\frac{2}{\lambda_{max}}\Lambda-I_N$。对应卷积 $g_{\theta'}\star x\approx\sum_{k=0}^K\theta'_k T_k(\tilde L)x$，是 $K$ 局部化的（只看 $K$ 跳邻居），复杂度 $O(|E|)$。

### 3.2 逐层线性模型

限制 $K=1$（每层只看 1 跳），并近似 $\lambda_{max}\approx2$：
$$
g_{\theta'}\star x\approx\theta'_0 x+\theta'_1(L-I_N)x
=\theta'_0 x-\theta'_1 D^{-1/2}AD^{-1/2}x
$$
进一步令 $\theta=\theta'_0=-\theta'_1$（减少参数防过拟合）：
$$
g_\theta\star x\approx\theta\left(I_N+D^{-1/2}AD^{-1/2}\right)x
$$
但 $I_N+D^{-1/2}AD^{-1/2}$ 特征值在 [0,2]，深层重复会数值不稳定/梯度爆炸；用**重归一化技巧**：
$$
I_N+D^{-1/2}AD^{-1/2}\ \to\ \tilde D^{-1/2}\tilde A\tilde D^{-1/2},\quad
\tilde A=A+I_N,\ \tilde D_{ii}=\sum_j\tilde A_{ij}
$$

### 3.3 传播规则

推广到 $C$ 通道输入、$F$ 个滤波器：
$$
Z=\tilde D^{-1/2}\tilde A\tilde D^{-1/2}X\Theta,\qquad \Theta\in\mathbb R^{C\times F}
$$
复杂度 $O(|E|FC)$（稀疏-稠密矩阵乘）。

多层 GCN：
$$
H^{(l+1)}=\sigma\left(\tilde D^{-1/2}\tilde A\tilde D^{-1/2}H^{(l)}W^{(l)}\right),\quad H^{(0)}=X
$$

### 3.4 两层半监督模型

$$
Z=f(X,A)=\text{softmax}\left(\hat A\,\text{ReLU}(\hat A X W^{(0)})W^{(1)}\right),\quad
\hat A=\tilde D^{-1/2}\tilde A\tilde D^{-1/2}
$$

- $W^{(0)}\in\mathbb R^{C\times H}$（隐藏层 $H$ 个特征），$W^{(1)}\in\mathbb R^{H\times F}$（$F$ 类）。
- 损失：只对带标签节点算交叉熵：
  $$
  \mathcal L=-\sum_{l\in\mathcal Y_L}\sum_{f=1}^F Y_{lf}\ln Z_{lf}
  $$
- 训练：全批量梯度下降（数据可放入内存时可行）、dropout、Adam lr 0.001、最多 200 epoch、早停窗口 10；稀疏 $A$ 内存 $O(|E|)$。
- 另一解释：与 Weisfeiler-Lehman 图同构算法类似（附录 A）。

## 4. 实验

### 4.1 数据集

| 数据集 | 节点 | 边 | 类别 | 标签数 | 特征维度 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Citeseer | 3 327 | 4 732 | 6 | 3 703 | — |
| Cora | 2 708 | 5 429 | 7 | 1 433 | — |
| Pubmed | 19 717 | 44 338 | 3 | 500 | — |
| NELL | 65 755 | — | — | — | 61 278 |

- 引文网络：每类只用 20 个标签训练，但用所有特征向量。
- 超参：Citeseer/Cora/Pubmed 用 dropout 0.5、L2 $5\times10^{-4}$、隐藏单元 16；NELL 用 dropout 0.1、L2 $1\times10^{-5}$、隐藏单元 64。

### 4.2 结果（分类准确率 %，100 次运行平均）

| 方法 | Citeseer | Cora | Pubmed | NELL |
| --- | ---: | ---: | ---: | ---: |
| ManiReg | 60.1 | 59.5 | 70.7 | 21.8 |
| SemiEmb | 59.6 | 59.0 | 71.1 | 26.7 |
| LP | 45.3 | 68.0 | 63.0 | 26.5 |
| DeepWalk | 43.2 | 67.2 | 65.3 | 58.1 |
| ICA | 69.1 | 75.1 | 73.9 | 23.1 |
| Planetoid* | 64.7 | 75.7 | 77.2 | 61.9 |
| **GCN** | **70.3** | **81.5** | **79.0** | **66.0** |
| GCN（随机切分） | 67.9±0.5 | 80.1±0.5 | 78.9±0.7 | 58.4±1.7 |

- 训练时间（秒）：Citeseer 7 s、Cora 4 s、Pubmed 38 s、NELL 48 s。
- 传播模型消融（表 3）：重归一化技巧最好（70.3 / 81.5 / 79.0），切比雪夫 $K=3$ 为 69.8/79.5/74.4，一阶模型 68.3/80.0/77.5，单参数 69.3/79.2/77.4，MLP 46.5/55.1/71.4。
- 深度：2 层最好，层数增加性能下降（过平滑/参数多）。

## 5. 贡献

1. 提出简单、行为良好的逐层图传播规则，从谱图卷积一阶近似推导，并给重归一化技巧。
2. 两层 GCN 做半监督节点分类，精度与速度均优于 SOTA。
3. 复杂度与边数线性，可扩展到大图。
4. 成为后续几乎所有图神经网络/时空图模型的起点。

## 6. 局限与可改进点

1. **固定邻居权重**：权重由度归一化决定，不能像 GAT 那样按邻居重要性自适应；PIAST 消融显示 GAT 优于 GCN。
2. **谱方法依赖固定图结构**：训练好的模型难直接迁移到不同结构的图（归纳性弱）；GraphSAGE/GAT 改进。
3. **层数受限**：堆深了过平滑，通常 2–3 层；难以捕获长程高阶邻域。
4. **全批量训练**：原版要求整图放内存；大规模图需采样（GraphSAGE 等）。
5. **静态图**：不建模时间变化；需与 RNN/注意力/扩散卷积结合做时空预测。

## 7. 与本项目的关系

- **图建模基础**：理解 PIAST/PAG 中 GAT 的前置知识；GCN 是 PIAST/PAG 的基线（两者都用 GAT 替代 GCN）。
- **时空图基线**：GCN-LSTM、TGCN、DCRNN、STGCN 等时空模型的空间模块都是 GCN 变体。
- **本项目建图**：$G_{geo}$、$G_{sim}$、$G_{adj}$ 三类图；GCN 可直接作为空间编码器基线，GAT 作为改进。
- **写论文时**：引用 GCN 说明「空间关系用图卷积建模」的标准做法，再用 GAT 说明「邻居权重应数据驱动」。

## 8. 关键数字速记

| 项 | 值 |
| --- | --- |
| 传播规则 | $\tilde D^{-1/2}\tilde A\tilde D^{-1/2}HW$ |
| 复杂度 | $O(|E|FC)$ |
| 层数 | 2 层最佳 |
| 隐藏单元 / dropout / L2 | 16 / 0.5 / 5e−4 |
| Cora / Citeseer / Pubmed | 81.5 / 70.3 / 79.0 |
| NELL | 66.0 |
| 每类标签 | 20 个 |

## 9. 译文质量与易错点

1. 作者名译作「托马斯·N·基普夫」「马克斯·韦林」，著录用英文。
2. 公式 (2)(7)(8) 的 $\tilde A$、$\tilde D$、$\hat A$ 符号在译文中可能丢波浪号/帽子，引用以原文为准。
3. 「重整化技巧」应为「重归一化技巧（renormalization trick）」。
4. 表 2 中 Pubmed 的 79.0 被写成「79。0」，注意 OCR 标点。

## 10. 关键术语

图卷积、谱图卷积、拉普拉斯矩阵、切比雪夫多项式、一阶近似、重归一化技巧、自环、半监督节点分类、传播规则、过平滑。
