# 从本地提交到上游采纳

[返回首页](../README.md) · [交给 AI 投稿](../prompts/contribute.md#按权限投稿) · [评审案例](reviews.md)

评审者需要知道怎样触发问题、修复保留了什么行为、哪条测试可以验证。把这些信息放在第一屏，把完整验证记录放进提交正文。

## 先判断投稿位置

[spongehah 的一次跨仓修复](https://github.com/magpie-community/plugins/pull/2811)展示了两种投稿方式。社区插件 `agy-cli` 支持并行登录后，主程序也要能单独取消每个登录会话。作者向插件仓开了 PR。维护者[在评审里明确请他把主程序的改动放到个人 Fork](https://github.com/magpie-community/plugins/pull/2811#issuecomment-7902397245)。[主仓后续回复](https://github.com/yetone/magpie/issues/10965#issuecomment-7903733819)确认两边都已发布。

| 目标 | 投稿方式 |
| --- | --- |
| 已有社区插件，允许开 PR | 先读[插件仓说明](https://github.com/magpie-community/plugins#checking-a-package)和包文档，向实际提供该功能的包提交。说明兼容的宿主版本。个人独立插件另见[外部插件说明](https://github.com/magpie-community/plugins#a-plugin-from-your-own-repository)。 |
| 主仓，只有协作者可开 PR | 优先按维护者指定的线程回复。已有直接相关的 Issue 且确有新增证据时，提供个人 Fork 的固定提交与分支。[署名规则](https://github.com/yetone/magpie/blob/main/docs/contributors.md#credit-what-a-reporter-gave) |
| 主仓，尚无对应讨论 | 按[主仓社区说明](https://github.com/yetone/magpie/blob/main/README.zh-CN.md#社区)去 Discord，先交代版本、最小复现和预期依据。产品取舍先确认方向。 |

用 `gh api repos/yetone/magpie --jq .pull_request_creation_policy` 查询仓库设置，另查自己的权限和最新 README。缺字段或请求失败时，先核实。使用 AI 时，推送、开 PR、留言都以实际授权为准。

## 核对最终差异

以下示例假定 `upstream` 指向目标仓库，`origin` 指向自己的 Fork，默认分支为 `main`。先检查远端和工作区，再从仓库根目录执行。

```bash
git remote -v
git status --short --branch
git fetch upstream main
git log --oneline HEAD..upstream/main -10
git log --oneline upstream/main..HEAD
git diff --stat upstream/main...HEAD
git diff --check upstream/main...HEAD
git log -1 --format=%B
```

完整查看 `git diff upstream/main...HEAD`，确认工作区无遗漏，基线到当前提交之间只有本次改动。按函数名、测试名和症状复查上游。若已有等效修复，停止重复投稿。需要更新基线时整合后重测，任何一次测试都要能对应到当时的版本。

## 写提交正文

[主仓提交规范](https://github.com/yetone/magpie/blob/main/docs/code-standards.md#commits)要求把验证留在提交里。以下为英文骨架。填入真实输出，测试补缺改写为“临时破坏了什么，旧用例和新用例分别怎样表现”。

```text
<area>: <observable change> (#<issue>)

<Trigger, root cause and behavior preserved.>

Verified on <tested base SHA>, <OS/arch>, <toolchain>.
- On the baseline, <command> failed with <actual assertion>.
- With the fix, the same command <result>.
- For <nearby input>, <observed result>.
- I also ran <package, race, vet, build or browser checks and results>.
- I could not run <scope> because <reason>.
```

不要把维护者后续跑出的结果写成自己跑过的结果。[插件 PR #2811](https://github.com/magpie-community/plugins/pull/2811) 写明作者在 Bun 1.3.4 上遇到超时，并对照了基线。维护者在 Bun 1.4.2 下跑完 116 项测试。两个环境的记录各有用处。

## 推送和生成链接

确定要发布的 SHA 与分支，核对 `git remote get-url --push --all origin`，确保只有自己的 Fork。检查同名远端分支，使用独立贡献分支。获得推送授权后，在该分支执行 `git push -u origin HEAD`。不要强推。

下面的 Bash 片段只读取本地 Git 和 GitHub 信息。适用于 GitHub.com 上与上游同名的个人 Fork、`upstream/main` 和常规英文分支名。使用已登录的 GitHub CLI。若为现有社区插件，请将 `upstream` 改为 `magpie-community/plugins`。

```bash
(
  set -euo pipefail
  upstream=yetone/magpie
  owner=$(gh api user --jq .login)
  fork="$owner/${upstream##*/}"
  branch=$(git branch --show-current)
  [[ $branch =~ ^[a-zA-Z0-9._/-]+$ && $branch != main ]] || {
    echo '请确认当前在独立贡献分支，分支名仅含英文、数字及 . _ / -' >&2
    exit 1
  }
  changes=$(git status --porcelain)
  [[ -z $changes ]] || { echo '工作区还有改动' >&2; exit 1; }
  source_repo=$(gh api "repos/$fork" --jq .source.full_name)
  [[ $source_repo == "$upstream" ]] || { echo '请核对 Fork 来源' >&2; exit 1; }
  head=$(git rev-parse HEAD)
  base=$(git merge-base upstream/main HEAD)
  [[ $head != "$base" ]] || { echo '没有待提交的差异' >&2; exit 1; }
  remote=$(gh api "repos/$fork/git/ref/heads/$branch" --jq .object.sha)
  [[ $head == "$remote" ]] || { echo '远端与本地 SHA 不同' >&2; exit 1; }
  printf '提交  https://github.com/%s/commit/%s\n' "$fork" "$head"
  printf '分支  https://github.com/%s/tree/%s\n' "$fork" "$branch"
  printf '对比  https://github.com/%s/compare/%s...%s:%s\n' "$upstream" "$base" "$owner" "$branch"
)
```

先打开对比页查看实际差异。固定提交用于复验，分支与上述对比页会随推送变化。共同祖先与实际运行测试的基线可能不同，分别说明。

## 第一条投稿

### 允许开 PR 时

使用目标仓库的 PR 模板。若没有模板，可按下文组织。选择正确的上游仓库与 base 分支、个人 Fork 与 head 分支。确认尚无相同 PR，预览 Files changed 后再提交。

```markdown
## What changes
<Who hits this, how to reproduce it and what changes for them.>
<Which neighboring behavior and versions still work.>

## Verification
- On <base>, <command> failed with <specific assertion>.
- On <head>, the same command <result>.
- <Control case and package checks, including failures>.
- I could not verify <environment or dependency> because <reason>.

See <issue or review URL> for the original report.
```

### 已有 Issue 时

下面依据 [is-pan 的公开投稿](https://github.com/yetone/magpie/issues/10913)压缩改写为中文，展示一条回复可以留下哪些信息。[完整案例](claude-signin.md)

> 在无界面的 Linux 网关上，重新登录已保存的 Claude 账号后，先别手动刷新用量。Providers 已显示添加成功，同一行却仍提示需要登录。手动刷新会让现象消失。
>
> [补丁](https://github.com/is-pan/magpie/commit/a604335fd54fe3e6bc4eb064b03a932cce94f55e)只在凭据版本变化后清除旧错误，并阻止更早的请求把错误写回。重复导入同一凭据时保留原行为。
>
> 在 `a6d372943` 复现。修复后三项新测试在 macOS arm64 连跑五次通过，39 项相关测试的普通与竞态检查也都通过。[修复分支](https://github.com/is-pan/magpie/tree/fix/claude-signin-usage)

若有待决定的边界，最后问一个具体问题。沿用讨论语言，删掉对方已经知道的背景。下面的英文模板适合补测。

```markdown
I added a regression test for [the case you described](REVIEW_URL).
It exercises <action> and checks <outcome>.

With <temporary change>, <what happened to the old and new tests>.
After restoring the implementation, <commands and results>.
I could not verify <specific item, if any>.

[Commit](COMMIT_URL) · [Branch](BRANCH_URL) · [Compare](COMPARE_URL)
```

## 等待和回应评审

| 观察到的进展 | 值得做的事 |
| --- | --- |
| 暂时没有回复 | 搜主线、原讨论、相关 Issue 和发布记录。有新的失败样例、实机结果、冲突修复或维护者要求的更新，再回原线程。公开资料没有规定几天内必回。 |
| 有社区成员确认 | 记录独立复现的版本和输入，若对方已有补丁就验证其覆盖缺口。[#10499](https://github.com/yetone/magpie/issues/10499) 有完整的社区复核过程。 |
| 要求同步主线 | 在原分支处理冲突，列出新基线、新 SHA、解决冲突的位置和重跑结果。[维护者要求](https://github.com/yetone/magpie/issues/10479#issuecomment-7791495246) · [作者回应](https://github.com/yetone/magpie/issues/10262#issuecomment-7791829334) |
| 给出反例 | 先在上次提交上重现，再把它变成对照测试。回复中引用旧 SHA、观察值、新 SHA 和新结果。[性能修复示例](https://github.com/yetone/magpie/pull/1328#issuecomment-6065830729) |
| 已有等效修复 | 把自己的测试放到最新主线上验证。若已覆盖，简短确认。若仍有缺口，给出能区分两个版本的输入。 |
| 因产品方向暂缓或拒绝 | 记录约束。只有出现能回答该约束的新事实才重新讨论。 |

**回应反例时**，附上旧版的复现数字、本轮差异和新版本的结果。[#1318 的作者回复](https://github.com/yetone/magpie/pull/1318#issuecomment-6061888951)首先确认两个账号写了两次、阻塞超过两秒，再给修订 SHA，最后注明没能跑完的项目。

## 判断进度

- **已提交**　核对 PR 或留言链接和远端提交。只推送了 Fork 时，还需要让维护者知道补丁在哪里。
- **已回复**　看清评论账号和原话。`merged onto main` 有时描述本地试合，[#1318 的评审](https://github.com/yetone/magpie/pull/1318#issuecomment-6063618070)同一段就写了暂缓。
- **已采纳**　检查上游 `main` 中的实际代码与提交。cherry-pick 后 SHA 可能变化。查 Author、提交正文和 `Co-authored-by`，再对照维护者的话。[署名规则](https://github.com/yetone/magpie/blob/main/docs/contributors.md#credit-what-a-reporter-gave)
- **已发布**　核对含修复的版本和可下载产物。收到实机验证邀请时，用该版本重跑最初的操作，回报平台、版本和实际结果。[维护者确认发布的示例](https://github.com/yetone/magpie/issues/10913#issuecomment-7890879757)
