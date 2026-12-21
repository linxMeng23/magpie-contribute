# 修好以后，怎样让维护者容易复验和回复

[返回首页](../README.md) · [评审案例](reviews.md) · [AI 提示词](../prompts/contribute.md)

维护者最容易回答的是一个具体问题。例如“重新导入同一份凭据时，之前的登录错误应该保留吗？” 让对方第一屏就能看到触发动作、一个可重做的验证和一个固定提交。详细日志留在 commit 正文，公开内容先脱敏。[登录状态修复案例](claude-signin.md)

## 先判断投稿位置

1. 查项目今天的 [README](https://github.com/yetone/magpie/blob/main/README.zh-CN.md#社区) 和 [贡献规则](https://github.com/yetone/magpie/blob/main/docs/contributors.md#credit-what-a-reporter-gave)。可用 `gh api repos/yetone/magpie --jq .pull_request_creation_policy` 查 PR 权限。
2. 已有直接相关的讨论时，先读到最后一条。若维护者指定了跟进 Issue，按他的指向回复。原问题已关闭时，只有明确相关且确有新增证据才值得补充，并交代原功能已完成、此次补的具体内容。新问题按 README 去 [Discord](https://discord.gg/vGSnD3ZKQF)。
3. 修复属于主仓且只允许协作者开 PR 时，在自己的 Fork 提供独立分支。现有社区插件按[该仓规则](https://github.com/magpie-community/plugins)提交。个人独立插件参见[外部插件收录方式](https://github.com/magpie-community/plugins#a-plugin-from-your-own-repository)。
4. 同一件事保留一条讨论线。把能复现实验的新信息集中到那里。不要用新 Issue、批量 @ 或跨频道重复消息催审。

## 提交前的最后五分钟

下例假定 `upstream` 指向主仓，`origin` 指向个人 Fork，当前分支只有这次贡献。先从仓库根目录核实远端。示例以 Bash 和主仓 `main` 为准。

```bash
git remote -v
git status --short --branch
git fetch upstream main
git log -5 --oneline upstream/main
git log --oneline HEAD..upstream/main -- internal/provider/signin.go internal/provider/subscription_usage.go
git diff --stat upstream/main...HEAD
git diff --check upstream/main...HEAD
git show --stat HEAD
git log -1 --format=%B
```

把示例路径换成实际文件，并搜索整个仓库中相关报错、函数和测试名。如果上游已处理该问题，验证剩余差异。若上游改到了相同路径，先整合并重测。提交后只要改过代码，就标注新的测试对象。补丁能应用和测试实际通过要分别记录。

**提交正文可以这样写。** 保留真实命令和输出，去掉无关项，提交前替换括号内的文字。

```text
<area>: <observable result> (#<issue>)

<Trigger and symptom. Why it happened. The behavior preserved next to it.>

Verified on <base SHA>, <OS/arch>, <toolchain>, isolated test environment.
- Before: <test and command> failed with "<exact assertion>".
- After: <same command and result>.
- Control: <neighboring case or deliberate break and result>.
- Other checks: <package, race, vet, build or browser results>.
- Not run: <specific gap and reason>.
```

上游要求[把验证记在提交正文](https://github.com/yetone/magpie/blob/main/docs/code-standards.md#commits)。对纯测试贡献，把 Before 换成“临时破坏哪一项行为、旧测试为何漏掉、新用例报什么错”。最终 SHA 在提交生成后取得，写进投稿消息。

## 推送和生成链接

以下示例使用已登录的 GitHub CLI 核对个人 Fork 地址，适用于仓库名为 `magpie` 的 GitHub.com Fork。获准推送后使用。分支名新建时建议使用简短英文，例如 `fix/claude-signin-usage`。如果远端已有同名分支，先核对其历史。

```bash
set -eu
branch=$(git branch --show-current)
test -n "$branch"
test "$branch" != main
owner=$(gh api user --jq .login)
push_url=$(git remote get-url --push --all origin)
case "${push_url%.git}" in
  "https://github.com/$owner/magpie"|"git@github.com:$owner/magpie") ;;
  *) echo '请先核实 origin 是否为自己的 Magpie Fork' >&2; exit 1 ;;
esac
git push -u origin "HEAD:refs/heads/$branch"
head_sha=$(git rev-parse HEAD)
remote_sha=$(git ls-remote --exit-code origin "refs/heads/$branch" | cut -f1)
test "$head_sha" = "$remote_sha"
git merge-base upstream/main HEAD
git rev-parse HEAD
```

从最后两行取得共同基线和完整提交 SHA。另行说明你实际跑过的基线。下面三种链接各有用途，替换尖括号里的内容。

| 给维护者的链接 | 用途 | 格式 |
| --- | --- | --- |
| 固定提交 | 保存这次受审版本和测试结果 | `https://github.com/<owner>/magpie/commit/<head-sha>` |
| 分支 | 拉取及后续更新 | `https://github.com/<owner>/magpie/tree/<branch>` |
| 对比 | 查看分支相对指定基线的完整差异 | `https://github.com/yetone/magpie/compare/<base-sha>...<owner>:<branch>` |

分支和上述对比链接会随推送变化。先检查维护者能打开链接，差异里只有预期文件。分支有多笔提交时，可额外提供用完整 head SHA 固定的对比页，打开核实后再贴。

## 第一条留言

优先沿用讨论语言。对方已了解问题时，删掉背景段。一条消息只请求对方做一件事。

**已有 Issue 的中文回复**

```markdown
我在 <版本 / 平台> 复现了这个问题。执行 <动作> 后出现 <实际结果>，预期是 <结果>。
原因在 <函数 / 状态转换>。补丁只在 <触发条件> 生效，<相邻情况> 仍保持原行为。

<测试名> 在旧版报 `<失败原文>`，修复后通过。<其他关键检查>，尚未验证 <具体环境>。

[分支](分支地址) · [提交](提交地址) · [对比](对比地址)，基线 `<base>`。
能否帮忙确认 <一个具体的行为或边界>？
```

**英文 follow-up**

```markdown
Hi @yetone, I added the regression test from [your review](REVIEW_URL).
The test covers <user action> and checks <observable result>.

With <one deliberate change>, the existing tests still passed and the new one
failed with `<assertion>`. I restored the original behavior and ran <checks and results>.
I couldn't check <specific gap>.

[Commit](COMMIT_URL) · [Branch](BRANCH_URL) · [Compare](COMPARE_URL)
Does this cover the case you had in mind?
```

**尚无讨论时的 Discord 消息**

> 在 <版本、平台> 上，按 <两三步复现>，我看到 <实际结果>。预期 <结果>，依据是 <文档或既有行为>。我能用 <最小样例> 稳定复现。想确认 <拟修复的边界> 是否符合预期。<已有补丁时附链接和最短验证结果。>

## 等待和回应评审

| 观察到的进展 | 值得做的事 |
| --- | --- |
| 暂时没有回复 | 搜主线、原讨论、相关 Issue 和发布记录。有新的失败样例、实机结果、冲突修复或维护者要求的更新，再回原线程。公开资料没有规定几天内必回。 |
| 有社区成员确认 | 记录独立复现的版本和输入，若对方已有补丁就验证其覆盖缺口。[#10499](https://github.com/yetone/magpie/issues/10499) 有完整的社区复核过程。 |
| 要求同步主线 | 在原分支处理冲突，列出新基线、新 SHA、解决冲突的位置和重跑结果。[维护者要求](https://github.com/yetone/magpie/issues/10479#issuecomment-7791495246) · [作者回应](https://github.com/yetone/magpie/issues/10262#issuecomment-7791829334) |
| 给出反例 | 先在上次提交上重现，再把它变成对照测试。回复中引用旧 SHA、观察值、新 SHA 和新结果。[性能修复示例](https://github.com/yetone/magpie/pull/1328#issuecomment-6065830729) |
| 已有等效修复 | 把自己的测试放到最新主线上验证。若已覆盖，简短确认。若仍有缺口，给出能区分两个版本的输入。 |
| 因产品方向暂缓或拒绝 | 记录约束。只有出现能回答该约束的新事实才重新讨论。 |

**修订后的短回复**

> 已按你给的 <反例> 在 `<旧 SHA>` 复现，结果为 <旧结果>。更新到 `<新 SHA>`，本轮只改了 <具体变化>。新增的 <测试> 现在得到 <新结果>，<邻近情况> 仍通过。[本轮差异] · [完整提交]。还需确认 <有则写一项>。

## 判断进度

- **已提交**　个人 Fork 的分支和评论均可访问。
- **已回复**　看清评论账号和原话。`merged onto main` 有时描述本地试合，[#1318 的评审](https://github.com/yetone/magpie/pull/1318#issuecomment-6063618070)同一段就写了暂缓。
- **已采纳**　检查上游 `main` 中的实际代码与提交。cherry-pick 后 SHA 可能变化。查 Author、提交正文和 `Co-authored-by`，再对照维护者的话。[署名规则](https://github.com/yetone/magpie/blob/main/docs/contributors.md#credit-what-a-reporter-gave)
- **已发布**　核对含修复的版本和可下载产物。收到实机验证邀请时，用该版本重跑最初的操作，回报平台、版本和实际结果。[维护者确认发布的示例](https://github.com/yetone/magpie/issues/10913#issuecomment-7890879757)
