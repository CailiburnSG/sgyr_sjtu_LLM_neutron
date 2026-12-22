# 4.2 B1：固定检索依据下的参考示例引导与平台效应

> 讨论稿，摘自 `04_evaluation_zh.tex`，修改暂未同步至 LaTeX 正文；图表在本章草稿中编号，原 LaTeX 标签保留在注释中。

<!-- B1 K–n 热力图在原 LaTeX 中与 4.1 的表格共用浮动环境，此处移至对应的 4.2 节。 -->

在 BM25 技术依据不变的前提下，引入少量参考示例即可扭转 B1 在无参考示例时的低准确率，但准确率在 8 个参考示例后趋于平缓。我们提供 4 至 8 个参考示例后，B1 在各 $K$ 下的 $\mathrm{Acc}$ 便由不足 0.50 迅速升至 0.706–0.800 并进一步跨过 0.939；不同 $K$ 的 $\mathrm{MF1}$ 变化曲线也在 $n=8$ 处迅速收拢（图 4-1(a)(b)、图 4-2），此时参考示例数量比技术依据数 $K$ 更能决定 B1 的建议准确性。

此后继续扩充参考示例呈现明显的边际效应递减：参考示例达到 16 个时，B1 的 $\mathrm{Acc}$ 与 $\mathrm{MF1}$ 整体已接近 0.99；再增至 20 个，两项指标几乎不再变化，仅将评价集的总 Token 消耗从 1.29M–3.31M 推高至 1.58M–4.07M（图 4-1(d)）。

与较高的建议准确率相比，B1 的 $\mathrm{SCA\mbox{-}F1@K}$ 始终偏低，最高仅停留在 0.411–0.530（图 4-1(c)）。随着参考示例增加，B1 在 $\mathrm{SCA\mbox{-}F1@K}$ 上的小幅上升主要源于建议正确率的提高，使更多案例得以计入有效匹配，最终贴近表 4-1 中 BM25 自身的 $\mathrm{SF1@K}$ 上限（0.4188–0.5374）。参考示例使 B1 能在夹杂无关条文的检索结果中选对检查建议，却无法改善 BM25 检索出的技术依据本身；若我们仅看最终建议准确率，随报告附带的技术依据不够准确的问题便会被掩盖。

<a id="fig-b1-k-n"></a>

<!-- LaTeX label: fig:b1-k-n -->

**图 4-1：B1 固定示例实验中 $K$ 与 $n$ 对最终行动表现、证据--行动联合质量和 token 成本的影响。颜色和单元标注均表示三个冻结示例池上的均值；$\mathrm{SCA\mbox{-}F1@K}$ 要求候选证据语义与最终行动同时正确，token cost 表示单个示例池完成 60 例评估的总 token 消耗。**

**(a) $\mathrm{Acc}$**

![图 4-1：b1_kn_acc_heatmap](../../figs/b1_kn_acc_heatmap.png)

**(b) $\mathrm{MF1}$**

![图 4-1：b1_kn_mf1_heatmap](../../figs/b1_kn_mf1_heatmap.png)

**(c) $\mathrm{SCA\mbox{-}F1@K}$**

![图 4-1：b1_kn_sca_f1_heatmap](../../figs/b1_kn_sca_f1_heatmap.png)

**(d) Token cost（平均总 token/池）**

![图 4-1：b1_kn_token_cost_heatmap](../../figs/b1_kn_token_cost_heatmap.png)

<a id="fig-b1-n-mf1"></a>

<!-- LaTeX label: fig:b1-n-mf1 -->

**图 4-2：B1 固定示例学习曲线：不同候选证据数量 $K$ 下的宏平均 F1 值 $\mathrm{MF1}$。$n=0$ 表示 B1 零样本**

![图 4-2：b1_n_mf1_lines](../../figs/b1_n_mf1_lines.png)
