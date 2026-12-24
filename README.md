# learngit

一个用来练习和熟悉 Git 的仓库。

## 仓库目的

记录 Git 常用命令的学习过程，并作为后续实验的起点。

## 常用命令

### 初始化与提交

```bash
git init -b main              # 初始化仓库，主分支命名为 main
git status                    # 查看当前状态
git add <file>                # 把改动加入暂存区
git add .                     # 把当前目录的所有改动加入暂存区
git commit -m "提交说明"       # 生成一次提交
```

### 查看历史与差异

```bash
git log --oneline --graph     # 以图形方式查看提交历史
git diff                      # 查看工作区与暂存区的差异
git diff --staged             # 查看暂存区与最后一次提交的差异
```

### 分支

```bash
git branch                    # 列出本地分支
git switch -c <name>          # 新建并切换到某个分支
git switch <name>             # 切换分支
git merge <name>              # 把某个分支合并进当前分支
```

### 远程仓库

```bash
git remote add origin <url>   # 关联远程仓库
git remote -v                 # 查看已关联的远程仓库
git push -u origin main       # 首次推送并建立跟踪关系
git pull                      # 拉取并合并远程改动
```

## 说明

本仓库使用 `main` 作为默认分支。
