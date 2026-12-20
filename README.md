# 软件测试课程 · 测试用例协作仓库

本仓库用于《软件性能测试与分析》课程的测试用例编写与协作练习。
所有用例以 Markdown 文件形式管理，通过 Git 提交，目的是让大家熟悉企业中的版本控制与协作流程。

## 目录结构

```
test-cases-repo/
├── README.md                  本说明文件
├── CONTRIBUTING.md            提交规范（必读）
├── templates/                 用例模板
│   └── 测试用例模板.md
├── students/                  学生用例区（每人一个文件夹）
│   └── 学号-姓名/
│       ├── README.md          本人信息 + 完成模块清单
│       └── cases/
│           └── 模块名/
│               └── 用例文件.md
└── docs/                      操作指南
    ├── 学生操作指南-PyCharm.md
    └── 教师操作指南.md
```

## 快速开始（学生）

1. 在 PyCharm 中克隆本仓库：`File → New → Project from Version Control`，填入仓库地址。
2. 阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 了解命名与提交规范。
3. 在 `students/` 下建立自己的文件夹（见模板），按 [学生操作指南](docs/学生操作指南-PyCharm.md) 编写并提交用例。
4. 每次提交前先 `Pull`，减少冲突。

## 教师说明

见 [教师操作指南](docs/教师操作指南.md)：添加协作者、审核合并、处理冲突。

## 约定

- 只提交 `.md` 用例文件，不要提交截图、临时文件或 IDE 配置。
- 每人只修改自己文件夹内的内容，避免互相覆盖。
- 分支命名、提交信息格式见 CONTRIBUTING.md。
