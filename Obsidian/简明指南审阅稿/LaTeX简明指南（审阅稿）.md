---
status: 未审核
---

# LaTeX 简明指南

| 我想做什么 | 从哪里查 |
| --- | --- |
| 从空文件生成一份中文 PDF | [[#编译第一份中文文档\|编译第一份中文文档]] |
| 写标题、分章节、强调文字 | [[#文字与章节\|文字与章节]] |
| 写要点或分步骤 | [[#排列表项\|排列表项]] |
| 放一张居中的图，引用它的编号 | [[#插入图片\|插入图片]] |
| 排多列数据，设置对齐和边框 | [[#编排表格\|编排表格]] |
| 区分行内公式、独立公式和编号公式 | [[#选择公式环境\|选择公式环境]] |

## 编译第一份中文文档

准备带中文支持的 TeX Live 或 MiKTeX，使用 XeLaTeX 编译。把下面整段以 UTF-8 保存为 `main.tex`。

```latex
\documentclass[a4paper,12pt]{ctexart}
\usepackage{amsmath,graphicx}
\title{我的学习笔记}
\author{你的名字}
\date{\today}

\begin{document}
\maketitle
\section{第一节}
这是我的第一段中文。
\end{document}
```

在文件所在目录运行下面的命令。成功后会得到 `main.pdf`，其中有标题、作者、日期和一节正文。

```bash
xelatex -halt-on-error main.tex
```

`\documentclass` 选择文档类型，`ctexart` 适合中文短文。方括号里的 `a4paper,12pt` 设置纸张和基础字号。`\begin{document}` 前是**导言区**，用于加载宏包、设置标题等。多个宏包可以用逗号一起加载。`\maketitle` 在它所在的位置排出标题。

后面的列表、图片、表格和公式示例都放在 `\begin{document}` 和 `\end{document}` 之间。模板已经加载了插图用的 `graphicx` 和公式引用用的 `amsmath`。

## 文字与章节

| 想得到的效果 | 写法 |
| --- | --- |
| 粗体、斜体、下划线 | `\textbf{重点}`、`\textit{example}`、`\underline{关键词}` |
| 分段 | 在两段源码之间留一个空行 |
| 节、小节、更小的节 | `\section{节名}`、`\subsection{小节名}`、`\subsubsection{小小节名}` |
| 篇、章 | `\part{篇名}` 可用于更大的分组。`\chapter{章名}` 适用于 `report`、`book` 或相应的 `ctexrep`、`ctexbook` 类 |

用模板中的 `ctexart` 写短文时，从 `\section` 开始就够了。已有的 `article` 文档也可在导言区用 `\usepackage{ctex}` 加入中文支持。制作幻灯片可用 `beamer`。

## 排列表项

每一项都从 `\item` 开始。列要点用 `itemize`，列步骤用 `enumerate`，序号会自动生成。

```latex
\begin{itemize}
  \item 课堂笔记
  \item 课后练习
\end{itemize}

\begin{enumerate}
  \item 保存源文件。
  \item 编译并打开 PDF。
\end{enumerate}
```

## 插入图片

把示例图片复制到 `main.tex` 所在的目录，并命名为 `repo.png`，就可以直接使用下面的例子。[仓库里的示例图片](../附件/Git仓库结构.png)

```latex
\begin{figure}[htbp]
  \centering
  \includegraphics[width=0.8\linewidth]{repo.png}
  \caption{Git 的工作区和暂存区}
  \label{fig:git}
\end{figure}

提交流程见图~\ref{fig:git}。
```

`0.8\linewidth` 表示当前行宽的 80%。`figure` 是浮动环境，`[htbp]` 允许 LaTeX 在当前位置、页顶、页底或浮动页中排放。把 `\label` 放在 `\caption` 后可引用正确的图号。新增交叉引用后通常要编译两遍，PDF 中的 `??` 才会变为编号。

## 编排表格

`table` 负责标题和浮动位置，`tabular` 负责单元格。`l`、`r`、`c` 分别让一列靠左、靠右、居中。列格式中的竖线画竖边框，`\hline` 画横线。

```latex
\begin{table}[htbp]
  \centering
  \caption{笔记进度}
  \begin{tabular}{|l|r|c|}
    \hline
    主题 & 页数 & 状态 \\
    \hline
    Git & 3 & 完成 \\
    \hline
  \end{tabular}
\end{table}
```

三列数据用两个 `&` 分开。每行末尾的 `\\` 结束这一行，最后一行下方要画横线时也要先结束该行。

## 选择公式环境

| 排版目的 | 写法 | 编号 |
| --- | --- | --- |
| 嵌在一句话里 | `质能关系为 $E=mc^2$。` | 无 |
| 独占一行，供读者直接看 | `\[ E=mc^2 \]` | 无 |
| 后文要按编号引用 | 下面的 `equation` 环境 | 自动编号 |

```latex
\begin{equation}
  E = mc^2
  \label{eq:energy}
\end{equation}

静止能量可由式~\eqref{eq:energy} 求得。
```

`\eqref` 会带上圆括号。想从预览反推公式写法时，也可使用原笔记里收藏的工具。[在线 LaTeX 公式编辑器](https://www.latexlive.com/)

[CTeX 宏集与手册](https://ctan.org/pkg/ctex) · [LaTeX 官方文档](https://www.latex-project.org/help/documentation/) · [[LaTeX简明指南|对照原笔记]] · [[./README|返回系列索引]]

[[笔记导航|总目录]]
