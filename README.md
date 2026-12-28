<!-- README for the 2027 exam-preparation hub -->

<div align="center">

# 2027 考前复习总目录

**英语一 · 计算机 408 · 思想政治理论**

把分散的复习网页整合到一个入口。作文背诵、词汇速刷、句子训练、写作讲义、政治背诵与 408 错题复习，按科目快速进入。

<p>
  <a href="https://nottiaaa.github.io/english-study/"><strong>打开复习总目录 →</strong></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Exam-2027-31486b?style=flat-square" alt="Exam 2027">
  <img src="https://img.shields.io/badge/Subjects-English%20%7C%20408%20%7C%20Politics-2f6f58?style=flat-square" alt="Subjects">
  <img src="https://img.shields.io/badge/Platform-Web-777777?style=flat-square" alt="Platform">
  <a href="https://github.com/Nottiaaa/english-study/commits/main"><img src="https://img.shields.io/github/last-commit/Nottiaaa/english-study?style=flat-square" alt="Last commit"></a>
</p>

</div>

---

## 项目简介

这是一个面向 **2027 年考研复习** 的个人学习导航站，集中管理英语一、计算机 408 和思想政治理论的在线学习页面。

项目本身是一个轻量级入口页：按照科目组织不同专题，每个专题链接到对应的独立练习页面。它不试图把所有学习内容塞进一个页面，而是让各模块保持相对独立、便于维护和迭代。

## 在线入口

| 科目 | 学习模块 | 内容 |
|:---|:---|:---|
| **英语一** | [作文精背](https://nottiaaa.github.io/english-study/english/essays/) | 11 篇：5 篇大作文、5 篇小作文及会议纪要 |
| **英语一** | [单词速刷](https://nottiaaa.github.io/english-study/vocab-mobile.html) | 真题词汇、熟词多义与 2027 作文热点 |
| **英语一** | [知经造句训练](https://nottiaaa.github.io/english-study/english-sentences/) | 第 4 章，围绕 7 个话题进行造句练习 |
| **英语一** | [知经写作讲义](https://nottiaaa.github.io/english-study/english-writing/) | 第 3–7 章，包含图表描述、话题素材与范文 |
| **计算机 408** | [408 历史错题复习](https://nottiaaa.github.io/408-study-plan/) | 按考纲复习数据结构、组成原理、操作系统与计算机网络错题 |
| **思想政治理论** | [肖四考前三天 · 40 问](https://nottiaaa.github.io/english-study/politics/xiao4/) | 按天组织背诵，标记掌握情况 |
| **思想政治理论** | [大题研判 · 25 问](https://nottiaaa.github.io/english-study/politics/predictions/) | 第 34–38 题，包含口诀、详答与命题依据 |

## 页面结构

```text
english-study/
├── index.html                  # 根入口，自动跳转至复习总目录
├── english/
│   ├── index.html              # 英语一专题目录
│   └── essays/
│       └── index.html          # 作文精背
├── vocab-mobile.html           # 单词速刷
├── english-sentences/
│   └── index.html              # 知经造句训练
├── english-writing/
│   └── index.html              # 知经写作讲义
├── politics/
│   ├── xiao4/
│   │   └── index.html          # 肖四背诵
│   └── predictions/
│       └── index.html          # 政治大题研判
├── tab-icons/                  # 各页面图标
└── vocab-kai-2018.css           # 词汇页面样式资源
```

> 408 学习站独立维护在 [Nottiaaa/408-study-plan](https://github.com/Nottiaaa/408-study-plan)，本仓库只保留跳转入口。

## 使用方式

### 在线访问

打开 [2027 考前复习总目录](https://nottiaaa.github.io/english-study/)，选择科目和专题即可进入对应页面。

### 本地运行

本项目以静态 HTML、CSS 和 JavaScript 页面为主，无需安装项目依赖。克隆仓库后，可使用 Python 启动本地静态服务器：

```bash
git clone https://github.com/Nottiaaa/english-study.git
cd english-study

python3 -m http.server 8000
```

然后访问：

`http://127.0.0.1:8000/`

## 项目说明

- **个人复习工具：** 内容围绕个人考研复习需求组织，不是官方考试资料或培训机构产品。
- **模块独立：** 各专题页面分别维护，导航页负责归类和跳转。
- **持续迭代：** 复习内容、题目与页面功能会根据实际使用情况调整。
- **进度提示：** 政治专题目录可读取浏览器本地保存的背诵标记，并展示掌握、卡住和未评数量。清理浏览器站点数据可能影响这些本地记录。

## 相关项目

- [计算机 408 学习站](https://github.com/Nottiaaa/408-study-plan) · [在线访问](https://nottiaaa.github.io/408-study-plan/)
- [计算机专业英语词汇](https://github.com/Nottiaaa/cs-english-vocab) · [在线访问](https://nottiaaa.github.io/cs-english-vocab/)

---

<div align="center">

**把复习内容归好类，把每天的学习落实到具体任务。**

[打开复习总目录](https://nottiaaa.github.io/english-study/) · [查看项目源码](https://github.com/Nottiaaa/english-study)

</div>
