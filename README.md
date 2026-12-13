# git

我的第一个 Git 仓库，用于练习 Git 与 GitHub CLI 的日常操作。

## 常用命令

```bash
git status          # 查看改动
git add -A          # 暂存全部改动
git commit -m "..." # 提交
git pull            # 同步远端
git push            # 推送到 GitHub
```

## GitHub CLI 常用命令

| 场景 | 命令 |
| --- | --- |
| 查看仓库 | `gh repo view --web` |
| 克隆仓库 | `gh repo clone Qin-Hao-web/git` |
| 新建 PR | `gh pr create --fill` |
| 查看 PR 列表 | `gh pr list` |
| 把 PR 拉到本地 | `gh pr checkout 12` |
| 合并 PR | `gh pr merge 12 --squash --delete-branch` |
| 新建 Issue | `gh issue create -t "标题" -b "描述"` |
| 查看 CI | `gh run list`、`gh run watch` |

## 目录说明

- 本仓库用于学习与实验，无实际业务代码。
