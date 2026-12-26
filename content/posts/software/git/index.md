---
title: "git"
date: "2026-10-17"
draft: false
description: "Git版本控制工具使用指南，涵盖常用命令、提交规范、对象存储结构、分支管理与多Agent协作。"
weight: 5
tags: ["Git", "版本管理", "commit", "branch", "worktree"]
categories: ["软件工程", "开发工具"]
---


# 命令行

## 常用命令

```term
$ git init  # 初始化 repository
$ git add ./hello.md ./dir/  # 存储修改
$ git commit -m "message" # 提交修改
$ git log # 提示历史
$ git status # 当前激活分支的情况
$ git blame ./hello.md # 查看历史提交记录
```

![alt](./resources/command.png)

## 提交规范

- 一个小修改都要经常 `commit`
- [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/)

|type|含义|
|-|-|
|feat|新功能|
|fix|修复 bug|
|docs|仅文档变更|
|style|代码格式（不影响逻辑，如空格、分号）|
|refactor|重构（既非新功能也非修 bug）|
|perf|性能优化|
|test|增加或修改测试|
|build|构建系统或依赖变更（如 webpack、npm）|
|ci|CI 配置文件和脚本变更|
|chore|其他杂项（不修改 src 或 test）|
|revert|回滚之前的提交|

```
type (模块): 明确的修改内容
```


# 存储结构

<video src="./resources/tree.mp4" controls="controls" width="100%" height="100%"></video>

## add

```term
$ git init
$ echo '111' > a.txt
$ echo '222' > b.txt
$ git add *.txt
```

在 `.git` 目录下会多出两个 `objects` 目录

```term
$ tree .git/objects
.git/objects
├── 58
│   └── c9bdf9d017fcd178dc8c073cbfcbb7ff240d6c
├── c2
│   └── 00906efd24ec5e783bee7f23b5d7c941b0c12c
├── info
└── pack
$ git cat-file -t 58c9  # object 类型
blob
$ git cat-file -p 58c9  # object 的内容
111
```
- `object` 文件: `git` 将文件压缩成二进制进行存储
- `object` 编号：由文件夹名与`object`文件名构成（至少两位），例如 `58c9`  就是 `58` 与 `c9bdf9d017fcd178dc8c073cbfcbb7ff240d6c` 构成
- `object` 类型
  - `blob`: 数据对象，文件内容, 矩形
  - `tree`: 树对象，代表一个目录, 三角形
  - `commit`：提交对象，项目在某一时刻的完整快照, 圆圈
  - `tag`：标签对象，对某一次 `commit` 进行标记，例如 `v1.0.0`
- Git 为了提升存储和传输效率而设立的辅助目录
  - `pack`: Git 会定期将大量松散对象，以节省空间和加快传输速度。
  - `info`: 关于对象存储本身的附加信息，而不是对象数据本身。它主要包含一些用于辅助 Git 操作的元数据文件

## commit

对上述 `git add` 进行提交

```term
$ git commit -am '[+] init'
$ tree .git/objects
.git/objects
├── 0c
│   └── 96bfc59d0f02317d002ebbf8318f46c7e47ab2
├── 4c
│   └── aaa1a9ae0b274fba9e3675f9ef071616e5b209
...
```

就多了一个 `4caaa1` 的 `object`，是组织 `a.txt` 与 `b.txt` 两个文件的目录树

```term
$ git cat-file -t 4caaa1
tree
$ git cat-file -p 4caaa1
100644 blob 58c9bdf9d017fcd178dc8c0...     a.txt
100644 blob c200906efd24ec5e783bee7...    b.txt
```

此外还有一个 `0c96bf` 的 `object` ，是本次的提交节点

```term
$ git cat-file -t 0c96bf
commit
$ git cat-file -p 0c96bf
tree 4caaa1a9ae0b274fba9e3675f9ef071616e5b209
author lzane 李泽帆  1573302343 +0800
committer lzane 李泽帆  1573302343 +0800
[+] init
```

![alt](./resources/commit.png)

## branch

分支存储本质就是指向一个 `commit` 的指针

