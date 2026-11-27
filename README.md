# 高中物理竞赛一轮讲义

高中物理竞赛一轮使用的讲义，有知识讲解、例题推导、题图和解答过程图。想调整正文或配图，可以编辑 LaTeX 和 TikZ 源码。仓库也保存了二轮讲义和测试资料。

## 最新讲义

全书有 32 章、附录 E 和高阶 A1—A6，共 765 道例题。每题配有题图，解答中也用可编辑的 TikZ 图说明变量、方向和区域怎样进入推导。封面署名董兴习、合肥一六八中学、19719272621，不印日期。翻过封面即可查看目录。

- [下载讲义PDF](https://github.com/sabercldong/physics-competition-first-round/releases/download/v2026.10.24-no-preface/physics-competition-first-round.pdf)
- [下载可编辑源码与TikZ](https://github.com/sabercldong/physics-competition-first-round/releases/download/v2026.10.24-no-preface/physics-competition-first-round-sources-tikz.zip)
- [查看发布版本与附件](https://github.com/sabercldong/physics-competition-first-round/releases/tag/v2026.10.24-no-preface)
- [修订与验收报告](audit/completeness_20261024/修订与验收报告.md) · [编译说明](audit/completeness_20261024/编译与修订说明.md)

这一版补写了原先只列提纲的知识段和解答中省略的步骤，也调整了内容过少的尾页。共新增 27 段讲解和 29 幅可编辑的 TikZ 图。改过哪些证明、计算和配图，以及检查了哪些页面，可查验收报告。

## 主要内容

- `output/pdf/高中物理竞赛一轮讲义.pdf`：最新合订本；本目录的历史分卷、分章版本见[发布说明](output/pdf/发布说明.md)。`二轮/` 保存二轮讲义。
- `sample/xes-original/restructured-complete/`：一轮书稿主项目。
  - `main.tex`、`style.tex`：合订本入口及公共排版设置。
  - `generated/chapters/`、`generated/appendices/`：当前成书使用的章节及附录。
  - `advanced/`：高阶选读书稿。
  - `chapters/`、`appendices/`、`assets/`：专题源稿与配图素材。
  - `tools/`：生成、审校和发布脚本。
  - `audit/`：审校记录及来源台账。
- `sample/xes-original/`：分节源稿与历史整理稿。
- `sample/xes-second-round/`：二轮讲义源稿。
- `audit/completeness_20261024/`：本次处理报告、分区审校记录及机器核验数据；此前审校记录继续保留。
- `output/tests/`：测试资料；`output/论文修改/`：论文修改文件。

## 获取文件

PDF、图片、字体和 Word 文档通过 Git LFS 保存。克隆前安装 Git LFS，再执行：

```sh
git lfs install
git clone https://github.com/sabercldong/physics-competition-first-round.git
cd physics-competition-first-round
git lfs pull
```

## 编译说明

主书稿用 XeLaTeX 编译，需要中文排版宏包以及 TikZ、PGFPlots、tcolorbox 等。解压后保留素材与源文件的相对位置。以下命令在主项目目录编译合订本。

```sh
cd sample/xes-original/restructured-complete
mkdir -p build/local
xelatex -interaction=nonstopmode -halt-on-error -file-line-error -recorder -output-directory=build/local main.tex
xelatex -interaction=nonstopmode -halt-on-error -file-line-error -recorder -output-directory=build/local main.tex
```

如日志仍提示交叉引用发生变化，再编译一次。输出为`build/local/main.pdf`。直接编辑当前已审校的TeX即可，无需重新运行历史讲次生成器。覆盖规则及复核方法见[编译与修订说明](audit/completeness_20261024/编译与修订说明.md)。

仓库保留当前书稿与正式输出，不包含本机构建缓存、临时 OCR 文件、虚拟环境及备份目录。

## 历史修订（2026-10-03）

当时修正了题干条件、例号顺序、术语和书末记号说明，并同步分册与组合文件；该历史合订本为1106页。记录见`audit/全书复查问题_修订完成记录_20261003.md`，历史49份一轮PDF清单见`output/pdf/发布清单_20261003.json`。当前完整内容请使用上方最新讲义。
