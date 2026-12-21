# 实例 · Ante 连续选模型后恢复原配置

[返回首页](../README.md) · [原始评审](https://github.com/yetone/magpie/pull/1210#issuecomment-6056401515) · [26 行补丁](https://github.com/linxMeng23/magpie/commit/90c484f979cec75f8389ab6e6e0166c5dcf92ae5) · [投稿评论](https://github.com/yetone/magpie/issues/1179#issuecomment-7892327374)

**截至 2026-12-21 核对时，原功能已发布，本次追加测试已投稿，等待上游回复。** [#1210](https://github.com/yetone/magpie/pull/1210) 的合并时间早于本测试。核对的[上游测试文件](https://github.com/yetone/magpie/blob/757c20deefb6a63d4462174c5f91a192145c65c5/internal/agent/ante_test.go)里仍缺这条用例。

## 怎样从评审里挑出这项工作

维护者指出，现有实现会在用户首次接入 Magpie 时保存 Ante 原来的供应商和模型。已经接入后继续选模型，应沿用第一次的备份。把 [`put` 的保护条件](https://github.com/yetone/magpie/blob/4caaebb996133ceed64f50782629406d228af2de/internal/agent/ante.go#L179-L185)改为无条件保存，原有测试仍然全部通过。

现有的 `TestAnteConnectDisconnect` 覆盖直接接入和断开，`TestAnteModelField` 还会切换到用户自己的模型。这两种路径都没覆盖连续选择两个 Magpie 模型后再断开。另一个 [#6601](https://github.com/yetone/magpie/issues/6601) 关注写入失败后的恢复。这里的每次写入都成功。

## 测什么

复用 `anteHome` 的临时配置和 `anteRead`，只在 `internal/agent/ante_test.go` 里增加 `TestAnteModelPicksKeepOriginalPair`。断言用户可见的 `settings.json` 内容。

| 操作 | 关键观察 |
| --- | --- |
| 创建测试环境 | 原供应商为 `together`，原模型为 `moonshotai/Kimi-K2-Instruct` |
| `Connect()` | 成功接入 |
| 选 `deepseek/flash` | 供应商为 `magpie`，模型为 `deepseek/flash` |
| 再选 `deepseek/pro` | 供应商仍为 `magpie`，模型为 `deepseek/pro` |
| `Disconnect()` | 供应商和模型都恢复为起始值 |

每次选择后都读取磁盘。这样即使某次选择静默失效，最后配置恰巧与起点相同，测试也会在中间步骤报错。

## 怎样证明它能抓住回归

在基线 `4caaebb996` 加上测试后，对同一组 `^TestAnte` 做三次实验。第二次通过 Go 的 `-overlay` 参数加载临时的 `ante.go` 副本，唯一差异如下。

```diff
- if get(anteProviderKey) != magpieID {
+ if true {
```

| 实验 | 结果 |
| --- | --- |
| 正确实现 | 14 个顶层测试均通过 |
| 无条件保存备份 | 13 个原有测试通过，只有新测试失败 |
| 停用 overlay 后复验 | 整组 10 轮、新测试单独 20 轮、整组 `-race` 3 轮均通过 |

故意改坏后，断言报告的配置里供应商仍是 `magpie`，模型字段已经消失。

```text
--- FAIL: TestAnteModelPicksKeepOriginalPair
    ante_test.go:350: not put back: map[permission_mode:auto provider:magpie theme:default]
```

这条错误把失败定位到断开后的配置恢复。若测试在编译时出错或选择模型时提前失败，就无法用该结果证明恢复逻辑受到保护。

## 怎样交代验证边界

实测使用 Linux amd64、Go 1.26.8、临时 HOME 和固定 Go 缓存。完整 `internal/agent` 包首次在 `umask 077` 下因 [#5238](https://github.com/yetone/magpie/issues/5238) 失败，单独验证了权限差异。最终基线使用 `umask 022`，完整包通过。默认 Linux、Linux `nogui` 和 Windows 交叉 vet 与构建通过。完整 Go 仓库测试、真实 Ante、原生 Windows 与 macOS 运行未覆盖。[实际提交正文](https://github.com/linxMeng23/magpie/commit/90c484f979cec75f8389ab6e6e0166c5dcf92ae5)

下列是已在隔离环境中执行的代表性命令。复验前按[上游测试隔离要求](https://github.com/yetone/magpie/blob/main/docs/code-standards.md#acceptance-criteria)准备环境。

```bash
go test -tags nogui -count=10 -run '^TestAnte' ./internal/agent
go test -tags nogui -count=20 -run '^TestAnteModelPicksKeepOriginalPair$' ./internal/agent
go test -race -tags nogui -count=3 -run '^TestAnte' ./internal/agent
go test -tags nogui -timeout 45m -count=1 ./internal/agent
```

## 为什么留言在 #1179

[#1179 原讨论](https://github.com/yetone/magpie/issues/1179#issuecomment-6042430500)直接引出了 #1210。此次留言引用维护者的具体评审，附上固定提交和[分支对比页](https://github.com/yetone/magpie/compare/4caaebb996133ceed64f50782629406d228af2de...linxMeng23:community/test-1210-ante-model-picks)。线程已关闭，留言只补充该项测试的结果。[可拉取的分支](https://github.com/linxMeng23/magpie/tree/community/test-1210-ante-model-picks)

可复用的写法是把“我完成了社区维护”改写成一件可检查的事。例如“我补了连续切换两次模型再断开的测试。无条件覆盖备份后，原有 13 项仍通过，只有新增用例报错。这个用例覆盖了你指出的情形吗？”

如果上游先补了等效测试，就在同样的错误条件下对照两份测试。只有出现新的覆盖差异或收到维护者提问时，再带着结果跟进。