```term
$ cat .git/HEAD
ref: refs/heads/master

$ cat .git/refs/heads/master
0c96bfc59d0f02317d002ebbf8318f46c7e47ab2
```

![alt](./resources/branch.png)

## update

Git 为了实现文件变更记录，划分了三个区域
- 工作目录 （ working directory ）：用户可见的项目工程，包含实际的文件和代码。在这里进行编辑、创建或删除文件。
- 索引（ index or staging area ）：暂存区域，存储下一次提交的内容快照。通过 `git add` 将工作目录的变更添加到索引中，作为提交的预备状态。
- Git仓库（ git repository ）：由 `git commit` 固化的对象存储，包含所有提交历史、分支信息和元数据。这是 Git 的核心数据库，通过 `.git` 目录管理。

修改 `a.txt` 文件后并提交的完整工作流程
1. `a.txt` 在工作目录下被修改，即用户直接修改文件
2. `git add a.txt` 将工作目录下的修改文件在`.git` 中创建一个新的 `blob` ，然后更新该文件的索引

    ![alt](./resources/add.webp)

3. `git commit -m 'update'` 后，会为缓存创建具体的 `tree`（ `tree` 会复用没有被修改的 `blob`）和 `commit`，然后更新 `branch` 指针

    ![alt](./resources/commit.webp)


# 分支管理

## branch

**分支`branch`**: 本质上就是存储结构中 `commit` 树出现了分支，如图中的 `master` 与 `dev` 分支

![alt](./resources/branch_2.png)

## 合并

### merge

通过 `git merge` 可以将 `commit` 树上的两条分支线合并为一条，且会创建一个记录合并操作的提交 `merge commit`

```txt
# 初始状态
master:     A---B---C
dev:            \---D---E

# 执行 merge 后
master:     A---B---C---F (merge commit)
              \       /
dev:           \-D---E
```

```term
$ git checkout master  # 当前分支是 master
$ git merge dev  # 将目标分支 dev 合并到 master 上
```

### rebase

`git rebase` 是将一个分支的提交「移植」到另一个分支上，**会将当前分支的提交「复制」到目标分支的最新提交之后，然后放弃原来的提交，即修改了当前分支的基本节点**。


```txt
# 初始状态
master:     A---B---C
dev:            \---D---E

# 执行 rebase 后
master:     A---B---C
dev:                 \---D'---E'
```

```term
$ git checkout dev  # 当前分支是 dev
$ git rebase master # 将 dev 变基到目标分支 master 
```

>[!note]
> 由于 `rebase` 会修改当前分支的 `commit` 历史记录，因此，绝对不要在 `master/main` 分支上执行，会导致其他分支无法合并到 `master/main`

## 切换

### stash

**在同一个工作目录下**，使用 `stash` 可以临时保存当前分支上的修改且不用提交，且 `stash` 是栈式的，存在 `refs/stash` 和 `reflog` 里。例如在 dev 上改代码，突然要切到 master 修 bug，但 dev 还没开发好不能提交

```term
$ git stash          # 保存已跟踪文件的修改（工作区+暂存区）
$ git checkout master 
$ ... # 修改 bug
$ git checkout dev
$ git stash pop      # 恢复并从 stash 栈中删除
```

### worktree

通过 `worktree` 可以对于同一个 `.git` 仓库创建不同的工作目录（每个工作目录会绑定在一个分支），避免使用 `stash` 与 `checkout` 在多个分支间频繁切换

```term
$ git worktree add ../worktree dev    # 在 ../worktree 目录下根据 dev 创建一个工作目录
$ git worktree list                   # 列出所有 worktree
$ git worktree remove ../worktree     # 删除 worktree
```

# 多 agent 系统

1. 项目使用 `git` 管理，实现子 `agent` 工作环境隔离
2. 安装 `tmux` 程序，用于子 `agent` 控制
3. 主 `agent` 直接终端启动，子 `agent` 使用 `tmux session` 启动，**实现主 `agent` 对子 `agent` 完全控制**
4. 主 `agent` 分配任务，然后让子 `agent` 通过 `worktree` 进行开发





