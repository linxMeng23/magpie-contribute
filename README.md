# Magpie Contribute

把一个 [Magpie](https://github.com/yetone/magpie) 问题交给编程 AI，拿到一份自己能检查、维护者能复验的补丁。这份中文指南由社区独立维护。

[给 AI 的执行说明](SKILL.md) · [按场景复制提示词](prompts/contribute.md) · [投稿与评审回复](docs/submission.md) · [参与维护本指南](CONTRIBUTING.md)

## 直接交给 AI

复制下面这段话，填好最后一行，交给能读取 GitHub、操作本地仓库和运行测试的编程助手。默认做到本地提交。若已确认目标仓库接受 PR，可直接使用[从修复到开 PR 的提示词](prompts/contribute.md#从修复到开-pr)。

```text
请按 https://github.com/linxMeng23/magpie-contribute/blob/main/SKILL.md 工作。
先确认问题在最新上游仍然存在，检查已有补丁。条件成立后，只修这一项，
交付本地提交、可复跑的验证结果和投稿草稿。不要推送或发消息。
我的目标是 <具体 Issue、评审评论链接，或复现步骤与预期结果>。
```

助手打不开 GitHub 页面时，可附上 [SKILL.md 原文](https://raw.githubusercontent.com/linxMeng23/magpie-contribute/main/SKILL.md)、上游源码和讨论记录。没有指定目标时，先明确问题，避免 AI 自行挑选案例投稿。

已经有了线索或补丁？直接[核实问题](prompts/contribute.md#核实一条线索)、[复审提交](prompts/contribute.md#复审已有补丁)、[授权投稿](prompts/contribute.md#按权限投稿)或[回应评审](prompts/contribute.md#回应评审)。

## 收到补丁后，检查三件事

| 要回答的问题 | 可以核对的证据 |
| --- | --- |
| 还需要改吗？ | 上游基线 SHA、维护者确认的预期、最近的相关提交和其他人已给出的方案。已有等效修复时，到这里结束。 |
| 修对了吗？ | 同一条命令在修复前出现预期的断言失败，修复后通过。再给一个相近输入，证明原本正确的行为仍在。纯补测时，在临时副本中重现错误。 |
| 别人能复验吗？ | 一笔范围清楚的提交，正文含测试名、实际命令、结果和未测项。投稿时给固定提交链接和最短复现步骤。 |

在 [ManTouMT 的搜索去重修复](https://github.com/yetone/magpie/issues/10770)中，`/docs/a%2Fb` 与 `/docs/a/b` 可以指向两份文档，应同时保留。`%2f` 和 `%2F` 只是大小写不同，仍要去重。[维护者临时撤去修复](https://github.com/yetone/magpie/commit/edf9e7c72c08512d975e18fab5b8952009a345cd)后，两项测试都失败，恢复补丁后通过。[该修复已发布](https://github.com/yetone/magpie/issues/10770#issuecomment-7869313108)。可以用它[试跑一次只读核查](prompts/contribute.md#用已完成的案例试跑)。

## 补丁交到哪里

**截至 2026-12-21，`yetone/magpie` 仅允许协作者创建 PR。** 投稿当天先查目标仓库的规则和账号权限。

- **主程序**　新问题按[主仓说明](https://github.com/yetone/magpie/blob/main/README.zh-CN.md#社区)去 Discord 讨论。已有直接相关的 Issue 且适合补充时，可在原帖附上 Fork 分支、固定提交和验证结果。[上游说明了如何取用和署名](https://github.com/yetone/magpie/blob/main/docs/contributors.md#credit-what-a-reporter-gave)。
- **现有社区插件**　确认运行的是哪个包，按 [magpie-community/plugins 的规则](https://github.com/magpie-community/plugins#checking-a-package)测试。仓库和账号均允许时，向该仓库开 PR。

## 从评审记录学习

- [同一位作者，为什么一份修复被判重复、另一份获准合入？](docs/reviews.md#从重复修复到合入) 追踪一条评审意见如何变成补丁，再由另一位贡献者补齐测试。
- [一次登录成功后，界面为什么仍报错？](docs/claude-signin.md) 看 is-pan 如何定位、验证、提交，直到维护者确认发布。
- [39 个历史 PR 与 45 条 Issue](evidence/README.md) 提供原始链接、筛选方法和局限。案例用于学习评审方法，均不作为待认领任务。
