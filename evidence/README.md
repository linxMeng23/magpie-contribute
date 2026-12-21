# 两组公开样本，怎样读懂回复和采纳

[返回首页](../README.md) · [评审案例](../docs/reviews.md) · [投稿与跟进](../docs/submission.md)

核对时间为 2026-12-21 UTC。下文通过 GitHub 搜索、PR 变更文件、讨论和提交记录整理。日期均按 UTC 创建日计算。搜索索引和讨论状态会继续变化。历史补丁的结果引自公开评审。

## 现在的 Issue 投稿

[复现查询](https://github.com/yetone/magpie/issues?q=is%3Aissue+created%3A2026-12-17..2026-12-19+in%3Abody+%22fix+branch%22) 为 `repo:yetone/magpie is:issue created:2026-12-17..2026-12-19 in:body "fix branch"`。返回 45 条、11 位发帖者。逐条核对讨论，用评论账号登录名是否为 `yetone` 计数，每个 Issue 最多计一次。

| 核对时看到的记录 | Issue 数量 |
| --- | ---: |
| 有 yetone 账号回复，提到修复或发布，已关闭 | 19 |
| 有 yetone 账号回复，等待进一步确认 | 1 |
| 只有发帖者或其他账号的评论 | 19 |
| 暂无评论 | 6 |

**45 条中有 20 条得到该账号回复。** 其中 18 条来自同一位投稿者，该投稿者一共发了 30 条。样本按英文短语筛选，漏掉了中文措辞、只在后续评论给分支、Discord 等其他入口。观察窗口也很短。这里无法估计新手的回复概率、建议催审天数，或认定某种措辞会带来回复。

同样需要区分三件事。有人复现并回复，并不代表维护者已取用补丁。维护者回复“已修复”时，也可能自己重写了代码。要确认作者身份，继续查上游提交。一个直接的对照是 [#10770](https://github.com/yetone/magpie/issues/10770#issuecomment-7869313108) 明确写了作者及验证结果，[#10789](https://github.com/yetone/magpie/issues/10789#issuecomment-7868813030) 则完成初步审查后等待确认。

<details>
<summary>展开 45 条记录，按评论结果分组</summary>

- 维护者提到修复或发布，共 19 条。[#10483](https://github.com/yetone/magpie/issues/10483#issuecomment-7793315895)、[#10484](https://github.com/yetone/magpie/issues/10484#issuecomment-7793627410)、[#10758](https://github.com/yetone/magpie/issues/10758#issuecomment-7873754044)、[#10759](https://github.com/yetone/magpie/issues/10759#issuecomment-7873751516)、[#10760](https://github.com/yetone/magpie/issues/10760#issuecomment-7873756524)、[#10769](https://github.com/yetone/magpie/issues/10769#issuecomment-7869311296)、[#10770](https://github.com/yetone/magpie/issues/10770#issuecomment-7869313108)、[#10771](https://github.com/yetone/magpie/issues/10771#issuecomment-7869315289)、[#10772](https://github.com/yetone/magpie/issues/10772#issuecomment-7869317126)、[#10773](https://github.com/yetone/magpie/issues/10773#issuecomment-7869319018)、[#10785](https://github.com/yetone/magpie/issues/10785#issuecomment-7869698239)、[#10786](https://github.com/yetone/magpie/issues/10786#issuecomment-7869700294)、[#10787](https://github.com/yetone/magpie/issues/10787#issuecomment-7869702379)、[#10788](https://github.com/yetone/magpie/issues/10788#issuecomment-7869704462)、[#10806](https://github.com/yetone/magpie/issues/10806#issuecomment-7874165852)、[#10807](https://github.com/yetone/magpie/issues/10807#issuecomment-7874168139)、[#10808](https://github.com/yetone/magpie/issues/10808#issuecomment-7874170567)、[#10809](https://github.com/yetone/magpie/issues/10809#issuecomment-7874172942)、[#10810](https://github.com/yetone/magpie/issues/10810#issuecomment-7874175161)
- 进一步确认，共 1 条。[#10789](https://github.com/yetone/magpie/issues/10789#issuecomment-7868813030)
- 发帖者或其他账号评论，共 19 条。[#10498](https://github.com/yetone/magpie/issues/10498)、[#10499](https://github.com/yetone/magpie/issues/10499)、[#10501](https://github.com/yetone/magpie/issues/10501)、[#10503](https://github.com/yetone/magpie/issues/10503)、[#10504](https://github.com/yetone/magpie/issues/10504)、[#10505](https://github.com/yetone/magpie/issues/10505)、[#10517](https://github.com/yetone/magpie/issues/10517)、[#10520](https://github.com/yetone/magpie/issues/10520)、[#10547](https://github.com/yetone/magpie/issues/10547)、[#10713](https://github.com/yetone/magpie/issues/10713)、[#10718](https://github.com/yetone/magpie/issues/10718)、[#10719](https://github.com/yetone/magpie/issues/10719)、[#10720](https://github.com/yetone/magpie/issues/10720)、[#10726](https://github.com/yetone/magpie/issues/10726)、[#10727](https://github.com/yetone/magpie/issues/10727)、[#10728](https://github.com/yetone/magpie/issues/10728)、[#10729](https://github.com/yetone/magpie/issues/10729)、[#10756](https://github.com/yetone/magpie/issues/10756)、[#10757](https://github.com/yetone/magpie/issues/10757)
- 暂无评论，共 6 条。[#10518](https://github.com/yetone/magpie/issues/10518)、[#10544](https://github.com/yetone/magpie/issues/10544)、[#10550](https://github.com/yetone/magpie/issues/10550)、[#10721](https://github.com/yetone/magpie/issues/10721)、[#10722](https://github.com/yetone/magpie/issues/10722)、[#10725](https://github.com/yetone/magpie/issues/10725)

</details>

## 历史 PR 的合并与关闭

[复现查询](https://github.com/yetone/magpie/pulls?q=is%3Apr+created%3A2026-10-08+-author%3Ayetone) 为 `repo:yetone/magpie is:pr created:2026-10-08 -author:yetone`。共 39 个 PR，24 位作者，包含全部状态。该日处于项目限制外部 PR 的时间附近。按作者筛选，未进一步区分协作者权限。[随后 10 月 9 日至 12 月 21 日的同类查询](https://github.com/yetone/magpie/pulls?q=is%3Apr+created%3A2026-10-09..2026-12-21+-author%3Ayetone)在核对时返回 0 条。[README 变更](https://github.com/yetone/magpie/commit/b91569d311190059d7a27e8faf9a13faa87a04ae)

| GitHub PR 状态 | 数量 | 涉及测试文件 | 文件数中位数 |
| --- | ---: | ---: | ---: |
| MERGED | 23 | 23 | 4 |
| CLOSED | 15 | 15 | 3 |
| OPEN | 1 | 1 | 17 |

- 15 个 CLOSED 中，至少 3 个另行采纳并保留作者，见 [#1251 对应提交](https://github.com/yetone/magpie/commit/ab1cefeed841dbad6cb16bdaf11c9a5c8b7b069a)、[#1302 对应提交](https://github.com/yetone/magpie/commit/88f237e91be1a714455fb01ac2518a940173415e)、[#1355 对应提交](https://github.com/yetone/magpie/commit/c9b8263378aa9c426173d739622af8604da9e021)。
- 至少 7 个 CLOSED 的评审提到主线已有相同或替代修复。见下表 #1258、#1280、#1289、#1300、#1309、#1317、#1335。部分也存在其他问题。
- 这些记录可以用来研究评审决策。所有样本都触及了测试文件，无法用这批数据估算“加一个测试能提升多少合并率”。另见 #1354，曾经合入的版本也可能回退。

### 39 个 PR 的逐条索引

“文件 / 测试”用 GitHub PR 的 `changedFiles` 及 `files` 路径统计。按 `_test.go`、`.test.cjs`、`.test.js`、`.test.ts`、`.test.mjs` 后缀识别测试文件，包括变更已有测试。编号打开原 PR，评审栏链接指向具体评论或 review。

| PR | 状态 | 文件 / 测试 | 评审与结果 |
| --- | --- | ---: | --- |
| [#1355](https://github.com/yetone/magpie/pull/1355) | 已关闭 | 39 / 11 | [另行合入](https://github.com/yetone/magpie/pull/1355#issuecomment-6089177350) · 网关会话记录。作者补上关闭时的隔离，获准后由维护者压成一个提交，再修会话 ID 处理。 |
| [#1354](https://github.com/yetone/magpie/pull/1354) | 已合并 | 16 / 11 | [合入后回退](https://github.com/yetone/magpie/pull/1354#issuecomment-6165936194) · 路由页新布局重做后通过评审，发布后用户反馈阅读困难，整项回退。 |
| [#1339](https://github.com/yetone/magpie/pull/1339) | 已合并 | 3 / 1 | [合并](https://github.com/yetone/magpie/pull/1339#issuecomment-6063735313) · dsh 不再误报网关认可的密钥。把所有密钥都当成有效时，对照测试失败。 |
| [#1335](https://github.com/yetone/magpie/pull/1335) | 已关闭 | 2 / 1 | [重复](https://github.com/yetone/magpie/pull/1335#issuecomment-6063664634) · 空会话占名额。修复和测试均获认可，更早的 #1324 已合入。 |
| [#1333](https://github.com/yetone/magpie/pull/1333) | 已关闭 | 3 / 1 | [产品决定](https://github.com/yetone/magpie/pull/1333#issuecomment-6063428124) · Poe 预设验证充分。维护者当时明确不接收这类聚合服务预设。 |
| [#1331](https://github.com/yetone/magpie/pull/1331) | 开放 | 17 / 5 | [仍开放](https://github.com/yetone/magpie/pull/1331#issuecomment-6139329687) · Microsoft 365 本机 HTTPS。评审要求处理系统证书信任、Windows 实机验证等问题，并交给所有者决定。 |
| [#1328](https://github.com/yetone/magpie/pull/1328) | 已合并 | 11 / 5 | [合并](https://github.com/yetone/magpie/pull/1328#issuecomment-6066773023) · 日志同一时刻被重写后缓存过期。二次修复避免正常追加后整份重算，剩余代价单独跟踪。 |
| [#1325](https://github.com/yetone/magpie/pull/1325) | 已合并 | 2 / 1 | [合并](https://github.com/yetone/magpie/pull/1325#issuecomment-6136436361) · 单条意图规则也走 Clef。恢复旧判断后两项分类测试失败。 |
| [#1324](https://github.com/yetone/magpie/pull/1324) | 已合并 | 2 / 1 | [合并](https://github.com/yetone/magpie/pull/1324#issuecomment-6063578137) · 列表只数非空会话。既测少取，也测漏掉停止条件导致多取。 |
| [#1318](https://github.com/yetone/magpie/pull/1318) | 已合并 | 2 / 1 | [合并](https://github.com/yetone/magpie/pull/1318#issuecomment-6064589170) · 后台读取也写额度历史。数轮后做到每批写一次、慢写不拖住等待者，后续见 #1358。 |
| [#1317](https://github.com/yetone/magpie/pull/1317) | 已关闭 | 2 / 1 | [主线已覆盖](https://github.com/yetone/magpie/pull/1317#issuecomment-6060809867) · 远程额度卡。主线已做了更全的修复，评审指出历史记录仍空，作者跟进 #1318。 |
| [#1312](https://github.com/yetone/magpie/pull/1312) | 已合并 | 3 / 1 | [合并](https://github.com/yetone/magpie/pull/1312#issuecomment-6059927391) · OpenAI 探测不再带 Anthropic 专用头，保留用户自定义头。评审核对四条路径。 |
| [#1311](https://github.com/yetone/magpie/pull/1311) | 已合并 | 8 / 2 | [合并](https://github.com/yetone/magpie/pull/1311#issuecomment-6059948534) · 接入 Qwen Code。评审在容器中对照实际软件包核实配置文件、环境变量和字段。 |
| [#1310](https://github.com/yetone/magpie/pull/1310) | 已合并 | 2 / 2 | [合并](https://github.com/yetone/magpie/pull/1310#issuecomment-6163219951) · 验证流式响应真的逐块抵达。用上下游事件顺序代替固定 700ms 阈值。 |
| [#1309](https://github.com/yetone/magpie/pull/1309) | 已关闭 | 2 / 1 | [主线另修](https://github.com/yetone/magpie/pull/1309#issuecomment-6059737902) · 工具调用 ID 清洗。主线已做可逆映射，单向改名会破坏后续回传。 |
| [#1302](https://github.com/yetone/magpie/pull/1302) | 已关闭 | 13 / 8 | [另行合入](https://github.com/yetone/magpie/pull/1302#issuecomment-6137029466) · 批量隐藏 Agent。主线有冲突，维护者取走核心修改，剔除无关项，再补两处测试。 |
| [#1300](https://github.com/yetone/magpie/pull/1300) | 已关闭 | 3 / 1 | [主线另修](https://github.com/yetone/magpie/pull/1300#issuecomment-6134947416) · 用量提示文案。主线更新了数据刷新方式，原来描述的延迟条件随之改变。 |
| [#1298](https://github.com/yetone/magpie/pull/1298) | 已关闭 | 6 / 1 | [关闭](https://github.com/yetone/magpie/pull/1298#issuecomment-6059839503) · Cursor 桌面会话。评审发现已删除会话重现、读取失败丢历史等问题，未见明确最终关闭说明。 |
| [#1296](https://github.com/yetone/magpie/pull/1296) | 已关闭 | 3 / 1 | [方案被拒](https://github.com/yetone/magpie/pull/1296#pullrequestreview-5455369291) · 全局优先取上下文窗口，会让部分模型超出输入上限。采用 #1288 的窄修复。 |
| [#1294](https://github.com/yetone/magpie/pull/1294) | 已合并 | 9 / 5 | [合并](https://github.com/yetone/magpie/pull/1294#issuecomment-6163254601) · 推理档位。限定可用 none 的直连计划，补充其他中转使用该目录时的对照。 |
| [#1289](https://github.com/yetone/magpie/pull/1289) | 已关闭 | 3 / 1 | [主线另修](https://github.com/yetone/magpie/pull/1289#issuecomment-6058174035) · 模型列表回退会遮住登录失效的 401，评审指出主线已有另一种修复。 |
| [#1288](https://github.com/yetone/magpie/pull/1288) | 已合并 | 4 / 2 | [合并](https://github.com/yetone/magpie/pull/1288#issuecomment-6058144101) · 只纠正高于总窗口的输入上限。两条路径同修，保留合法上限和旧测试。 |
| [#1285](https://github.com/yetone/magpie/pull/1285) | 已关闭 | 14 / 4 | 关闭，原因未知 · 标题为 PR1，涉及 JoyCode 等。未找到公开评审说明，不推断关单原因。 |
| [#1282](https://github.com/yetone/magpie/pull/1282) | 已合并 | 27 / 9 | [合并](https://github.com/yetone/magpie/pull/1282#issuecomment-6088223083) · 远程决策与检索接口。补齐 CLI、TUI、界面和未命名模型的处理，逐项验证。 |
| [#1280](https://github.com/yetone/magpie/pull/1280) | 已关闭 | 2 / 1 | [主线已覆盖](https://github.com/yetone/magpie/pull/1280#issuecomment-6057179900) · MiniMax 的思考块处理。开单前后已有同类修复，维护者将新测试移到主线验证。 |
| [#1265](https://github.com/yetone/magpie/pull/1265) | 已合并 | 11 / 5 | [合并](https://github.com/yetone/magpie/pull/1265#issuecomment-6057670996) · 按火山计划类型提供模型。覆盖视频创建、轮询、取回等路径，评审逐步注入错误。 |
| [#1263](https://github.com/yetone/magpie/pull/1263) | 已合并 | 1 / 1 | [合并](https://github.com/yetone/magpie/pull/1263#issuecomment-6056137037) · 只改界面测试。等待目标元素实际停止移动后再悬停，覆盖动画。 |
| [#1258](https://github.com/yetone/magpie/pull/1258) | 已关闭 | 4 / 1 | [主线已覆盖](https://github.com/yetone/magpie/pull/1258#issuecomment-7694857632) · Web 退出信号。初审发现忽略信号的场景会回退，最终两条路径主线都已覆盖。 |
| [#1256](https://github.com/yetone/magpie/pull/1256) | 已合并 | 4 / 2 | [合并](https://github.com/yetone/magpie/pull/1256#issuecomment-6136192583) · 识别 Codex 的 ACP 适配器。在两处撤销识别后，测试均能捕捉回归。 |
| [#1255](https://github.com/yetone/magpie/pull/1255) | 已关闭 | 8 / 2 | [作者自关](https://github.com/yetone/magpie/pull/1255#issuecomment-6057549910) · macOS 桌面切换。作者最初认为已被主线覆盖，后续实测仍有问题，回原 Issue 补证据。 |
| [#1251](https://github.com/yetone/magpie/pull/1251) | 已关闭 | 6 / 4 | [另行合入](https://github.com/yetone/magpie/pull/1251#issuecomment-6136190220) · 用量列表与统计范围对齐。维护者剔除主线已有的部分，保留其余代码和测试。 |
| [#1248](https://github.com/yetone/magpie/pull/1248) | 已合并 | 1 / 1 | [合并](https://github.com/yetone/magpie/pull/1248#issuecomment-6053098279) · 修正 Windows 恢复会话命令的测试预期。两版都在 Windows 上实跑，变异验证有效。 |
| [#1247](https://github.com/yetone/magpie/pull/1247) | 已合并 | 7 / 2 | [合并](https://github.com/yetone/magpie/pull/1247#issuecomment-6055505105) · 路由用途多选。复审确认清空选择后焦点返回按钮，并有测试保护。 |
| [#1245](https://github.com/yetone/magpie/pull/1245) | 已合并 | 4 / 1 | [合并](https://github.com/yetone/magpie/pull/1245#issuecomment-6055107968) · ZCode 额度错误文案。修正匹配范围，区分无计划、未登录、读取失败。 |
| [#1244](https://github.com/yetone/magpie/pull/1244) | 已合并 | 3 / 1 | [合并](https://github.com/yetone/magpie/pull/1244#issuecomment-6074341771) · 翻译 ZCode 领取提示。对照插件原文，跨宽度验证，撤掉翻译只有非英文用例失败。 |
| [#1243](https://github.com/yetone/magpie/pull/1243) | 已合并 | 3 / 1 | [合并](https://github.com/yetone/magpie/pull/1243#issuecomment-6051811295) · S3 分页中断时保留已缓存的用量。测试缺 token、循环和页数上限，另验完整分页。 |
| [#1242](https://github.com/yetone/magpie/pull/1242) | 已合并 | 5 / 2 | [合并](https://github.com/yetone/magpie/pull/1242#issuecomment-6051810297) · 拒绝覆写损坏的 JSON。用真实格式的 VS Code 配置证明文件逐字节不变。 |
| [#1239](https://github.com/yetone/magpie/pull/1239) | 已合并 | 3 / 1 | [合并](https://github.com/yetone/magpie/pull/1239#issuecomment-6051485676) · Air 同步和选模型时保留已有配置。用本地服务验证请求头仍然存在。 |
| [#1233](https://github.com/yetone/magpie/pull/1233) | 已合并 | 9 / 3 | [合并](https://github.com/yetone/magpie/pull/1233#issuecomment-6058759716) · Windows 和 WSL 下分别识别 omp 配置。逐项处理阻塞项，对照上游的命名规则。 |
