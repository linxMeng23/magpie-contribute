# Magpie 社区贡献指南

怎样让 [yetone/magpie](https://github.com/yetone/magpie) 的维护者愿意试你的补丁，并把它带进 `main`？

**第一次贡献，优先找维护者已经说清预期、最新主线仍有缺口、你能亲手复现的问题。** 把触发条件写进测试，再证明错误实现会让测试失败。投稿时给出一笔能单独取用的提交，让评审者拿到同一份代码就能重跑。

[读评审案例](docs/reviews.md) · [复制 AI 提示词](prompts/contribute.md) · [写投稿与跟进](docs/submission.md) · [看已采纳的修复](docs/claude-signin.md) · [核对样本](evidence/README.md)

> 社区独立整理 · 2026-12-21 核对。文中“维护者回复”指 GitHub 上 `yetone` 账号发布的评论。项目在 [LESSONS.md](https://github.com/yetone/magpie/blob/main/LESSONS.md) 中介绍了 AI 参与评审的方式。下文的选题顺序来自案例分析。

## 先决定把补丁交到哪里

主仓当前的 PR 权限是 `collaborators_only`。普通贡献者依然可以通过 Fork 让代码进入主线，维护者可以直接取用提交，或移植修复并注明共同作者。[主仓社区说明](https://github.com/yetone/magpie/blob/main/README.zh-CN.md#社区) · [贡献与署名规则](https://github.com/yetone/magpie/blob/main/docs/contributors.md#credit-what-a-reporter-gave)

| 当前情况 | 最合适的下一步 |
| --- | --- |
| 主程序有问题，尚无对应讨论 | 按 README 去 [Discord](https://discord.gg/vGSnD3ZKQF) 给出版本、复现步骤和期望结果。涉及产品取舍时先确认方向。 |
| 已有对应 Issue，手里有可复验的修复 | 在自己的 Fork 推送独立分支，在原讨论贴一次固定提交、分支和验证结果。看 [#10913 的提交方式](https://github.com/yetone/magpie/issues/10913)。 |
| 属于现有社区插件 | 读[插件仓规则](https://github.com/magpie-community/plugins)，对现有包按该仓权限开 PR。先查 [AGENTS.md](https://github.com/yetone/magpie/blob/main/AGENTS.md) 确认代码实际运行在哪一侧。 |
| 同时涉及宿主和插件 | 两边分别提交，相互链接，写清兼容关系。[主仓 #10965](https://github.com/yetone/magpie/issues/10965) 与 [插件 PR #2811](https://github.com/magpie-community/plugins/pull/2811) 是一组已落地的范例。 |

## 哪些补丁值得优先做

| 优先考虑 | 最能帮助评审的一条证据 | 案例 |
| --- | --- | --- |
| 评审明确点名的遗漏 | 刻意破坏一个条件，旧测试全过，新测试准确报错 | [#1358](https://github.com/yetone/magpie/issues/1358#issuecomment-6071063232) |
| 误判、数据丢失、用户设置被覆盖 | 一对相近输入，证明错误情形被修复、合法情形保留 | [#10972](https://github.com/yetone/magpie/issues/10972#issuecomment-7904678202) · [#10785](https://github.com/yetone/magpie/issues/10785#issuecomment-7869698239) |
| 能量化的界面或性能回归 | 同一屏宽、语言或负载下的前后对照，以及能自动失败的断言 | [#10828](https://github.com/yetone/magpie/issues/10828#issuecomment-7880027450) · [#1328](https://github.com/yetone/magpie/pull/1328#issuecomment-6065830729) |

**先讨论再开工的改动**包括新增聚合服务、工作流、新依赖、系统信任和 `site/`。维护者可能需要先确认产品方向或额外风险，即使代码和测试已经通过初审。[#1333](https://github.com/yetone/magpie/pull/1333#issuecomment-6063428124) · [#10789](https://github.com/yetone/magpie/issues/10789#issuecomment-7868813030)

历史样本中，23 个已合并 PR 改动文件数的中位数为 4，15 个 GitHub 标为关闭未合并的 PR 为 3。两组都改过测试文件。评审具体看的是**测试能否发现错误、改动范围是否正确，以及主线是否已经解决了它**。例如两份正确的分页修复，较早的 [#1324](https://github.com/yetone/magpie/pull/1324) 合入后，[#1335](https://github.com/yetone/magpie/pull/1335#issuecomment-6063664634) 就重复了。[样本与局限](evidence/README.md)

## 从一个问题走到一笔上游提交

1. **找证据。** 读讨论最后几条评论，用报错、函数名、测试名搜已关闭的 PR、Issue 和最新提交。有人贴过分支时，先验证它还缺什么。
2. **让 AI 复现。** 写清触发条件、错误结果、正确结果和一个必须保留的相邻行为。让 AI 先交出失败断言，再写最小修复。[直接复制提示词](prompts/contribute.md)
3. **自己看一次 diff。** 检查有没有删旧测试、碰真实配置、改动无关文件。将命令、失败原文、通过结果和未测项目写进提交正文。[验收标准](https://github.com/yetone/magpie/blob/main/docs/code-standards.md#acceptance-criteria)
4. **交给维护者复验。** 再查一次上游，记录最终基线和分支 SHA，在对应讨论给出一条具体请求。评审后沿用原线程更新。[中英文模板](docs/submission.md)
5. **核对结果。** 找到上游提交，检查实际差异、作者或共同作者和发布版本。遇到“已在本地试合”，继续看评审结论。[如何识别采纳](docs/submission.md#判断进度)

## 怎样让对方容易回复

维护者打开消息后，最好能立刻回答三个问题。**我怎样触发它？怎样判断修对了？我要看哪一笔提交？** 用一行说明用户影响，给一条最能区分新旧行为的失败断言，附固定 SHA，最后请对方确认一个具体边界。代码有更新时，在原线程给出新 SHA 和本轮验证结果。

近期检索到的 45 条正文含 “fix branch” 的 Issue 中，有 20 条收到了 `yetone` 账号的回复，其中 18 条来自同一位发帖者。这里能观察到评审怎样发生，样本过于集中，难以估计新手获回复的概率。[45 条记录](evidence/README.md#现在的-issue-投稿)

## 从 Fork 到发布 · is-pan 的登录状态修复

Claude 账号重新登录成功，界面却仍提示需要登录。贡献者 is-pan 对比两个 API 的返回值，定位到用量缓存保留了旧错误，再用三项测试覆盖重新登录、旧请求晚返回和额度保留。yetone 复验后保留贡献者署名，合入主线并发布 v0.1.6949。

[案例拆解](docs/claude-signin.md) · [原始投稿](https://github.com/yetone/magpie/issues/10913) · [维护者回复](https://github.com/yetone/magpie/issues/10913#issuecomment-7890879757) · [上游提交](https://github.com/yetone/magpie/commit/172a0decf938b49634e2994b24096bf09a0a995d)
