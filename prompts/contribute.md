# 把一个具体任务交给编程 AI

[返回首页](../README.md) · [执行说明](../SKILL.md) · [投稿模板](../docs/submission.md)

选一段复制，替换尖括号。每段都能在新对话中单独使用。需要固定指南版本时，在 GitHub 打开 [SKILL.md](../SKILL.md)，按 `y` 取得包含提交 SHA 的永久链接，替换提示词里的链接。

## 核实一条线索

适合读到一条 follow-up，还不确定主线是否已经解决的情况。

```text
按 https://github.com/linxMeng23/magpie-contribute/blob/main/SKILL.md 的步骤，
只核实 <评审链接或具体问题>，不改代码，不投稿。
给出预期行为的出处、最新上游 SHA、对应实现和现有测试。
检查后续讨论、已关闭的 PR、提交与他人分支，附检索范围和链接。
最后说明还缺什么证据。如果已经解决，指出哪一笔提交解决了它。
```

## 本地修复或补测

```text
按 https://github.com/linxMeng23/magpie-contribute/blob/main/SKILL.md 执行本地修复。
目标是 <链接或脱敏复现步骤>。预期 <应当改变的行为>，同时保留 <相邻行为>。
先查重。确认仍需修改后，在独立分支完成最小补丁、验证和本地提交。
如果目标只缺测试，最终差异只保留测试，用临时反例证明新断言有效。
交付基线、提交、完整 diff、真实失败和通过记录、未测项及投稿草稿。
不要推送、开 PR 或留言。
```

## 从修复到开 PR

适用于目标仓库允许本账号开 PR、个人 Fork 已准备好、愿意授权 AI 完成投稿的情况。只想先检查代码时，用[本地修复](#本地修复或补测)。

```text
按 https://github.com/linxMeng23/magpie-contribute/blob/main/SKILL.md 完成一次贡献。
目标 <具体问题链接>，预期 <可观测的正确行为>，只允许改 <模块或包>。
上游 <所有者/仓库>，目标分支 <base>，个人 Fork <所有者/仓库>，新分支 <head>。
核对上游规则、账号权限、原讨论、当前代码和其他人的修复，确认仍需修改。
用回归测试和相邻行为对照完成修复，按该仓库要求验证，并在提交正文记录结果。
只有验收通过、差异符合范围、没有重复投稿且有开 PR 权限时，
才授权你推送到上述 Fork 的新分支，并向上述上游创建一个 PR。
其他情况停在核查结果或本地草稿，不另开 Issue 或转发。返回验证摘要和实际链接。
```

## 复审已有补丁

可以交给另一段对话独立复核。只提供原始问题和待审提交，便于发现最初漏掉的假设。

```text
按 https://github.com/linxMeng23/magpie-contribute/blob/main/SKILL.md 复审。
问题是 <讨论链接>，补丁是 <提交链接或仓库路径与 SHA>。
先读完整 diff，再在隔离环境核实关键断言。检查相近合法输入、其他调用入口、
并发回写、既有测试和无关改动。将提交正文里的验证与本次复跑结果分开。
按影响列出阻碍、源码位置、最小反例和未测范围。保留原分支，不发布。
```

## 按权限投稿

先审阅本地提交。选择与仓库相符的一段，填入已经验证过的完整 SHA。提交变化时重新检查差异和授权。

**允许外部 PR 的仓库**

```text
按 https://github.com/linxMeng23/magpie-contribute/blob/main/SKILL.md 投稿。
问题 <链接>，已审阅的本地提交 <完整 SHA>。
授权推送到 <Fork 所有者/仓库> 的 <分支>，向 <目标仓库> 的 <基线分支> 创建一个 PR。
先确认权限、查重、验证记录、实际差异和远端 SHA。返回 PR 链接。
若没有开 PR 的权限或已有对应 PR，保留草稿，说明原因，不改到其他渠道发布。
```

**主仓已有直接相关的 Issue**

```text
按 https://github.com/linxMeng23/magpie-contribute/blob/main/SKILL.md 投稿。
授权把已审阅的 <完整 SHA> 推到 <个人 Fork> 的 <分支>。
确认补丁仍然需要、验证齐全且提交可访问后，只在 <指定 Issue 链接> 回复一次。
用原讨论语言说明触发条件、修复边界和最短验证方法，附固定提交和分支链接。
返回实际链接。若讨论不再适合补充，保留草稿。不开新帖。
```

## 回应评审

```text
按 https://github.com/linxMeng23/magpie-contribute/blob/main/SKILL.md 修订补丁。
评审意见 <评论链接>，已评审版本 <分支与 SHA>。
先验证对方给的反例，逐项修正并重跑原来的测试与新对照。
给出旧版到新版的具体差异、仍有分歧的地方和一条简短回复草稿。
只完成本地修订。不要改写已发布历史或发送消息。
```

## 用已完成的案例试跑

第一次使用时可以原样复制下面这段。这个任务用来检查 AI 会不会识别已经解决的问题。

```text
请只读核查 https://github.com/yetone/magpie/issues/10770 的处理结果。
遵循 https://github.com/linxMeng23/magpie-contribute/blob/main/SKILL.md 的核查步骤。
检查带编码斜杠的搜索结果是否还会被错误去重。引用上游提交和实际测试名，
说明哪两个地址应区分，哪两种写法仍应合并。只看公开记录和源码，不运行代码，
不修改文件，不发消息。若无法访问资料，列出无法确认的部分。
```

<details>
<summary>核对预期结果</summary>

[上游提交 edf9e7c7](https://github.com/yetone/magpie/commit/edf9e7c72c08512d975e18fab5b8952009a345cd) 已采纳 ManTouMT 的修复。[当时的测试](https://github.com/yetone/magpie/blob/edf9e7c72c08512d975e18fab5b8952009a345cd/internal/gateway/search_api_test.go)里，`TestPageKeyEncodedSlash` 区分 `/docs/a%2Fb` 和 `/docs/a/b`，同时把 `%2f` 和 `%2F` 视为等价。`TestMixedPagesEncodedSlash` 还检查两个不同结果都按原顺序返回。

如果当前主线仍覆盖这两条行为，结论应是已有修复，无需再投稿。回答应注明证据来自公开记录与源码，避免把历史结果写成本次实测。

</details>
