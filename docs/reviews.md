# 从评审意见看，哪些修复最终被采纳

[返回首页](../README.md) · [交给 AI 执行](../prompts/contribute.md) · [投稿与跟进](submission.md)

以下案例按评审时需要做的决定归类。维护者明确写下的要求见[贡献规则](https://github.com/yetone/magpie/blob/main/docs/contributors.md)与[评审标准](https://github.com/yetone/magpie/blob/main/docs/code-standards.md#reviewing-a-pr)。每组末尾的做法是从公开记录中归纳的建议。

## 从重复修复到合入

### 第一次，确认仍未解决的现象

charan-rathore 在 [#1317](https://github.com/yetone/magpie/pull/1317#issuecomment-6060809867) 修复了后台读取后**额度卡片为空**的问题。维护者把新测试分别放回旧版本和当时的主线。旧版确实失败，主线已经通过，主线的修复还覆盖了重启后的回退。

同一条评审点出了另一种用户影响。**从不打开 Usage 页的无界面实例，额度历史仍是空的。** 维护者欢迎一个能在最新主线上失败的测试。作者把这条独立需求做成了 [#1318](https://github.com/yetone/magpie/pull/1318)。

### 第二次，跟着反例修了两轮

| 受审提交 | 评审发现 | 作者如何回应 |
| --- | --- | --- |
| `080a832b` | [多账号会重复写整份历史文件，慢磁盘还会阻塞请求。](https://github.com/yetone/magpie/pull/1318#issuecomment-6061759034) | [作者测出](https://github.com/yetone/magpie/pull/1318#issuecomment-6061888951)两个账号写两次，阻塞写入后请求超过两秒仍未返回。改成一批写一次，先尝试在后台写。 |
| `d7091881` | [三个新测试都通过，整个 provider 包却连跑三次都失败。](https://github.com/yetone/magpie/pull/1318#issuecomment-6063618070) 后台任务在测试结束后还会写临时目录。 | [作者说明本机没有复现相同的三次失败](https://github.com/yetone/magpie/pull/1318#issuecomment-6064092851)，根据日志把写入移到所有读取完成、等待者获释之后，同步写一次。 |

[最终评审](https://github.com/yetone/magpie/pull/1318#issuecomment-6064589170)里，维护者在 `beccb9af` 上连续四次运行 provider 包的竞态测试，全部通过。全量 44 个包通过后，补丁获准合入。

### 合入后，另一个贡献者补上测试遗漏

维护者在 [#1358](https://github.com/yetone/magpie/issues/1358) 指出，旧测试里的第二个请求到达时，数据已经进入缓存。即使写盘阻塞了正在等读取的请求，旧测试仍然会通过。

[ggbdpq 的补丁](https://github.com/yetone/magpie/issues/1358#issuecomment-6070820973)让第二个请求在第一个请求还没读完时加入。卡住第一次历史写入，两名调用者中应有一人能在三秒内返回。谁先返回都可以。

[维护者把写入临时挪回错误的位置](https://github.com/yetone/magpie/issues/1358#issuecomment-6071063232)，旧测试仍通过，新测试五次都报 `both callers held by one history write`。正确实现下，新测试带 `-race` 连跑十次通过。维护者也指出固定等待 250 毫秒仍可能错过这个时序。[补丁保留了原作者署名，随 v0.1.1129 发布](https://github.com/yetone/magpie/issues/1358#issuecomment-6071492905)。

**可以照做的三件事**

1. 把已解决的现象与仍然存在的现象分开。开工和投稿前各查一次主线、已关闭的 PR 和评论里的分支。[#1324](https://github.com/yetone/magpie/pull/1324#issuecomment-6063578137) 与 [#1335](https://github.com/yetone/magpie/pull/1335#issuecomment-6063664634) 就是两份正确的分页修复，后者因重复关闭。
2. 收到反例后，先在已评审提交上测出具体数值。修完再跑整个包，尤其留意临时目录、全局状态和异步任务。
3. 设计并发测试时，明确哪个请求已经开始、哪个动作必须等待。能用同步事件确认先后顺序时，优先用事件，保留超时来报告失败。

## 把错误情形和合法情形放在一起

### 为什么 #1288 改完能合，#1296 被拒

同一模型可能有两个不同数字，分别描述总上下文窗口和真实输入上限。把二者混用会改变 Agent 何时压缩上下文。

| 输入样例 | 正确结果 | 这条断言防什么 |
| --- | ---: | --- |
| 总窗口 190,000，输入上限 192,000 | 190,000 | 输入预算不应超过总窗口 |
| 总窗口 400,000，输入上限 272,000 | 272,000 | 合法的较小上限必须保留 |

[#1288 初审](https://github.com/yetone/magpie/pull/1288#pullrequestreview-5454932225) 指出两个问题，原有测试被整份替换，新的取值规则还会把 272,000 放宽到 400,000。[#1296](https://github.com/yetone/magpie/pull/1296#pullrequestreview-5455369291) 也遇到了相同的反例。

[#1288 复审](https://github.com/yetone/magpie/pull/1288#issuecomment-6058144101) 中，贡献者保留旧测试，在插件和目录两条路径上只收窄异常的上限。维护者换回错误规则后，第二行的测试立刻报出 `400000, want 272000`。他还用真实模型目录核对，只有输入上限超过总窗口的 10 行发生了变化。

**怎么用**　给 AI 同时提供“必须改变”和“必须保持”的输入。要求它找齐使用同一规则的入口，并解释为什么每处修改都必要。

### 当输入不受支持时，账号还能用吗？

[#10972](https://github.com/yetone/magpie/issues/10972) 把两种看起来很像的拒绝分开。某个模型不接受音频输入时，账号仍可能正常处理文本。误判为账号不提供这个模型，会令该账号在后续请求中被排除。投稿者给了脱敏错误、复现链路、修复分支和保留真实“模型不存在”错误的对照。维护者确认回归测试在旧版失败，跑过竞态和跨平台检查，保留作者合入并发布。[复验与发布](https://github.com/yetone/magpie/issues/10972#issuecomment-7904678202) · [上游提交](https://github.com/yetone/magpie/commit/90e7d3dd053a0132009fd292b3adbe9ebfb98077)

## 给维护者一个可以独立重做的实验

| 贡献类型 | 评审实际检查了什么 | 可以照做的部分 |
| --- | --- | --- |
| GUI [#10828](https://github.com/yetone/magpie/issues/10828) | 还原旧 CSS 后边距断言失败。维护者验证了两种浏览器的 40 个用例。[回复](https://github.com/yetone/magpie/issues/10828#issuecomment-7880027450) | 给出空状态、屏宽、文字大小、边距下限和前后截图。作者也写明了全仓测试超时 |
| 缓存 [#10913](https://github.com/yetone/magpie/issues/10913) | 同一账号重新登录后，两个 API 仍给出不一致的状态。维护者复验旧版失败、修复后通过并跑了整个 provider 包的竞态测试。[回复](https://github.com/yetone/magpie/issues/10913#issuecomment-7890879757) | 用两个观测点缩小范围，覆盖旧请求晚返回和保留历史数据 |
| 性能 [#1328](https://github.com/yetone/magpie/pull/1328#issuecomment-6063617478) | 首版解决过期读取，却让正常追加重新解析全部历史。作者用 4,000 行与 10 行的差值说明额外分配从 32,428 次降到 165 次。[修订说明](https://github.com/yetone/magpie/pull/1328#issuecomment-6065830729) · [复审](https://github.com/yetone/magpie/pull/1328#issuecomment-6066773023) | 保持负载一致，分别测极端输入和日常使用路径，列明平台限制 |

## 看懂维护者怎样使用社区补丁

**直接取用，保留作者。** [#10913 的 Fork 提交](https://github.com/is-pan/magpie/commit/a604335fd54fe3e6bc4eb064b03a932cce94f55e) 与[主线提交](https://github.com/yetone/magpie/commit/172a0decf938b49634e2994b24096bf09a0a995d) 哈希不同。比较最终代码和作者字段即可验证采纳。

**保留作者，另加一笔评审修正。** [#1427 的投稿](https://github.com/yetone/magpie/issues/1427#issuecomment-7904633273) 说明了缺少控制面密钥、已有本机登录态时如何查套餐用量。维护者取用了[原提交](https://github.com/yetone/magpie/commit/52b5440fe2e74712f6324bae15ca9f98a948136a)，随后[补齐账号发现开关、代理与多账号处理](https://github.com/yetone/magpie/commit/82ec8c3439a835b04f2f248d0d21a0285b6b91d2)。原 Issue 继续跟踪路由额度层。[维护者说明](https://github.com/yetone/magpie/issues/1427#issuecomment-7905137141)

**移植并列为共同作者。** [#10479](https://github.com/yetone/magpie/issues/10479#issuecomment-7791495246) 的跨模块改动落后主线 67 个提交。维护者要求作者更新分支、复验并回到 #10262。作者[给出新基线、完整 SHA、冲突处理和复验结果](https://github.com/yetone/magpie/issues/10262#issuecomment-7791829334)。维护者[把五笔提交整理成一笔并补上评审修改](https://github.com/yetone/magpie/issues/10262#issuecomment-7850680653)，在[提交正文](https://github.com/yetone/magpie/commit/2790cbb1a6486e58c24fba590172a56995cbc1bf)中列出共同作者。

**跨仓协作。** [#10965](https://github.com/yetone/magpie/issues/10965) 在主仓给了 Fork 分支，明确导入账号时的代理行为和并发登录会话的隔离要求。同时向现有插件提交 [PR #2811](https://github.com/magpie-community/plugins/pull/2811)。两边通过不同入口采纳，[维护者回复](https://github.com/yetone/magpie/issues/10965#issuecomment-7903733819)列出了对应的发布版本。

## 哪些情况应当先停下来讨论

- **维护者已有产品决定。** [#1333](https://github.com/yetone/magpie/pull/1333#issuecomment-6063428124) 的实现获得了肯定，聚合服务预设仍被拒绝。先查同类决定，只有新事实能回答原先顾虑时再提。
- **需要额外审查。** [#10789](https://github.com/yetone/magpie/issues/10789#issuecomment-7868813030) 的点击区域和测试均获正面评价，因涉及 `site/` 暂缓。工作流、发布脚本、新依赖、网络去向、凭据与系统信任同样要提前交代。[审查范围](https://github.com/yetone/magpie/blob/main/docs/contributors.md#look-for-harm-first)
- **两项改动无法分别撤回。** [#1354](https://github.com/yetone/magpie/pull/1354#issuecomment-6165936194) 的布局发布后出现阅读体验问题，连带延迟渲染一起[被回退](https://github.com/yetone/magpie/commit/bfef5d51b534418d11e05b79a92e6cb681b9ef9d)。体验改版与内部优化应各自能验证和撤销。
- **缺少验证或与前案重复。** 规范列出了伪造验证、重复投递、短时间批量低价值投稿等后果。使用 AI 的贡献者也有[公开说明辅助过程](https://github.com/yetone/magpie/issues/1358#issuecomment-6070820973)并被采纳的记录。对每个测试结果负责，遇到无法验证的环境就写出具体缺口。[贡献规则](https://github.com/yetone/magpie/blob/main/docs/contributors.md)
