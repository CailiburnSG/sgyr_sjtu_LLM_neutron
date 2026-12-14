# 3.2 定量评价

> 讨论稿，基于 `03_framework_zh.tex` 的第3.2节整理，修改暂未同步至 LaTeX 正文；公式在本草稿中从1开始编号，保留公式的原 LaTeX 标签存于注释中。

<!-- LaTeX label: sec:precheck-metrics -->

我们将已标注案例分为示例集和评价集。示例集中的案例作为参考示例加入提示，帮助 LLM 理解事件、证据与检查建议之间的对应关系；评价集中的案例用于检验工作流的选择结果。对于评价案例，工作流根据事件信息选择证据和检查建议，其结果再与该案例预先标注的参考证据和检查建议进行比较。本节介绍的评价指标均在评价集上计算，评价集的构成及示例的使用方式见第 3.3 节。

不同证据可能提供相近的技术依据，因此我们根据预先标注的语义标签比较所选证据与参考证据。记评价集包含 $N$ 个案例，案例 $i$ 的参考证据所对应的语义标签集合为 $\mathcal{U}^{*}_i$，选出的 $K$ 条证据所对应的语义标签集合为 $\hat{\mathcal{U}}_{i,K}$，重复标签在集合中只计一次。

对预测集合 $A$ 和参考集合 $B$，统一用以下公式计算精确度 $\mathrm{Prec}(A,B)$、召回率 $\mathrm{Rec}(A,B)$ 和 F1 值 $\mathrm{F1}(A,B)$：

<!-- LaTeX label: eq:set-precision -->

$$
\mathrm{Prec}(A,B)=
\frac{|A\cap B|}{\max(|A|,1)}.
\tag{1}
$$

<!-- LaTeX label: eq:set-recall -->

$$
\mathrm{Rec}(A,B)=
\frac{|A\cap B|}{|B|}.
\tag{2}
$$

<!-- LaTeX label: eq:set-f1 -->

$$
\mathrm{F1}(A,B)=
\frac{2\,\mathrm{Prec}(A,B)\,\mathrm{Rec}(A,B)}
{\mathrm{Prec}(A,B)+\mathrm{Rec}(A,B)},
\tag{3}
$$

当式（3）的分母为零时，$\mathrm{F1}(A,B)$ 定义为零。

## 1. 语义证据精确度、召回率与 F1 值。
根据上述语义标签集合，语义证据精确度（SP@K）、召回率（SR@K）与 F1 值（SF1@K）分别定义为

<!-- LaTeX label: eq:semantic-precision -->

$$
\mathrm{SP@K}_i=
\mathrm{Prec}(\hat{\mathcal{U}}_{i,K},\mathcal{U}^{*}_i).
\tag{4}
$$

<!-- LaTeX label: eq:semantic-recall -->

$$
\mathrm{SR@K}_i=
\mathrm{Rec}(\hat{\mathcal{U}}_{i,K},\mathcal{U}^{*}_i).
\tag{5}
$$

<!-- LaTeX label: eq:semantic-f1 -->

$$
\mathrm{SF1@K}_i=\mathrm{F1}(\hat{\mathcal{U}}_{i,K},\mathcal{U}^{*}_i).
\tag{6}
$$

SP@K 表示所选证据的语义标签中与参考标签一致的比例；SR@K 表示参考标签被所选证据覆盖的比例；SF1@K 则综合两者。

## 2. 语义候选覆盖率。
语义候选覆盖率（Semantic Candidate Coverage@K，SCC@K）衡量每个案例的候选证据包是否至少包含一项与参考证据一致的语义标签：

<!-- LaTeX label: eq:semantic-coverage -->

$$
\mathrm{SCC@K}_i=
\begin{cases}
1, & \text{若 } \hat{\mathcal{U}}_{i,K}\cap\mathcal{U}^{*}_i\neq\varnothing;\\
0, & \text{否则。}
\end{cases}
\tag{7}
$$

该指标不同于 SR@K：SR@K 关注参考语义标签被覆盖的程度，而 SCC@K 仅回答候选包是否为后续行动选择提供了至少一项可接受的证据依据。其系统级均值表示在全部案例中，系统成功向后续阶段提供可接受候选证据的比例。

