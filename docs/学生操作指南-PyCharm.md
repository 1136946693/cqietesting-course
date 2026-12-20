# 学生操作指南 · PyCharm 图形界面版

本指南假设你已安装 PyCharm，且**教师已把你添加为仓库协作者**。全程点按钮操作，不需要敲 Git 命令。

> **前提：仓库是 Private（私有）**，为保护全班姓名学号。没被加为协作者之前，打开仓库链接会显示 404、克隆也会失败，这是正常的。
> 开通步骤：注册 GitHub 账号 → 把用户名报给老师 → 接受邀请邮件 → 登录后再做下面的第一步。详见《学生操作手册》第零部分。

---

## 一、第一次克隆仓库（只做一次）

1. 打开 PyCharm，在欢迎界面点 **Get from VCS**
   （若已打开项目：`File → New → Project from Version Control`）。
2. Version control 选 **Git**。
3. URL 填：`https://github.com/mxwang1234/cqietesting-course.git`
4. Directory 选一个本地存放路径，点 **Clone**。
5. 弹出 **Connect to GitHub** 登录窗口时，点 **Sign in with your browser**（用浏览器登录），在打开的页面点绿色 **Authorize** 完成授权。
   - 若浏览器页面加载慢，刷新一次再点；也可以切到 **Token** 标签填 Personal Access Token（勾选 `repo` 权限）。
   - **GitHub 不接受账号密码**，不要填登录密码。
6. 克隆完成后，PyCharm 右下角出现 **Git** 工具窗口，左侧出现项目文件树。若提示 `Repository not found`，先回去确认协作者邀请是否已接受。

---

## 二、建立自己的分支（只做一次）

1. 在 PyCharm 底部点 **Git** 工具窗口 → 上方 **Branches** 按钮（或右下角分支名）。
2. 点 **New Branch**。
3. 分支名填 `学号-姓名`，和你在 `students/` 下的文件夹名一致，例如 `249970243-赵泽宇`，点 Create。
   （建议用学号或拼音，避免中文分支名在部分环境出现编码问题。）
4. 确认右下角分支名已变成你自己的分支。

> 之后每次都在这个分支上写用例，不要切回 main 写。

---

## 三、建立自己的文件夹（只做一次）

1. 在左侧文件树右键 `students` 目录 → `New → Directory`，起名 `学号-姓名`。
2. 在该文件夹内新建 `README.md`，照示例填写个人信息和模块清单。
3. 在文件夹内新建 `cases` 目录，再按模块建子目录（如 `01-系统管理`、`02-组织管理`、`03-随访管理`、`04-消息管理`）。

---

## 四、日常写用例（每周重复）

1. **先更新**：点工具栏的更新按钮（或 `Git → Pull`），把最新内容拉下来。
2. **写用例**：复制 `templates/测试用例模板.md` 到你的模块目录，按模板填写。
3. **提交**：
   - 按 `Ctrl+K`（或点工具栏的 Commit 勾图标）打开提交窗口。
   - 勾选你改动的文件。
   - 提交信息按格式写：`[用例] 学号-姓名 - 简述`，例如 `[用例] 2024001-张三 - 新增随访记录用例`。
   - 点 **Commit**。
4. **推送**：按 `Ctrl+Shift+K`（或点工具栏的 Push 箭头），把提交推到远程仓库。

---

## 五、发起合并请求（Pull Request）

推送后，在浏览器里操作：

1. 打开 `https://github.com/mxwang1234/cqietesting-course`，点 **Pull requests** 标签（推送自己分支后，页面上方通常会出现绿色的 **Compare & pull request** 按钮，点它更快）。
2. 确认 **base: `main` ← compare: `学号-姓名`**（左边是 main，右边是你自己的分支，别选反）。
3. 标题写清本次提交内容，如 `249970243-赵泽宇 第3节课 提交随访管理用例`，点 **Create pull request**。
4. 等待教师审核合并。**`main` 由老师统一合入，不要自己推送或合并**（私有仓库免费版没有自动拦截，请务必遵守）。

---

## 六、常见问题

- **Pull 时提示冲突**：说明别人改了同一文件。只改自己文件夹一般不会有冲突；若出现，先点 `Merge` 解决，或找教师协助，不要强行 Push。
- **Push 被拒绝**：先 Pull 再 Push；如果是往 `main` 推，请改成推自己的分支（`main` 由老师统一合入）。
- **克隆时提示 Repository not found / 网页 404**：仓库是 Private，说明协作者邀请还没接受或浏览器没登录 GitHub，先完成开通步骤。
- **反复弹登录框**：确认浏览器授权时点的是绿色 Authorize 按钮；仍不行就用 Token 方式。
- **看不到 Git 工具窗口**：菜单 `View → Tool Windows → Git` 打开。
- **提交信息写错了**：提交窗口里可以 Amend（修改上次提交），但推送后不建议改。

---

## 七、快捷操作速查

| 操作 | 快捷键 / 位置 |
|---|---|
| 提交 Commit | Ctrl+K |
| 推送 Push | Ctrl+Shift+K |
| 更新 Pull | Git → Pull |
| 切换分支 | Git → Branches |
| 查看日志 | Git → Log |
