# Veličković 2018 GAT 精读

## 0. 文献信息

| 项 | 内容 |
| --- | --- |
| 标题 | Graph Attention Networks |
| 作者 | Petar Veličković、Guillem Cucurull、Arantxa Casanova、Adriana Romero、Pietro Liò、Yoshua Bengio |
| 单位 | 剑桥大学、UAB 计算机视觉中心、蒙特利尔学习算法研究所（MILA） |
| 出处 | ICLR 2018 |
| 预印本 | arXiv:1710.10903v3 |
| 本地文件 | `Velickovic2018_GAT_译文.pdf`（12 页） |
| 代码 | https://github.com/PetarV-/GAT |

## 1. 一句话概括

提出**图注意力网络（GAT）**：用掩码自注意力为每个节点的邻居动态分配权重，不需要昂贵的矩阵求逆或预先知道图结构，可并行、可处理不同度数节点，并在归纳（未见过的图）与转导任务上都达到/匹配 SOTA。

## 2. 研究问题与动机

- 图结构数据（社交网络、生物网络、引文网络）不是网格，CNN 不能直接用。
- 已有图神经网络分两类：
  - **谱方法**（Bruna 2014、Defferrard 2016、Kipf 2017）：依赖拉普拉斯特征基/固定图结构，难迁移到不同结构的图；
  - **非谱/空间方法**（Duvenaud 2015、Atwood & Towsley 2016、GraphSAGE）：有的需按度学权重、有的需固定邻域采样，权重共享与不同大小邻域难兼顾。
- 注意力机制在序列任务已是事实标准；Vaswani 2017 证明自注意力可独立构建强模型。
- 目标：把自注意力用到图上，**为邻居动态加权**，同时支持归纳学习。

## 3. 方法

### 3.1 图注意力层

