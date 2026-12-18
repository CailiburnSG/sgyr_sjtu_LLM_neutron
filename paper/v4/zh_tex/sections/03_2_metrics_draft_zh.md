# 3.2 定量评价

<!-- 讨论稿，修改暂未同步至 03_framework_zh.tex；公式从 1 开始编号，保留公式的原 LaTeX 标签存于注释中。 -->
<!-- LaTeX label: sec:precheck-metrics -->

我们将已标注案例划分为示例集与评价集：示例集用于向 LLM 提供参考案例，评价集（共 $N$ 个案例）用于将选出的证据及检查建议与预先标注的参考结果进行对比。
在证据库中，因为不同来源的技术资料可能会围绕同一中子电流监测机制或异常成因给出相近的说明，所以在评价集中我们比对各个证据所涉及的技术主题而不是逐一比较证据的具体内容，避免将内容等效的其他证据误判为错误。
对任一评价案例，我们将其预先标注的参考证据所含主题进行汇总，记为该案例应涵盖的技术主题集合 $\mathcal{U}^{*}$；同理，将选出的 $K$ 条证据所含的技术主题记为 $\hat{\mathcal{U}}_{K}$。围绕两者的重合部分 $\hat{\mathcal{U}}_{K} \cap \mathcal{U}^{*}$，我们首先计算三项指标：其一为所选证据中属于该案例已标注技术主题的比例（$\mathrm{SP@K}$）；其二为该案例应有主题被所选证据覆盖的比例（$\mathrm{SR@K}$），用于考察关键技术依据是否存在遗漏；其三为两者的调和平均数（$\mathrm{SF1@K}$），误选与漏选会使$\mathrm{SF1@K}$随之压低或归零。进一步地，为了考察模型基于检索得到的技术条文推导检查建议的有效性，我们以建议的正确性为前提对 $\mathrm{SF1@K}$ 进行约束，记为 $\mathrm{SCA-F1@K}$：当且仅当模型输出的检查建议 $\hat{a}$ 与参考建议 $a^{*}$ 一致时保留 $\mathrm{SF1@K}$：

<!-- 术语核对：当前评分使用 card_semantic_units_v1.csv 中的 semantic_unit_id，与第 3.1 节证据库中的 topic_tags 分别维护。本稿沿用“技术主题”表述，同步正式正文前需统一这两种标签的称呼。 -->
<!-- LaTeX labels: eq:semantic-precision, eq:semantic-recall, eq:semantic-f1, eq:semantic-action-pair-f1 -->

$$
\begin{aligned}
\mathrm{SP@K} &= \frac{\vert{}\hat{\mathcal{U}}_{K} \cap \mathcal{U}^{*}\vert{}}{\vert{}\hat{\mathcal{U}}_{K}\vert{}}, \\[6pt]
\mathrm{SR@K} &= \frac{\vert{}\hat{\mathcal{U}}_{K} \cap \mathcal{U}^{*}\vert{}}{\vert{}\mathcal{U}^{*}\vert{}}, \\[6pt]
\mathrm{SF1@K} &= \frac{2\,\vert{}\hat{\mathcal{U}}_{K} \cap \mathcal{U}^{*}\vert{}}{\vert{}\hat{\mathcal{U}}_{K}\vert{} + \vert{}\mathcal{U}^{*}\vert{}}, \\[6pt]
\mathrm{SCA-F1@K} &=
\begin{cases}
\mathrm{SF1@K}, & \hat{a} = a^{*}, \\
0, & \hat{a} \neq a^{*}.
\end{cases}
\end{aligned}
\tag{1}
$$

前四个指标侧重衡量各个评价案例选择的证据匹配已标注技术主题的精细比例，但在中子电流异常的实际排查中，我们还需要建立一种能够快速判断技术证据是否具备参考价值的评价指标。为此我们定义中子电流异常检查证据检索的有效率（$\mathrm{SCC@K}$）：只要筛选出的技术证据能够对应至少一项该案例应有的技术主题，即视为有效并记为 $1$；若全部偏题则视为无效并记为 $0$。$\mathrm{SCC@K}$在评价集上的均值能为异常排查提供有效参考的案例比例：

<!-- LaTeX label: eq:semantic-coverage -->

$$
\mathrm{SCC@K} =
\begin{cases}
1, & \vert{}\hat{\mathcal{U}}_{K} \cap \mathcal{U}^{*}\vert{} \ge 1, \\
0, & \vert{}\hat{\mathcal{U}}_{K} \cap \mathcal{U}^{*}\vert{} = 0.
\end{cases}
\tag{2}
$$

在此基础上，我们统计评价集中检查建议判别正确的案例数 $N_{\mathrm{corr}}$ 占案例总数 $N$ 的比例，用于直观衡量中子电流异常检查建议的整体正确率（$\mathrm{Acc}$）。然而，当四类检查建议对应的异常案例分布不均时，若模型偏向的高频建议恰好为多数评价案例的标注建议，整体的准确率可能会虚高。为此，我们对每类建议 $a \in \mathcal{A}$ 分别进行统计：将该类建议在全部案例中被正确选出、误选入和漏选出的次数分别记为 $TP_a$、$FP_a$ 和 $FN_a$，先按对各类别的建议进行调和平均计算，再整体取算术平均，得到中子电流异常检查模型对各类建议的识别能力（$\mathrm{MF1}$:

<!-- LaTeX labels: eq:action-accuracy, eq:macro-f1 -->

$$
\mathrm{Acc} = \frac{N_{\mathrm{corr}}}{N},
\qquad
\mathrm{MF1} = \frac{1}{4}\sum_{a \in \mathcal{A}} \frac{2\,TP_a}{2\,TP_a + FP_a + FN_a}.
\tag{3}
$$
