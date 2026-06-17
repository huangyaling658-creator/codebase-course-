# Codebase-to-Course · Claude Skill

> 把任意代码库变成一份精美、可交互的单页 HTML 课程，向非技术人讲清楚「这段代码是怎么工作的」。

## 这是什么

一个 [Claude Code](https://claude.com/claude-code) Skill。指给它一个项目，它会读完代码、理清各部分怎么咬合，然后生成一个**自包含的交互式 HTML 课程**——滚动式分章导航、动画可视化、嵌入式小测验，以及「代码 + 大白话翻译」左右对照。整个课程在浏览器里跑，零配置（唯一外部依赖是 Google Fonts CDN）。

## 怎么用

在 Claude Code 里指向一个代码来源即可触发：

- **本地文件夹** —— "把 ./my-project 做成课程"
- **GitHub 链接** —— "make a course from https://github.com/user/repo"
- **当前项目** —— 已在某个代码库里时，直接说 "turn this into a course"

也可以说"把这个代码讲明白""interactive tutorial from code""codebase walkthrough"等触发。

## 输出长什么样

生成一个**目录**，包含预构建的 `styles.css`、`main.js`、每个模块的 HTML 文件，以及组装好的 `index.html`——直接浏览器打开就能看：

- 📜 滚动驱动的分模块讲解
- 🎬 动画可视化图解
- ✅ 嵌入式互动小测验
- 🔤 代码与大白话并排翻译

## 目录结构

```
codebase-to-course/
├── SKILL.md            ← Skill 说明书
└── references/         ← 设计系统与模板
    ├── _base.html / _footer.html
    ├── build.sh
    ├── styles.css / main.js
    ├── content-philosophy.md
    ├── design-system.md
    ├── interactive-elements.md
    └── module-brief-template.md
```

---

由 [Santa](https://github.com/huangyaling658-creator) 一个人 + AI 打造。