输入节点特征 $h=\{h_1,\dots,h_N\}$，$h_i\in\mathbb R^F$；输出 $h'=\{h'_1,\dots,h'_N\}$，$h'_i\in\mathbb R^{F'}$。

**第一步：共享线性变换** $W\in\mathbb R^{F'\times F}$，对每个节点做 $Wh_i$。

**第二步：注意力系数**（只对邻居 $j\in\mathcal N_i$ 算，masked attention）：
$$
e_{ij}=a(W h_i, W h_j)
$$
$e_{ij}$ 表示邻居 $j$ 对节点 $i$ 的重要性。最一般形式允许所有节点互相关注（丢结构信息），GAT 用 mask 只保留一阶邻居（含自环）。

**第三步：softmax 归一化**：
$$
\alpha_{ij}=\text{softmax}_j(e_{ij})=\frac{\exp(e_{ij})}{\sum_{k\in\mathcal N_i}\exp(e_{ik})}
$$

**注意力机制 $a$**：单层前馈网络，权重向量 $\vec a\in\mathbb R^{2F'}$，LeakyReLU 负斜率 0.2：
$$
\alpha_{ij}=\frac{\exp\left(\text{LeakyReLU}\left(\vec a^\top[W h_i\,\|\,W h_j]\right)\right)}
{\sum_{k\in\mathcal N_i}\exp\left(\text{LeakyReLU}\left(\vec a^\top[W h_i\,\|\,W h_k]\right)\right)}
$$

**第四步：聚合**：
$$
h'_i=\sigma\left(\sum_{j\in\mathcal N_i}\alpha_{ij}W h_j\right)
$$

### 3.2 多头注意力

- 中间层：$K$ 个独立注意力头，输出拼接：
  $$
  h'_i=\Vert_{k=1}^K\sigma\left(\sum_{j\in\mathcal N_i}\alpha_{ij}^k W^k h_j\right)
  $$
  输出维度 $KF'$。
- 最后一层（预测层）：用**平均**而非拼接，再套最终非线性（softmax/ sigmoid）：
  $$
  h'_i=\sigma\left(\frac1K\sum_{k=1}^K\sum_{j\in\mathcal N_i}\alpha_{ij}^k W^k h_j\right)
  $$

### 3.3 与相关工作的比较

- **计算高效**：边上的注意力可并行；输出特征计算也可并行；无需矩阵求逆或特征分解。
- **不同度数**：可为邻居任意赋权，不依赖固定邻域大小。
- **归纳学习**：注意力机制只依赖节点特征，不依赖全局图结构，可直接用于训练时未见过的图。
- 可看作 MoNet（Monti 2016）的特例；与关系网络、VAIN 等共享成对聚合思想。

## 4. 实验

### 4.1 转导学习（Cora / Citeseer / Pubmed）

架构：两层 GAT。

- 第一层：$K=8$ 头，每头 $F'=8$ 特征（共 64），ELU 激活；
- 第二层：1 个头输出 $C$ 类，softmax；
- 正则：L2 $\lambda=0.0005$，两层输入 dropout $p=0.6$，对归一化注意力系数也 dropout（相当于每轮随机采样邻域）；
- Pubmed：$K=8$ 输出头、L2 $\lambda=0.001$；
- 优化：Adam，Pubmed lr 0.01，其他 0.005；早停耐心 100 epoch；Glorot 初始化。

结果（分类准确率，100 次运行平均）：

| 方法 | Cora | Citeseer | Pubmed |
| --- | ---: | ---: | ---: |
| MLP | 55.1% | 46.5% | 71.4% |
| ManiReg | 59.5% | 60.1% | 70.7% |
| SemiEmb | 59.0% | 59.6% | 71.7% |
| LP | 68.0% | 45.3% | 63.0% |
| DeepWalk | 67.2% | 43.2% | 65.3% |
| ICA | 75.1% | 69.1% | 73.9% |
| Planetoid | 75.7% | 64.7% | 77.2% |
| 切比雪夫 | 81.2% | 69.8% | 74.4% |
| GCN | 81.5% | 70.3% | 79.0% |
| MoNet | 81.7±0.5 | — | 78.8±0.3 |
| GCN-64* | 81.4±0.5 | 70.9±0.5 | 79.0±0.3 |
| **GAT** | **83.0±0.7** | **72.5±0.7** | **79.0±0.3** |

- Cora/Citeseer 比 GCN 高 1.5%/1.6%；Pubmed 持平（训练样本仅 60 个）。

### 4.2 归纳学习（PPI 蛋白质-蛋白质相互作用）

- 三层 GAT：前两层 $K=4$ 头、每头 256 特征（共 1024），ELU；最后一层 $K=6$ 头、每头 121 特征，平均后 sigmoid（多标签）；
- 中间层跳跃连接；batch 2 张图；无 dropout/L2；
- 结果（微平均 F1，10 次运行平均）：GAT **0.973±0.002**，Const-GAT 0.934±0.006，GraphSAGE* 0.768，GraphSAGE-LSTM 0.612，MLP 0.422，随机 0.396。
- Const-GAT（注意力系数恒为 1，类似 GCN 聚合）比 GAT 低约 0.04，说明**动态注意力权重本身有价值**。
- t-SNE 可视化（Cora 第一层）：节点按 7 类聚簇，边粗细表示注意力系数，可解释。

## 5. 贡献

1. 提出图注意力层：掩码自注意力 + 多头，邻居权重数据驱动。
2. 无需昂贵矩阵运算/特征分解，可并行，可处理不同度数节点。
3. 同时适用于转导与归纳任务；在四个基准上达到/匹配 SOTA。
4. 注意力系数可可视化，提供一定可解释性。

## 6. 局限与可改进点

1. **静态注意力**：每层权重只依赖当前节点特征，不显式建模时间变化；时序预测需与 RNN/注意力/图结构结合。
2. **只算一阶邻居**（单层）；多层堆叠才看多跳，但会过平滑。
3. **边特征未利用**：原始 GAT 只对节点特征算注意力；后续 GATv2、带边特征的变体改进。
4. **计算量随边数增长**：每层对所有边算注意力，大图/稠密图开销高。
5. **可解释性有限**：注意力系数高不等于因果重要；PAG 指出数据驱动注意力仍可能误读价格关系。
6. 实验中 Pubmed 因训练样本少需特殊设置（8 输出头、更强 L2）。

## 7. 与本项目的关系

- **PIAST 的空间模块**：4 头、2 层 GAT，节点是 247 个 TAZ，边是区域共享边界；PIAST 用 GAT 替代 GCN，因为 GAT 能学邻居权重。
- **PAG 的图嵌入**：GAT + 动量残差连接（缓解过平滑）。
- **本项目建图**：$G_{geo}$、$G_{sim}$、$G_{adj}$；GAT 是空间编码器的首选基线，可与 GCN 对比。
- **可批评点**：静态图 + 静态注意力；价格变化引起的区域溢出是时变的，GAT 的固定注意力可能不够——可作为本项目引入动态图/时序注意力的动机。

## 8. 关键数字速记

| 项 | 值 |
| --- | --- |
| 注意力分数 | LeakyReLU($\vec a^\top[Wh_i\|Wh_j]$)，负斜率 0.2 |
| 归一化 | softmax over 邻居 |
| 转导架构 | 2 层；第一层 8 头×8 特征；第二层 1 头 |
| dropout / L2 | 0.6 / 0.0005（Pubmed 0.001） |
| 学习率 | Cora/Citeseer 0.005；Pubmed 0.01 |
| 结果 | Cora 83.0%、Citeseer 72.5%、Pubmed 79.0% |
| PPI | micro-F1 0.973；Const-GAT 0.934 |
| 相对 GCN | Cora +1.5%、Citeseer +1.6% |

## 9. 译文质量与易错点

1. 作者名被音译（Petar Veličković、Guillem Cucurull、Arantxa Casanova、Pietro Liò 等），且出现 `<样式 id='...'>` 标签残留；著录以英文原文为准。
2. 术语：masked self-attention → 掩码自注意力；multi-head → 多头；inductive/transductive → 归纳/转导；attention coefficients → 注意力系数。
3. 公式 (3) 的 $\vec a^\top$、拼接符号 $\|$ 在译文中可能乱码，引用查原文。
4. 「Const-GAT」在译文表 3 写作「Const‑GAT」，别漏。

## 10. 关键术语

GAT、图注意力层、掩码注意力、注意力系数、多头注意力、LeakyReLU、归纳学习、转导学习、MoNet、GraphSAGE、Const-GAT、PPI。
