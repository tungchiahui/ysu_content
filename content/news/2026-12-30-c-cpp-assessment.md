---
title: 燕鹰战队 C/C++ 基础考核通知
authors:
  - 董佳辉
visibility: public
---

燕鹰战队将于 2027 年 1 月 6 日（星期三）19:00 在三教开展 C/C++ 基础考核。请参加考核的同学提前配置好开发环境，熟悉 CMake + Ninja 工程模板和代码提交流程。

## 一、考核安排

| 项目 | 具体安排 |
| --- | --- |
| 考核时间 | 2027 年 1 月 6 日（星期三）19:00 |
| 考核地点 | 三教 |
| 考核形式 | 选择题、判断题、编程题 |
| 编程题数量 | 5 道 |

具体教室及考核安排以群内通知为准。

## 二、考核范围

考核范围以[燕鹰战队 Wiki](https://ysu.tungchiahui.cn/wiki) 中的 [C/C++ 教程](https://ysu.tungchiahui.cn/wiki/2023-10-05-cplusplus-jiao-xue)为准，具体内容请参照 Wiki 目录说明。

- C 语言基础部分。
- C++ 教程从开头到「命名空间」的全部内容，**包含「命名空间」章节**。

## 三、工程要求

每道编程题均须使用教程中的 **CMake + Ninja 工程模板**新建一个独立工程。请确保每个工程都能单独完成配置、编译和运行。

- [CMake 工程模板教程](/wiki/2023-10-05-cplusplus-jiao-xue/0100-c-kai-fa-huan-jing-da-jian-yu-ce-shi)
- [CMake 工程模板源码](https://github.com/tungchiahui/CMake_Template)

## 四、提交规范

**提交规范与工程规范合计占考核总成绩的 20%。**

请在仓库根目录下按下表组织答案和工程。

| 题目 | 提交路径 | 要求 |
| --- | --- | --- |
| 选择题、判断题 | `answers/choice.txt` 或 `answers/choice.md` | 两类题的答案写在同一文件中，格式任选其一 |
| 编程题第一题 | `one/` | 独立的 CMake 工程 |
| 编程题第二题 | `two/` | 独立的 CMake 工程 |
| 编程题第三题 | `three/` | 独立的 CMake 工程 |
| 编程题第四题 | `four/` | 独立的 CMake 工程 |
| 编程题第五题 | `five/` | 独立的 CMake 工程 |

例如，第一题的工程文件应放在 `one/` 目录下，包括 `one/CMakeLists.txt`、`one/CMakePresets.json` 及相应源码。其余四题按同样的方式分别组织。

## 五、提交方式

如需了解如何安装 Git、提交代码并推送到远程仓库，请参阅 [Git 教程](/wiki/2023-12-29-git-jiao-xue)。

1. 在本人的 GitHub 或 GitCode 账号下创建公开仓库。
2. 按上述目录结构提交全部答案和工程，并确认仓库可公开访问。
3. 打开[飞书考核提交表格](https://yxi9i6nvn3r.feishu.cn/sheets/YWjtsTDaihIAnVtOjVscm2DQngb)，将**仓库主页链接**填写到**「仓库链接」**列。

请勿填写个人主页、单个文件或子目录的链接。提交截止时间以现场通知为准，最终以截止前在飞书表格中最后一次填写的仓库链接为准。

## 六、考核纪律

- 须由本人独立完成考核。
- 允许查阅公开资料、技术文档及相关教程。
- 禁止直接抄袭他人代码或答案。
- **禁止使用 AI 工具生成代码或答案。**
