# ZJUT 学位论文格式输出模板（实测校准版）

## 1. 合规检查输出

```markdown
## 任务模式
检查

## 合规结论
部分通过

## 问题清单
1. [P0][G-05] 页眉、页脚字号错误。
   证据：当前为五号 10.5 pt；参考 DOCX 的 header/footer 均为 9 pt。
   修复：改为 9 pt，并复核奇偶页文案。
2. [P1][F-05] “图3-2”只有题注，没有图形。
   证据：PDF 第 47 页仅有“图3-2”标题。
   修复：恢复 Word 原生图表并重新生成插图清单。
3. [P1][T-02] 表内行距过大，横排表跨页。
   证据：表 4-2 占两页。
   修复：表内 10.5 pt、基线约 18.5 bp，横排正文宽度 698 bp。

## 最小修改动作
1. 修改页眉页脚字号并重新导出。
2. 恢复缺失图表。
3. 调整表内行距与横排版心，复检分页。

## 复核摘要
- 已通过：G-01、G-02、G-03、S-01、H-01、B-01
- 已修复：G-05、F-05、T-02
- 待补信息：学校最新的“论文总页数”统计口径
- 下一步：重新生成目录、插图清单、表格清单并编译两遍
```

## 2. 定向修正输出

````markdown
## 任务模式
修正

## 合规结论
不通过（修订前）→ 通过（修订后）

## 修订前问题
1. [P0][H-01] 第一章与第二章未另起一页。
2. [P1][F-01] 图题只有中文。
3. [P1][R-03] 参考文献未采用悬挂缩进。

## 可直接替换的 LaTeX

```latex
\clearpage
\vspace*{4bp}
\section{第二章 材料与方法}
% 章标题正文已含章号，不再让 LaTeX 自动编号
```

```latex
\WZFigureCaptionZH
  {图3-2 吸附试验pH条件的选择}
  {图3-2 吸附试验pH条件的选择}
\WZFigureCaptionEN
  {Figure 3-2. Selection of pH conditions for adsorption test}
```

```latex
\begingroup
\fontsize{10.5bp}{15.0bp}\selectfont
\setlength{\leftskip}{1.5em}
\setlength{\parindent}{-1.5em}
\justifying
[1] 文献条目\par
\endgroup
```

## 复核摘要
- 本轮已修复：H-01、F-01、R-03
- 建议复核：G-06（大写罗马页码）、T-03（三线表线宽）
````

## 3. 论文结构骨架

生成或转换时按以下顺序：

1. 中文封面：校名标识、学位层次、题目、作者、导师、学科、学院、提交日期。
2. 英文封面：英文题目、提交说明、学位、作者、导师、日期。
3. 原创性声明与版权授权书。
4. 题名页：分类号、学校代码、密级、论文题目、作者信息与答辩日期。
5. 中文摘要：论文中文题目、`摘　要`、摘要正文、关键词。
6. 英文摘要：英文题目、`ABSTRACT`、英文正文、`KEY WORDS`。
7. 目录：收录到三级标题。
8. 插图清单：图号加简短中文图题。
9. 表格清单：表号加中文表题。
10. 符号说明、缩略语表（可选）。
11. 第一章 绪论。
12. 后续研究内容章。
13. 结论与展望。
14. 参考文献。
15. 附录（可选）。
16. 致谢。
17. 作者简介及攻读学位期间成果。
18. 学位论文数据集。

## 4. 样式速查

| 对象 | 实测基线 |
|---|---|
| 页面 | A4；上下 72 bp，左右 90 bp |
| 无页码页 | 中文封面、英文封面、声明与授权、题名页 |
| 页眉 | 摘要起；奇数页论文题目，偶数页浙江工业大学硕士学位论文；9 pt；下划线 0.4 pt |
| 页脚页码 | 9 pt；前置大写罗马数字，正文阿拉伯数字从 1 起 |
| 正文 | 宋体/Times New Roman 12 pt；首行 2 字符；基线约 20.4 bp |
| 一级标题 | 黑体 16 pt 居中；每章另起页 |
| 二级标题 | 黑体 14 pt 加粗；段前 24 pt |
| 三级标题 | 黑体 12 pt |
| 图题、表题 | 宋体/Times New Roman 10.5 pt 加粗，中英文两行；基线约 20.3 bp |
| 表内文字 | 10.5 pt；基线约 18.5 bp |
| 三线表 | 顶末线 1.5 pt，栏目线 0.5 pt |
| 公式 | 右对齐按章编号，如 `(4-2)` |
| 参考文献 | 10.5 pt；基线约 19.5 bp；悬挂缩进 1.5 字符；正文上标顺序引用 |
| 后置页 | 致谢、作者简介、学位论文数据集各自另起一页 |

## 5. LaTeX 生成约定

从零生成 LaTeX 时直接读取并复制 `references/zjut-thesis-latex-template.tex`，再替换以下字段：

```latex
\newcommand{\ThesisTitle}{【论文中文题目】}
\newcommand{\ThesisAuthor}{【作者姓名】}
\newcommand{\ThesisSupervisor}{【导师姓名】}
\newcommand{\ThesisSchool}{浙江工业大学}
\newcommand{\ThesisDegree}{硕士}
\newcommand{\ThesisDate}{【提交年月】}
```

模板已经包含：

- `ctexrep` 文档类与 Windows 中文字体配置。
- 奇偶页页眉、页脚和两套页码。
- `titlesec` 的三级标题样式。
- `tocloft` 的目录、插图清单和表格清单格式。
- 双语图题、表题宏。
- 三线表线宽与表内字号。
- `equation` 与 `\tag` 的按章编号示例。
- `pdflscape` 横排页与正读页眉页码。
- `WZBackHeading` 后置页标题与参考文献悬挂缩进。

编译命令：

```powershell
latexmk -xelatex -interaction=nonstopmode -halt-on-error main.tex
```

或：

```powershell
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
```

## 6. 转换完成后的固定复核项

1. `.log` 中无 `Missing character`、缺图、未终止环境。
2. 目录、插图清单、表格清单数量与正文题注一致。
3. 每章另起一页；两个简介页、致谢、数据集独立分页。
4. 所有图和题注在同一页。
5. 横排页页眉、页码正读，不产生额外空白页。
6. PDF 页数、Word 页数及数据集“论文总页数”口径在交付说明中分别报告。
