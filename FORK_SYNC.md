# 上游同步与 fork 开发说明

本仓库是 [`ccch1mneyyy/dsh-Go`](https://github.com/ccch1mneyyy/dsh-Go) 的个人 fork，远程仓库为 [`antlordGit/dsh-Go`](https://github.com/antlordGit/dsh-Go)。

- `main`：只做上游镜像，不直接在上面写自定义代码，保持可以快进（fast-forward）到 `upstream/main`。
- `dev`：开发分支，基于 `main` 创建。所有自定义功能开发、文档提交都在这里，推送到 `origin/dev`，并从 `main` 合并上游更新。

## 1. 远程与分支约定

```bash
git remote -v
# origin    https://github.com/antlordGit/dsh-Go.git       （自己的 fork，可读写）
# upstream  https://github.com/ccch1mneyyy/dsh-Go.git      （原仓库，只读）

git branch -vv
#   main  <sha> [origin/main]
# * dev   <sha> [origin/dev]
```

`upstream` 的抓取范围限定为 `main`，避免把原仓库的开发分支全部拉下来：

```bash
git config remote.upstream.fetch '+refs/heads/main:refs/remotes/upstream/main'
```

在新机器上重建这套配置：

```bash
git clone https://github.com/antlordGit/dsh-Go.git dsh-Go-main
cd dsh-Go-main
git remote add upstream https://github.com/ccch1mneyyy/dsh-Go.git
git config remote.upstream.fetch '+refs/heads/main:refs/remotes/upstream/main'
git fetch upstream
git switch dev
```

## 2. 同步上游的标准流程（推荐：merge）

每次把原仓库更新合入自己的仓库时，按以下顺序执行。

### 2.1 准备：确认工作区干净

```bash
git status
```

有未提交改动先提交到 `dev`，或临时 `git stash`。不要带着未提交改动做合并。

### 2.2 拉取上游最新 `main`

```bash
git fetch upstream
git log --oneline -1 upstream/main
```

如果完整拉取历史时网络中断（代理断开常见 `curl 18 / early EOF`），强制 HTTP/1.1 重试：

```bash
git -c http.version=HTTP/1.1 fetch upstream
```

### 2.3 更新本地 `main` 并推送到 fork

```bash
git switch main
git merge --ff-only upstream/main
git push origin main
```

`--ff-only` 保证 `main` 始终是上游的干净快照。如果报错 `Not possible to fast-forward`，说明 `main` 上混入了自定义提交（通常是误操作），先检查：

```bash
git log --oneline upstream/main..main
```

确认那些提交应归入 `dev` 后，再把 `main` 重置到 `upstream/main`：

```bash
git switch dev
git cherry-pick main          # 仅当 main 上有需要保留的自定义提交时
git switch main
git reset --hard upstream/main
git push --force-with-lease origin main
```

### 2.4 把 `main` 合入 `dev`

```bash
git switch dev
git merge main
```

- 没有冲突时会自动生成合并提交。
- 有冲突时逐个文件解决，保留自定义逻辑并吸收上游改动：

```bash
git status                    # 查看冲突文件
# 编辑冲突文件后
git add <已解决的文件路径>
git commit
```

### 2.5 验证后推送

按 [`CONTRIBUTING.md`](CONTRIBUTING.md) 对改动面跑最小验证，然后推送：

```bash
git push origin dev
```

### 2.6 一条龙命令（无冲突场景）

```bash
git status && \
git fetch upstream && \
git switch main && \
git merge --ff-only upstream/main && \
git push origin main && \
git switch dev && \
git merge main && \
git push origin dev
```

## 3. 备选：把 `dev` 变基到 `main`

如果希望 `dev` 保持线性历史、不产生合并提交，可以用 rebase 代替 `git merge main`：

```bash
git switch dev
git rebase main
git push --force-with-lease origin dev
```

注意：rebase 会重写 `dev` 已推送的历史，只能用 `--force-with-lease` 推送；如果还有其他机器或协作者基于旧提交开发，不要用这种方式。日常同步优先用第 2 节的 merge 流程。

## 4. 日常开发（不改上游同步流程）

```bash
git switch dev
# 修改源码
git add <明确的文件路径>
git commit -m "feat: 自定义功能说明"
git push
```

- 不要直接提交到 `main`。
- 每次同步上游前，先把 `dev` 的改动提交并推送，避免合并时丢改动。
- 自定义改动尽量集中、范围小，减少与上游同一文件的冲突面；与上游无关的个人文档/脚本可单独放置。

## 5. 常见问题

**合并冲突太多怎么办？**

先用 `git merge --abort` 回到合并前，评估冲突集中的文件是否必须修改上游源码；能用插件、配置或独立文件解决的自定义功能尽量不改上游文件。需要保留的冲突按 2.4 处理。

**同步后需要重新拉取子依赖/生成物吗？**

上游可能更新生成链或依赖锁文件，同步后按 `CONTRIBUTING.md` 的对应检查命令重新生成和验证；不要手改生成物。

**可以只用 GitHub 页面的 “Sync fork” 吗？**

可以，它等价于第 2.2–2.3 步（把 fork 的 `main` 快进到上游）。之后仍需在本地执行 `git fetch origin`、`git switch main && git merge --ff-only origin/main`，再执行 2.4–2.5 把更新合入 `dev`。

**当前同步基线（记录用）**

建立本文档时：`main` 为 `f5fd6e51f`（`release: 2.1.2 (#3973)`）。
