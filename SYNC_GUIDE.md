# Magpie代码同步指南

本文档介绍了在基于 Fork 仓库开发时，如何与原作者的仓库保持代码同步。

## 前置条件

目前你的本地仓库已经配置了两个远程分支：
*   `origin`：指向你个人的 Fork 仓库 (`https://github.com/gcbjs/magpie.git`)
*   `upstream`：指向原作者仓库 (`https://github.com/liliu-z/magpie.git`)

你可以随时使用 `git remote -v` 验证此配置。

---

## 场景一：拉取原作者的最新代码 (最常用)

当原作者 (`upstream`) 发布了新功能或修复了 BUG 时，你需要将这些更新拉取到你的本地开发分支中。

**操作步骤：**

1.  **确保本地工作区干净**：
    在拉取代码前，确保你当前分支上的修改已经提交(`commit`)或暂存(`stash`)。
    ```bash
    git status
    ```

2.  **直接在当前开发分支拉取上游的 `main` 分支**：
    ```bash
    git pull upstream main
    ```
    *说明：这会将原作者 `main` 分支的最新代码与你当前所在分支的代码合并。*

3.  **处理可能的代码冲突**：
    如果原代码和你修改的部分有冲突，Git 会提示 `MERGE_CONFLICT`。你需要：
    *   打开冲突文件，手动解决冲突。
    *   把解决好的文件添加到暂存区：`git add <冲突文件>`
    *   完成合并提交：`git commit -m "Merge upstream updates"`

4.  **同步到你的 GitHub (origin)**：
    更新且测试无误后，把包含最新上游代码的分支推送到你自己的仓库：
    ```bash
    git push origin <当前分支名>
    ```

---

## 场景二：保持你 Fork 的主分支同步

有时候，你可能希望你个人的 `main` 分支始终与原作者保持一致，在此基础上再拉出于具体功能开发的 `feature` 分支。

**操作步骤：**

1.  **切换到主分支**：
    ```bash
    git checkout main
    ```

2.  **拉取上游(原作者)的更新**：
    ```bash
    git pull upstream main
    ```

3.  **推送到你个人的主分支(origin)**：
    ```bash
    git push origin main
    ```

4.  **在最新的主分支上创建新的开发分支**：
    ```bash
    git checkout -b feature/new-awesome-feature
    ```

---

## 总结

*   日常开发中，**不要使用** `--force` 强制推送。
*   始终保持你的 `main` 分支是对齐官方版本的，在功能分支(`feature/*`)上进行你个人的定制开发。
*   编译更新后的全局生效命令：`npm run build`。
