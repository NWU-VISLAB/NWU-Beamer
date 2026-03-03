
# NWU-Beamer (西北大学 LaTeX 幻灯片模板)

[![License](https://img.shields.io/badge/License-LaTeX%20Project%20Public%20License-blue.svg)](https://www.latex-project.org/lppl/)
[![Platform](https://img.shields.io/badge/Platform-Win%20%7C%20Linux%20%7C%20MacOS-lightgrey.svg)](https://www.tug.org/texlive/)

这是一个专为**西北大学 (Northwest University)** 设计的 LaTeX Beamer 演示文稿模板。该模板为实验室所设计。该模板内置了标准的封面、目录页及内容页样式，支持 XeLaTeX 编译，完美解决中文字体显示问题。

> 💡 **提示**：本模板大量参考了 [浙江大学 Beamer 模板](https://github.com/qychen2001/ZJU-Beamer-Template)，在此向原作者表示感谢。

---

## 📂 项目结构

```text
NWU-Beamer-Template/
├── .git/          
├── res/                   # 资源文件夹 (图片、背景图等)
│   ├── nwu_background.pdf # 全屏背景图
│   ├── nwu_title.png      # 西北大学校徽/标题栏
│   ├── VISLAB.jpg         # 实验室 Logo (如不需要可删除或忽略)
│   └── ...                # 其他图片资源
├── main.tex               # 主文档文件 (在此处编写内容)
├── nwu.sty                # 模板样式文件 (定义主题、颜色、字体等)
├── nwu_beamer.pdf         # 编译生成的示例 PDF
└── README.md              # 项目说明文档
```

![Cover Image](cover.png)