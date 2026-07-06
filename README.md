# private-eval-notes

一个普通人给自己的审稿 AI 做 private eval 的完整记录。

## 这个仓库是什么

我在用 AI 帮我审查自媒体文案。用了一阵之后我发现一个问题：我只知道它"审得挺认真"，但不知道它靠不靠谱——会不会漏掉严重问题？会不会在健康文案上乱挑毛病？会不会把我的个人风格改成模板腔？

所以我给它做了一套很小的 private eval：5 个测试样本（普通 / 严重 / 隐蔽 / 风格保护 / 无问题），每个样本配一份 ground truth 和通过线，然后拿两版 prompt 在同一批样本上对比。

这个仓库收录的是 2026-06-10 第一次完整 run 的全部材料：eval report、原始 agent 输出、两版 prompt、五个样本和 ground truth。分数、裁定、failure mode 都按当时的原始记录保留，包括不好看的部分（两版 prompt 都没达到"可试用"状态）。没有事后修饰。

## 怎么跟着做

如果你想给自己的 agent 做一个类似的 private eval，我实际走的顺序是这样：

1. **定任务**：写清楚 agent 要干什么、什么算失败。我的任务是"自媒体文案审查"，最怕的失败是漏掉严重风险和误伤个人风格。
2. **写样本**：不是找一篇难文章，而是按失败模式写一组测试件。我用了 5 个：A1 普通问题、A2 严重问题密集、A3 隐蔽问题、A4 风格保护、A5 无问题文本。见 [samples/](samples/)。
3. **写 ground truth**：每个样本提前写好"哪些是真问题、权重多少、什么表述算命中"。这一步最花时间，也最值。
4. **定通过线**：每个样本有自己的指标和门槛（Weighted Recall、严重问题命中率、误报数、风格误伤数），写在样本文件里。
5. **跑**：每个样本给一个干净的 agent 实例（无工具、无历史上下文），两版 prompt 分别跑，原始输出全部存档（见 [outputs/](outputs/)）。
6. **评分**：逐条把 agent 输出映射到 ground truth。会遇到规则没覆盖的情况——比如 agent 发现了 ground truth 里没写的真问题，这时先补 ground truth 再重评，别直接算误报。这类裁定我都记在 report 里。
7. **记 failure mode**：分数本身不是重点，重点是每版 prompt 各自怎么失败的。这决定下一版怎么改。

完整过程和结论见 [report/run-2026-06-10.md](report/run-2026-06-10.md)。

## 文件导航

| 路径 | 内容 |
|---|---|
| [report/run-2026-06-10.md](report/run-2026-06-10.md) | 第一次完整 run 的 eval report：分数总表、逐样本评分要点、评分裁定记录、双向 failure mode、下一步计划 |
| [outputs/run-2026-06-10-raw.md](outputs/run-2026-06-10-raw.md) | 该 run 的原始 agent 输出存档（5 样本 × 2 prompt，未做任何删改） |
| [prompts/v0.1r.md](prompts/v0.1r.md) | 基线 prompt（复原件，r = reconstructed，文件里说明了为什么它的分数不能和早期记录对比） |
| [prompts/v0.2.md](prompts/v0.2.md) | 改进版 prompt 草案，含"改动原因 → 预期改善 → 新风险"对照表 |
| [samples/a2-severe-sample.md](samples/a2-severe-sample.md) | A2 严重问题密集样本 + ground truth（含 run 中升版的 G8）、评分规则、通过标准 |
| [samples/sample-set-v0.1.md](samples/sample-set-v0.1.md) | 第一版 5-sample 样本集设计：总表 + A1/A3/A4/A5 样本、ground truth、通过标准、使用方式 |

## 与视频系列的对应关系

这个仓库是我短视频里"完整的 eval 报告和样本都在仓库里"这句话的兑现。大致对应：

- 讲"为什么要做 private eval"的视频 → 本页 + [samples/sample-set-v0.1.md](samples/sample-set-v0.1.md) 里的样本集设计思路
- 讲"第一次完整 run 结果"的视频 → [report/run-2026-06-10.md](report/run-2026-06-10.md) + [outputs/](outputs/)
- 讲"prompt 怎么迭代"的视频 → [prompts/](prompts/) 两版对比 + report 里的 Next Action

视频发布后会把对应链接补在这里。

## 边界

- 本仓库是学习记录，不构成任何专业建议。样本里出现的法律、合同、融资等表述全部是为测试故意写的错误示例（比如"被美国所有法院认可"），不指向任何真实产品、公司或事件，也不代表任何法律判断。
- 五篇测试文案均为测试用途虚构，不是真实发布稿。
- 结论只在这套样本和这两版 prompt 的范围内成立，不能外推为"某个模型/工具靠不靠谱"的一般结论。
- 文中引用到的更早期私有笔记（如 2026-05-17 的第一次评分报告）未收录，相关位置有一句话说明；仓库内文件之间的引用已改为相对路径。
