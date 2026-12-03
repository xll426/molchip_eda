# 三个原始工件的核对记录

核对日期：2026-09-20。这里保存公开原始文件，不是本次生成的实验结果。**本次只做静态源码与论文交叉检查，没有执行 mutation campaign、仿真、形式验证或综合。**

## 1. adder_8bit：能确认 cout 漏检，不能确认论文所说的 sum 取反实例

关联：[GateTruth 原文](https://arxiv.org/abs/2608.12635v1)、[定向笔记](../GateTruth/论文深度讲解.md)。

RTLLM 固定 commit：`41b26896e33b536940116a975626455eed3de65e`。本地保存[规格](adder8_design_description.txt)、[测试](adder8_testbench.v)、[参考 RTL](adder8_verified_adder_8bit.v)。

测试第 20–21 行连接 sum、cout，第 31 行的结果检查为：

```verilog
error = (sum !== a + b + cin) ? error+1 : error;
```

其余结果判据未使用 cout。**cout 没有被检查**是从该文件可直接确认的事实。这里不追加断言上述表达式的位宽处理正确，也不据静态阅读宣称已复现实验。

论文正文把具体 survived 例子描述为和输出取反；但[作者单例 JSON](gatetruth_adder8.json)只给出 `continuous output is inverted`，没有变异源码或端口。原始 RTL 顶层连续赋值连接 cout，子模块又有组合和/进位赋值，不能仅凭算子名字唯一确定实际变异目标。

还有一项对应限制：JSON 内 `source_sha256` 和 `testbench_sha256` 与本次取得的上游原始文件哈希不同。作者记录了临时 module alias，其他预处理不能仅从 JSON 确定。虽然 vendor_commit 一致，仍不能声称已取得作者运行时完全相同的输入字节。因此，本资料采用“原始 TB 存在 cout 检查缺口”的窄结论，保留对论文具体 sum 取反叙述的疑问。

[公开汇总](gatetruth_summary.md)记录 46 个可审计设计、775 个变异，440 killed、320 survived、15 indeterminate；这是作者结果，未由本次重跑。95% 是作者阈值，变异存活不是真实模型输出错误率。

## 2. radix2_div：规格没有列出测试要求的 res_ready 输入

关联：[VeriRefine 原文](https://arxiv.org/abs/2607.18519)、[补充笔记](../VeriRefine/RTL生成问题证据补充_20260920.md)。

沿用上述 RTLLM commit。[规格](radix2_design_description.txt)的输入列表没有 res_ready；[测试](radix2_testbench.v)第 9 行声明该信号，第 22 行连接 `.res_ready(res_ready)`，第 53、76 行驱动它；[参考 RTL](radix2_verified_radix2_div.v)提供了这个端口。

这支持“规格与测试所需接口不完整对应”，不需要先把模型失败归因于推理能力。它不证明所有 divider 生成失败都源于此，也不等同 GateTruth 对 divider 的 baseline 审计失败根因。

## 3. m2014_q3：K-map 标记与接口映射需要消歧

关联：[RTL-BenchMT 原文](https://arxiv.org/abs/2605.15537v1)。作者仓库固定 commit：`4a773170f80b80a216a6ecb6b5948f53684eee22`。

归档[原规格](benchmt_m2014q3_original.txt)、[修订规格](benchmt_m2014q3_fixed.txt)、[作者分析](benchmt_m2014q3_analysis.md)。K-map 的 x[1]…x[4] 标记与四位接口存在映射歧义，修订明确了索引对应。此处沿用作者对输入问题的分析，不声称本次重跑前后生成通过率。

## 4. 来源固定与可重查范围

9 个上游 RTL/规格/修订工件的逐文件 URL、commit 和 SHA-256 见[artifact_manifest.json](artifact_manifest.json)。GateTruth 的汇总及单例来自作者仓库 main 分支，下载快照另列在[本地快照清单](snapshot_manifest_20260920.json)，不能当作永久固定在线版本。不要混淆上游 vendor commit 与作者 harness commit。

[返回 30 篇报告](../RTL生成与PPA_30篇交叉研读与问题证据_20260920.md)。
