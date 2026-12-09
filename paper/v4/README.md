# V4 中文论文编译

主文件为 `zh_tex/main.tex`，正文在 `zh_tex/sections/`，图表在 `figs/`。

## 在 VS Code 中编译

1. 使用 LaTeX Workshop 扩展（`James-Yu.latex-workshop`）。
2. 打开 `zh_tex/main.tex` 或 `zh_tex/sections/` 中的章节文件。
3. 保存文件会自动编译；也可以在命令面板执行 `LaTeX Workshop: Build LaTeX project`。
4. 执行 `LaTeX Workshop: View LaTeX PDF file`，在编辑器中预览 PDF。

工作区默认使用 `XeLaTeX (latexmk)`，自动进行所需的多轮编译。
各章节的 `TeX root` 注释指向 V4 主文件。

## 在终端编译

从仓库根目录执行：

```bash
latexmk -cd -xelatex -synctex=1 -interaction=nonstopmode -file-line-error -halt-on-error paper/v4/zh_tex/main.tex
```

生成文件为 `zh_tex/main.pdf`。保存正文后再次运行同一命令即可更新。

## 编译依赖

当前环境已安装编译依赖。在新的 Debian/Ubuntu 环境中可执行：

```bash
sudo apt-get update
sudo apt-get install -y --no-install-recommends \
  texlive-xetex texlive-lang-chinese texlive-latex-extra \
  texlive-bibtex-extra texlive-publishers texlive-fonts-recommended latexmk
```

LaTeX Workshop 是编辑器扩展，XeLaTeX、BibTeX 和 latexmk 是生成 PDF 所需的程序，两者都需要安装。
