---
status: 未审核
---

# Git 简明指南

一次 `git commit` 保存的是**暂存区里的快照**。同一个文件在 `git add` 后又改了一行，这一行要再次暂存才会进入这次提交。

| 我想做什么 | 从哪里查 |
| --- | --- |
| 从空目录做第一次提交 | [[#建仓并首次提交\|建仓并首次提交]] |
| 确认还有哪些改动、下次会提交什么 | [[#查看改动和历史\|查看改动和历史]] |
| 撤销暂存、丢弃修改或撤回一次提交 | [[#撤销与回退\|撤销与回退]] |
| 删除文件、保留本地副本或设置忽略规则 | [[#删除与忽略文件\|删除与忽略文件]] |
| 克隆已有仓库或把本地仓库推到 GitHub | [[#连接远程仓库\|连接远程仓库]] |

## 建仓并首次提交

以下命令使用 Git 2.28 或更高版本。在新目录里练习，把示例姓名和邮箱换成你希望显示在提交记录里的身份。

```bash
mkdir git-notes
cd git-notes
git init -b main
git config user.name "你的名字"
git config user.email "you@example.com"

printf '# 我的笔记\n' > notes.md
git add -- notes.md
git diff --staged
git commit -m "添加第一篇笔记"
git status --short
```

`git diff --staged` 应能看到新增的标题。提交后，若没有其他改动，最后一条命令没有输出。这里的身份配置只作用于当前仓库，加 `--global` 可以设为个人默认值。推送到 GitHub 时另用凭据认证。

![Git 示意图，文件从工作区经 add 进入暂存区，再经 commit 成为提交](../附件/Git仓库结构.png)

图里的 `stage` 是暂存区，`master` 是图中使用的分支名，本例的分支叫 `main`。`HEAD` 通常指向当前分支，分支再指向最新提交。直接检出某个提交时，`HEAD` 也可以直接指向它。

## 查看改动和历史

| 想回答的问题 | 命令 | 看什么 |
| --- | --- | --- |
| 哪些文件变了 | `git status --short` | 前两列分别表示暂存区、工作区的状态。`??` 表示未跟踪 |
| 哪些改动还没暂存 | `git diff` | 已跟踪文件的工作区内容与暂存区的差异 |
| 下次提交会包含什么 | `git diff --staged` | 暂存区相对当前提交的差异。首次提交前显示已暂存的新增内容 |
| 最近提交了什么 | `git log --oneline -5` | 从当前提交可达的最近五条提交记录 |
| 回退前我在哪个提交上 | `git reflog` | 本地 `HEAD` 的移动记录，可从中找回先前的提交号 |

例如，改过 `notes.md` 后先运行 `git diff -- notes.md`。执行 `git add -- notes.md` 后，同一处改动就出现在 `git diff --staged -- notes.md` 里。一次提交可以包含多个文件。在仓库根目录运行 `git add .` 会暂存未被忽略的新文件，以及已跟踪文件的修改和删除。

## 撤销与回退

先用 `git status` 确认改动在哪一层。以下示例假设仓库已有提交。

| 当前情况 | 命令 | 结果 |
| --- | --- | --- |
| 已暂存，想继续编辑 | `git restore --staged -- notes.md` | 取消该文件的暂存，保留工作区内容 |
| 工作区改错了，决定丢弃未暂存的修改 | `git restore -- notes.md` | 用暂存区的版本覆盖工作区文件。旧写法是 `git checkout -- notes.md` |
| 最近一次普通提交已经推送，想撤销它 | `git revert HEAD` | 新增一个抵消该提交的提交，可继续推送并保留原有历史 |

**回退本地分支**时，先用 `git log --oneline` 确认目标。下面三行是独立选项，都假设当前提交有父提交并且 `HEAD` 指向分支。

| 命令 | 分支位置 | 暂存区 | 工作区 |
| --- | --- | --- | --- |
| `git reset --soft HEAD~1` | 上一个提交 | 保留 | 保留 |
| `git reset --mixed HEAD~1`（默认模式） | 上一个提交 | 恢复到目标提交 | 保留 |
| `git reset --hard HEAD~1` | 上一个提交 | 恢复到目标提交 | 已跟踪文件恢复到目标提交 |

`HEAD^` 和 `HEAD~1` 都取第一父提交。`HEAD~2` 沿第一父提交向前两步。**`--hard` 会丢弃已跟踪文件中未提交的改动**，挡住目标文件的未跟踪文件也可能被覆盖。要找回以前提交过的版本，可从 `git reflog` 找到提交号，再用 `git branch rescue <提交号>` 给它建一个分支。

## 删除与忽略文件

| 目的 | 操作 |
| --- | --- |
| 连同工作区副本一起删除已跟踪文件 | `git rm -- notes.md`，再提交这次删除。旧提交仍保留该文件 |
| 已用 `git rm` 删除，提交前想取回 | `git restore --source=HEAD --staged --worktree -- notes.md` 把最近提交中的文件恢复到暂存区和工作区 |
| 停止跟踪，但保留本地文件 | `git rm --cached -- notes.md`。将文件名写入 `.gitignore`，用 `git add -- .gitignore` 暂存规则后一起提交 |
| 查明某个路径为什么被忽略 | `git check-ignore -v -- notes/draft.txt` 会列出匹配的规则及其位置 |

`.gitignore` 用于未跟踪的路径。下面是一份放在仓库根目录的示例，注释各占一行。

```gitignore
# 忽略根目录下的 notes 目录
/notes/
# 忽略任意层级以 .log 结尾的文件
*.log
```

如果目标是**在根目录只让 `books/` 和规则文件自身参与暂存**，可以单独使用以下规则。`/*` 匹配根目录的直接子项，`!` 取消对指定路径的忽略，之后可用 `git add` 暂存。

```gitignore
/*
!/.gitignore
!/books/
```

## 连接远程仓库

把地址里的 `OWNER/REPO` 换成实际的所有者和仓库名。

**GitHub 上已有项目**时，克隆会取回历史并配置名为 `origin` 的远程。

```bash
git clone https://github.com/OWNER/REPO.git
```

**本地已有提交，准备发布到空的 GitHub 仓库**时，在本地仓库运行以下命令。

```bash
git remote add origin https://github.com/OWNER/REPO.git
git remote -v
git push -u origin main
```

`git remote -v` 用来核对抓取和推送地址。最后一行推送本地 `main` 并为它设置上游 `origin/main`，之后在该分支上通常只需 `git push`。如果本地分支名不同，可用 `git branch --show-current` 查看，再替换命令中的 `main`。

[Git 命令手册](https://git-scm.com/docs) · [忽略规则](https://git-scm.com/docs/gitignore) · [[Git简明指南|对照原笔记]] · [[./README|返回系列索引]]

[[笔记导航|总目录]]
