# 提交规范（学生必读）

> 本仓库采用 **Fork + Pull Request** 协作：先 Fork 到自己的账号，之后所有提交都推到自己的 fork，最后由老师审核合入原仓库 `main`。
> 完整操作见 [docs/学生操作手册.md](docs/学生操作手册.md)。

## 1. 自己的文件夹

`students/` 下**已为每位同学预建好** `学号-姓名` 文件夹，**不要新建、不要改名**，也不要动别人的文件夹。

用例文件统一放在 `students/学号-姓名/cases/模块名/` 下。

## 2. 分支命名

在**自己的 fork** 里建长期分支，分支名格式：`学号-姓名`（和文件夹名一致），例如 `2024001-张三`。建议用学号或拼音，避免中文分支名在部分环境出现编码问题。

- 不要直接在 `main` 分支上写用例。
- 每次开始写作业前，先从老师原仓库（`upstream`）同步最新 `main`。

## 3. 提交信息（Commit Message）

格式：`[用例] 学号-姓名 - 简述`，建议带上第几节课和模块名。

示例：
- `[用例] 2024001-张三 第3节课 - 新增微信授权新增患者用例`
- `[用例] 2024001-张三 第4节课 - 修正出院登记预期结果`

要求：一句话说清改了什么，不要写"update"、"修改文件"这类无意义信息。

## 4. 提交流程

1. **同步上游**（每节课开始）：
   ```bash
   git fetch upstream
   git checkout main
   git merge upstream/main
   git checkout 学号-姓名
   git merge main
   ```
2. 确认当前在自己的分支上（`git branch` 看 `*` 号）。
3. 编写/修改用例（只动自己文件夹）。
4. 提交：
   ```bash
   git add .
   git commit -m "[用例] 学号-姓名 第N节课 - 简述"
   ```
   PyCharm 用 `Ctrl+K`，勾选改动文件、填规范提交信息、点 `Commit`。
5. 推送到**自己的 fork**：`git push origin 学号-姓名`（PyCharm 用 `Ctrl+Shift+K`）。
6. 打开自己的 fork 页面 → **Contribute → Open pull request**，确认 base 是 `mxwang1234/cqietesting-course` 的 `main`、compare 是自己的分支，点 **Create pull request**，等待老师审核合入。
7. 若已有未合并的 PR，继续 push 到同一分支即可，PR 会自动更新，不用重复新建。

## 5. 避免冲突

- 只改自己文件夹内的文件。
- 每节课先同步 `upstream`，再开始写。
- 若 PR 提示冲突：同步 `upstream/main` → 合并进自己的分支 → 解决冲突 → push，PR 会自动更新。
- 不确定的地方先问教师，**不要强推（force push）**，也不要向老师原仓库 push。
