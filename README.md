# my-first-repo

这是我的第一个 GitHub 仓库，由 WorkBuddy 协助创建并克隆到本地。本文件说明仓库地址和基本用法。

## 仓库地址

- **GitHub 网页地址**：https://github.com/sdafewere/my-first-repo
- **SSH 地址**（用于克隆/推送）：`git@github.com:sdafewere/my-first-repo.git`
- **HTTPS 地址**（备用）：`https://github.com/sdafewere/my-first-repo.git`

## 本地位置

本仓库已克隆到本机：`E:\workbuddy工作文档\my-first-repo`

## 克隆仓库

如果要在另一台电脑上使用，先配置好 SSH 密钥并添加到 GitHub，然后执行：

```bash
git clone git@github.com:sdafewere/my-first-repo.git
```

## 日常使用

进入仓库目录后，改动代码的常规流程是三步：

```bash
# 1. 把所有改动加入暂存区
git add .

# 2. 提交一个版本，写清楚改了什么
git commit -m "说明这次改了什么"

# 3. 推送到 GitHub
git push
```

## 拉取最新代码

在开始干活前，先把远程仓库的最新改动同步下来，避免冲突：

```bash
git pull
```

## 常用命令速查

| 命令 | 作用 |
|------|------|
| `git status` | 查看当前改动状态 |
| `git add .` | 暂存所有改动 |
| `git commit -m "说明"` | 提交版本 |
| `git push` | 推送到 GitHub |
| `git pull` | 拉取远程最新代码 |
| `git log` | 查看提交历史 |

## 配置说明

本机 Git 已配置好提交身份和 SSH 密钥：

- 提交署名：`sdafewere <729105977@qq.com>`
- SSH 密钥：`~/.ssh/id_ed25519`，公钥已添加到 GitHub 账号
- 默认分支：`main`
