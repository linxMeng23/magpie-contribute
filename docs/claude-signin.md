# 从 Fork 到发布 · Claude 重新登录后仍提示需要登录

[返回首页](../README.md) · [is-pan 的投稿](https://github.com/yetone/magpie/issues/10913) · [Fork 提交](https://github.com/is-pan/magpie/commit/a604335fd54fe3e6bc4eb064b03a932cce94f55e) · [上游提交](https://github.com/yetone/magpie/commit/172a0decf938b49634e2994b24096bf09a0a995d)

贡献者 **is-pan** 在 Issue #10913 贴出一笔带测试的 Fork 提交。维护者复验后保留其作者署名，将修复合入主线，并确认已随 **v0.1.6949** 发布。下文根据双方公开记录整理。

## 怎样让别人复现

在一台无界面的 Linux 网关上，用户通过浏览器重新登录一个已保存的 Claude 账号。Providers 页面刚确认账号已添加，同一行又出现了 “Sign-in required”。

投稿者给出三个复现条件。

1. 一个账号保持登录，另一个是已保存的账号。
2. 让已保存账号的用量查询返回要求重新登录的错误。
3. 用新凭据重新登录该账号，直接回到 Providers 页面，先别手动刷新用量。

最后一步很关键。手动刷新一次用量就会清掉错误，评审者如果顺手刷新，可能看不到问题。

## 用两个接口判断错误来自哪里

| 重新登录后查询 | 观察结果 |
| --- | --- |
| `GET /api/providers` | 该账号的登录失效状态已经清除 |
| `GET /api/login/usage?agent=claude` | 用量查询仍返回旧的登录错误 |

保存新凭据时，通用缓存已经失效，但这个账号另有一份用量缓存。已保存账号通常要等手动刷新才会重新获取用量，旧错误因此可能长期留在界面上。[原帖中的定位过程](https://github.com/yetone/magpie/issues/10913)

## 用三项测试说明修复边界

| 回归测试 | 检验的行为 |
| --- | --- |
| `TestClaudeSignInAgainForgetsUsageRefusal` | 写入新凭据后清除旧登录错误。重复导入相同凭据时保留原错误，登录过程也不会额外发起用量查询。 |
| `TestClaudeSignInDuringUsage` | 登录前发起的旧请求即使晚到，也不能把旧错误写回去。 |
| `TestClaudeSignInKeepsAllowance` | 已知额度、读取时间和其他账号的错误状态都应保留。 |

这三项测试分别回答了评审会关心的三个问题。什么时候该清除错误？旧请求晚到怎么办？哪些已有数据必须保留？[测试源码](https://github.com/yetone/magpie/blob/172a0decf938b49634e2994b24096bf09a0a995d/internal/provider/claude_usage_saved_test.go)

## 从投稿到采纳

- **贡献者提交证据。** is-pan 在原帖开头附上分支和固定提交，注明复现基线 `a6d372943`。他报告在 macOS arm64 上把三项新测试连续跑了五次，另有 39 项相关测试通过普通和竞态检查。[投稿及验证记录](https://github.com/yetone/magpie/issues/10913)
- **维护者独立复验。** 上游提交正文记录，前两项测试在未修复的 `7820a30563` 上失败。修复后，维护者用下面的命令复跑三项测试，另在评论里确认跑过整个 provider 包的竞态检查。[提交正文](https://github.com/yetone/magpie/commit/172a0decf938b49634e2994b24096bf09a0a995d)

```bash
go test -race -tags nogui -count=5 -run '^TestClaudeSignIn(AgainForgetsUsageRefusal|DuringUsage|KeepsAllowance)$' ./internal/provider
```

- **核对署名和版本。** Fork 提交是 `a604335fd5`，主线提交是 `172a0decf9`。两笔提交都列出 is-pan 为作者。维护者在原讨论明确给出了合入记录和发布版本。[维护者回复](https://github.com/yetone/magpie/issues/10913#issuecomment-7890879757)

## 下一次投稿可以借鉴什么

遇到“操作成功但页面仍报错”，让 AI 先找出哪两个观测点发生分歧，再检查什么动作会让问题消失。修复时把“应该清除”“应该保留”和“旧请求晚到”分别写进测试。投稿时，把最容易漏掉的复现步骤放在前面，让维护者按原顺序操作即可看到差异。

[复制 AI 提示词](../prompts/contribute.md) · [投稿与跟进模板](submission.md)
