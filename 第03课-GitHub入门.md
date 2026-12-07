# 第 3 课：GitHub 入门

> 目标：理解 GitHub 与 Git 的关系，掌握“创建、提交、推送、发起协作”的最小工作流。

## 1. Git 与 GitHub

- Git 是本地版本控制工具，记录文件每一次变化。
- GitHub 是使用 Git 的在线协作平台，托管代码、笔记、问题和项目文档。
- 仓库（Repository）是一个带版本历史的项目目录。

可以把 Git 理解为“本地账本”，把 GitHub 理解为“共享账本和协作空间”。

## 2. 第一次使用前

需要准备：

1. 一个 GitHub 账户。
2. 建议开启双重身份验证。
3. 在电脑上安装 Git。
4. 设置提交时显示的用户名和邮箱。

```bash
git config --global user.name "你的名字或用户名"
git config --global user.email "你的 GitHub 邮箱"
```

公开仓库会展示提交者邮箱。如果不希望在公开提交中暴露个人邮箱，可以使用 GitHub 提供的隐私邮箱。

## 3. GitHub 页面上的核心概念

| 概念 | 含义 |
| --- | --- |
| Repository | 项目仓库，包含文件和全部版本历史 |
| README | 仓库首页说明，通常介绍项目目标和使用方法 |
| Commit | 一次有说明的版本快照 |
| Branch | 独立开发线，避免未完成修改影响主分支 |
| Pull Request / PR | 请求把一个分支的修改合并到另一个分支 |
| Issue | 记录任务、缺陷、问题或讨论 |
| Fork | 把别人的仓库复制到自己的账户下 |
| Clone | 把远程仓库下载到本地，并保留 Git 关系 |

## 4. 创建远程仓库

在 GitHub 网页中：

1. 点击右上角 `+`，选择 `New repository`。
2. 填写仓库名称，例如 `AINotest`。
3. 选择公开或私有。
4. 对空仓库可勾选 `Add a README file`。
5. 根据需要选择许可证和 `.gitignore`。
6. 点击创建。

仓库名建议简短、明确，并使用英文、数字和连字符。

## 5. 从已有本地文件夹上传

### 方法 A：网页上传

适合少量文件和不熟悉命令行的同学：

1. 打开仓库首页。
2. 点击 `Add file` → `Upload files`。
3. 上传文件或文件夹。
4. 在提交说明中写明修改内容。
5. 选择直接提交到主分支，或创建新分支并发起 PR。

### 方法 B：Git 命令行

初始化本地文件夹：

```bash
cd AINotest
git init
git add .
git commit -m "docs: add initial AI course notes"
git branch -M main
git remote add origin https://github.com/<用户名>/AINotest.git
git push -u origin main
```

第一次推送时可能要求登录。推荐通过 Git Credential Manager 或 GitHub CLI 完成认证，不要把密码或令牌直接写在远程地址里。

## 6. 日常修改流程

每次开始工作前先同步：

```bash
git pull
```

修改文件后检查状态：

```bash
git status
```

查看具体变化：

```bash
git diff
```

提交已完成的修改：

```bash
git add .
git commit -m "docs: update course 2 setup guide"
git push
```

一次提交尽量只完成一个清晰目标。提交说明建议使用动词开头，例如：

- `docs: add deep search notes`
- `feat: add website hero section`
- `fix: correct mobile navigation`
- `chore: ignore local environment files`

## 7. 分支与 Pull Request

需要多人协作或修改较大时，不要直接改 `main`。

```bash
git switch -c docs/course-notes
git add .
git commit -m "docs: improve course notes"
git push -u origin docs/course-notes
```

推送后，GitHub 通常会显示 `Compare & pull request`。PR 中应说明：

1. 修改了什么。
2. 为什么修改。
3. 如何验证。
4. 是否还有未解决的问题。

审查者可以逐行评论。修改推送到同一分支后，PR 会自动更新。

## 8. 合并冲突

当两个人修改了同一文件的相邻内容，Git 可能无法自动合并。冲突标记通常类似：

```text
<<<<<<< HEAD
当前分支的内容
=======
另一分支的内容
>>>>>>> branch-name
```

处理步骤：

1. 阅读冲突双方的内容，确定最终版本。
2. 删除 `<<<<<<<`、`=======` 和 `>>>>>>>` 标记。
3. 运行测试或检查文档。
4. `git add` 已解决的文件。
5. 完成提交并继续推送。

不要盲目选择“全部采用某一侧”，应先理解两边修改的目的。

## 9. Issue 与项目管理

Issue 适合记录：

- 课程作业任务。
- 网页缺陷。
- 配置报错。
- 待补充的资料。
- 多人讨论和方案选择。

一个好的 Issue 包括环境、复现步骤、预期结果、实际结果、截图和错误日志。日志中应先删除密钥、邮箱等敏感信息。

## 10. README 写作

一个清晰的 README 通常包含：

```markdown
# 项目名称

一句话说明项目做什么。

## 目录

## 安装与使用

## 示例

## 内容说明

## 贡献方式

## 许可证
```

本课程仓库的 README 用于索引三课内容，后续新增笔记时应同步更新。

## 11. 安全习惯

以下内容不应提交：

- API 密钥、访问令牌、账号密码。
- `.env` 文件中的真实值。
- 私钥、证书和浏览器凭据。
- 含有个人信息或未脱敏数据的文件。

提交前运行：

```bash
git status
git diff
```

如果密钥曾经被提交，仅删除文件还不够，因为历史记录仍可能保留。应立即在服务商平台撤销或轮换密钥，再清理仓库历史。

`.gitignore` 示例：

```gitignore
.env
.env.*
!.env.example
node_modules/
*.log
.DS_Store
Thumbs.db
```

## 12. 本课程仓库的协作练习

1. 新建分支 `docs/name-add-reflection`。
2. 在 `README.md` 的课程索引中补充自己的学习记录入口。
3. 提交一条说明清晰的 commit。
4. 推送到 GitHub 并发起 PR。
5. 请一位同学检查格式、链接和敏感信息。
6. 合并后删除已经完成的远程分支。

## 13. 常用命令速查

| 命令 | 用途 |
| --- | --- |
| `git status` | 查看工作区和暂存区状态 |
| `git diff` | 查看未暂存的修改 |
| `git add <文件>` | 把修改加入暂存区 |
| `git commit -m "说明"` | 创建版本快照 |
| `git pull` | 获取并整合远程更新 |
| `git push` | 上传本地提交 |
| `git switch -c <分支>` | 创建并切换分支 |
| `git switch <分支>` | 切换已有分支 |
| `git log --oneline` | 查看简洁提交历史 |
| `git remote -v` | 查看远程仓库地址 |

## 14. 课堂总结

最小工作流可以概括为：

```text
获取最新版本 → 修改 → 检查 → 提交 → 推送
```

协作工作流可以概括为：

```text
创建分支 → 修改 → 提交 → 推送 → PR → 审查 → 合并
```