## 3. 语义--行动对 F1 值。
仅有语义正确的候选证据并不保证最终检查建议正确；同样，偶然预测正确的行动也不表示其具有与该行动一致的证据依据。为同时评价两者，我们记案例 $i$ 中选出的检查建议为 $\hat{a}_i$，参考建议为 $a_i^{*}$，将每个候选语义标签与选出的检查建议配对，并对参考语义标签和参考建议作同样处理：

<!-- LaTeX label: eq:predicted-semantic-action-pairs -->

$$
\hat{\mathcal{P}}_{i,K}=
\{(u,\hat{a}_i)\mid u\in\hat{\mathcal{U}}_{i,K}\}.
\tag{8}
$$

<!-- LaTeX label: eq:gold-semantic-action-pairs -->

$$
\mathcal{P}^{*}_i=
\{(u,a^{*}_i)\mid u\in\mathcal{U}^{*}_i\}.
\tag{9}
$$

语义--行动对 F1 值定义为

<!-- LaTeX label: eq:semantic-action-pair-f1 -->

$$
\mathrm{SCA\mbox{-}F1@K}_i=
\mathrm{F1}(\hat{\mathcal{P}}_{i,K},\mathcal{P}^{*}_i).
\tag{10}
$$

该指标要求语义单元与行动标签同时匹配。若 $\hat{a}_i\neq a_i^{*}$，预测对与参考对不存在交集，SCA-F1@K 为零；若行动正确，则该指标进一步根据候选证据对参考语义标签集合的覆盖程度给分。因此，它将“行动是否正确”与“该行动是否由一致且相对完整的证据语义支撑”结合起来。

## 4. 最终行动准确率与宏平均 F1 值。
最终行动准确率（Action Accuracy，Acc）衡量选出的检查建议与参考建议一致的案例比例：

<!-- LaTeX label: eq:action-accuracy -->

$$
\mathrm{Acc}=
\frac{1}{N}\sum_{i=1}^{N}\mathbb{I}(\hat{a}_i=a^{*}_i).
\tag{11}
$$

由于四类检查建议在评估集中可能并非完全均衡，本文同时报告宏平均 F1 值（Macro-F1，MF1）。对于任一行动类别 $a\in\mathcal{A}$，定义预测建议为该类别的案例集合与参考建议为该类别的案例集合分别为

<!-- LaTeX label: eq:action-class-sets -->

$$
\hat{\mathcal{I}}_a=\{i:\hat{a}_i=a\},
\qquad
\mathcal{I}^{*}_a=\{i:a_i^{*}=a\}.
\tag{12}
$$

其中，$\hat{\mathcal{I}}_a$ 对应“预测为 $a$”的正类案例，$\mathcal{I}^{*}_a$ 对应“实际为 $a$”的正类案例；其余行动类别均视为该类别的负类。利用式（3），类别 $a$ 的 F1 值为

<!-- LaTeX label: eq:action-class-f1 -->

$$
\mathrm{F1}_{\mathrm{class}}(a)
=
\mathrm{F1}(\hat{\mathcal{I}}_a,\mathcal{I}^{*}_a).
\tag{13}
$$

随后对四类行动作等权平均：

<!-- LaTeX label: eq:macro-f1 -->

$$
\mathrm{MF1}=
\frac{1}{|\mathcal{A}|}\sum_{a\in\mathcal{A}}
\mathrm{F1}_{\mathrm{class}}(a),
\qquad
\mathcal{A}=\{\mathrm{A1},\mathrm{A2},\mathrm{A3},\mathrm{A4}\}.
\tag{14}
$$

## 5. 平均指标。
对逐案例计算的指标，我们报告其在评价集上的均值：

<!-- LaTeX label: eq:mean-metric -->

$$
\overline{M}=\frac{1}{N}\sum_{i=1}^{N}M_i.
\tag{15}
$$

其中，SCC@K 的均值表示至少获得一项可接受候选证据的案例比例；Acc 表示最终检查建议正确的案例比例。这些指标为比较 BM25 与适用性标签机械投票基线、固定 BM25 候选包上的 LLM 行动选择，以及全证据库 LLM 证据选择与行动选择提供了紧凑框架。它们不将系统表现压缩为单一分数，而是分别衡量：（i）候选证据的语义相关性与覆盖完整度；（ii）证据语义与检查建议的联合一致性；以及（iii）最终行动选择的正确性。
