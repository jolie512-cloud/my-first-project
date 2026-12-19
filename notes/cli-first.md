# 命令行流程笔记

> 2026-12-19 · 第一次用 git 命令推文件

## 四个站位

| 站位 | 在哪 | 谁来搬运 |
|---|---|---|
| 工作区 | 你硬盘上的文件 | 你用编辑器改 |
| 暂存区 | 下一个提交的清单 | `git add` |
| 本地仓库 | 本机的提交历史 | `git commit` |
| 远端仓库 | GitHub 上的仓库 | `git push` |

## 完整流程

```bash
git clone https://github.com/jolie512-cloud/my-first-project.git
cd my-first-project

# ... 编辑文件 ...
git status                      # 随时看：现在什么状态
git add notes/cli-first.md      # 选中要提交的文件
git commit -m "docs: 添加命令行流程笔记"
git push                       # 推去 GitHub
```

## 三个最常用的命令

- `git status`：随时问「我现在在哪个站位、改了什么」
- `git add`：也可以只选一部分，用来把不同的改动分成不同的提交
- `git log --oneline`：看历史，一行一个提交

## 为什么网页端感觉像「一步」

网页端的「创建新文件 + 填提交信息 + 提交」，其实替你跑了
`git add` + `git commit` + `git push` 三条命令。命令行只是把它们拆开给你看。
