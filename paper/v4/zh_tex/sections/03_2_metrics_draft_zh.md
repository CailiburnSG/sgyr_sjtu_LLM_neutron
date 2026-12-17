# 3.2 定量评价

<!-- 讨论稿，修改暂未同步至 03_framework_zh.tex；公式从 1 开始编号，保留公式的原 LaTeX 标签存于注释中。 -->
<!-- LaTeX label: sec:precheck-metrics -->

我们将已标注案例划分为示例集与评价集：示例集用于向 LLM 提供参考案例，评价集（共 $N$ 个案例）用于将选出的证据及检查建议与预先标注的参考结果进行对比。本节评价指标均在评价集上计算（数据集划分与示例配置见第 3.3 节）；凡按单个案例计算的指标，最终均报告其在 $N$ 个评价案例上的算术均值，分式分母为零时对应指标记为 $0$。

在证据库中，不同来源的技术资料常围绕同一中子电流监测机制或异常成因给出相近说明；若严格按证据编号逐一比对，会将内容等效的其他证据误判为错误，因此我们改为比对证据所涉及的技术主题。对任一评价案例，将其预先标注的参考证据所含主题去重汇总，记为该案例应涵盖的主题集合 $\mathcal{U}^{*}$；同理，将选出的 $K$ 条候选证据所含主题记为 $\hat{\mathcal{U}}_{K}$。围绕两者的重合部分 $\hat{\mathcal{U}}_{K} \cap \mathcal{U}^{*}$，我们计算三项指标：其一为主题精确率（$\mathrm{SP@K}$），计算所选证据涉及的主题中属于该案例应有主题的比例，用于考察混入了多少无关主题；其二为主题召回率（$\mathrm{SR@K}$），计算该案例应有主题被所选证据覆盖的比例，用于考察关键技术依据是否存在遗漏；其三为两者的调和平均数，即主题 F1 值（$\mathrm{SF1@K}$），只有当主题精确率与主题召回率同时保持较高水平时该值才会较高，从而兼顾对误选与漏选的约束：

<!-- 术语核对：当前评分使用 card_semantic_units_v1.csv 中的 semantic_unit_id，与第 3.1 节证据库中的 topic_tags 分别维护。本稿沿用“技术主题”表述，同步正式正文前需统一这两种标签的称呼。 -->
<!-- LaTeX labels: eq:semantic-precision, eq:semantic-recall, eq:semantic-f1 -->

$$
\mathrm{SP@K} = \frac{\vert{}\hat{\mathcal{U}}_{K} \cap \mathcal{U}^{*}\vert{}}{\vert{}\hat{\mathcal{U}}_{K}\vert{}},
\qquad
\mathrm{SR@K} = \frac{\vert{}\hat{\mathcal{U}}_{K} \cap \mathcal{U}^{*}\vert{}}{\vert{}\mathcal{U}^{*}\vert{}},
\qquad
\mathrm{SF1@K} = \frac{2\,\vert{}\hat{\mathcal{U}}_{K} \cap \mathcal{U}^{*}\vert{}}{\vert{}\hat{\mathcal{U}}_{K}\vert{} + \vert{}\mathcal{U}^{*}\vert{}}.
\tag{1}
$$

前三个指标侧重衡量主题匹配的精细比例，但在中子电流异常的实际排查中，我们还需快速判断筛选出的这批技术证据对当前异常是否具备基本的参考价值，以便在结果完全偏题时直接略过、免去逐条核对技术条文的耗时。为此，我们将复杂的比例度量简化为是否有效的直接判定，定义证据有效率（$\mathrm{SCC@K}$）：只要筛选出的技术证据命中至少一项该案例应有的技术主题，即视为有效并记为 $1$；若全部偏题则视为无效并记为 $0$，其在评价集上的均值直接反映能够为异常排查提供有效参考的案例比例：

<!-- LaTeX label: eq:semantic-coverage -->

$$
\mathrm{SCC@K} =
\begin{cases}
1, & \vert{}\hat{\mathcal{U}}_{K} \cap \mathcal{U}^{*}\vert{} \ge 1, \\
0, & \vert{}\hat{\mathcal{U}}_{K} \cap \mathcal{U}^{*}\vert{} = 0.
\end{cases}
\tag{2}
$$

然而，证据有效率（$\mathrm{SCC@K}$）仅用于判别筛选出的技术证据对当前中子电流异常是否具备基本参考价值，尚未约束最终输出的检查建议是否准确；在实际排查中，模型仍可能虽检索出相近的异常机理条文却误判了现场检查方向，或检索证据完全偏离当前工况却碰巧猜中检查建议。为严格考核排查结论是否兼具可靠的理论依据与正确的处置指向，设模型输出的检查建议为 $\hat{a} \in \mathcal{A}$，预先标注的参考建议为 $a^{*} \in \mathcal{A}$，我们在主题 F1（$\mathrm{SF1@K}$）的基础上引入建议正确性的门槛判别，定义正确建议下的主题 F1（$\mathrm{SCA-F1@K}$）：仅当检查建议与参考建议一致时保留当前 $\mathrm{SF1@K}$ 得分，一旦建议误判则直接归零：

<!-- LaTeX label: eq:semantic-action-pair-f1 -->

$$
\mathrm{SCA-F1@K} =
\begin{cases}
\mathrm{SF1@K}, & \hat{a} = a^{*} \\
0, & \hat{a} \neq a^{*}
\end{cases}
\tag{3}
$$

在此基础上，我们统计评价集中检查建议判别正确的案例数 $N_{\mathrm{corr}}$ 占案例总数 $N$ 的比例，作为检查建议准确率（$\mathrm{Acc}$），直观衡量中子电流异常检查建议的整体正确率。然而，当四类检查建议对应的异常案例分布不均时，若模型偏向高频建议，整体准确率仍可能虚高；为此，我们从每类建议 $a \in \mathcal{A}$ 的视角分别统计判别结果：将该类建议在全部案例中被正确选出、误选入和漏选出的次数分别记为 $TP_a$、$FP_a$ 和 $FN_a$，先按调和平均计算各类中子电流检查建议的判别得分，再对四类建议的得分等权取算术平均，得到所有中子电流建议类别的整体平均 F1（$\mathrm{MF1}$），以均衡考核模型对各类异常建议的识别能力：

<!-- LaTeX labels: eq:action-accuracy, eq:macro-f1 -->

$$
\mathrm{Acc} = \frac{N_{\mathrm{corr}}}{N},
\qquad
\mathrm{MF1} = \frac{1}{4}\sum_{a \in \mathcal{A}} \frac{2\,TP_a}{2\,TP_a + FP_a + FN_a}.
\tag{4}
$$
