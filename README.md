# Math LaTeX Notebook Skill

将手写或截图里的数学题整理成 ElegantBook 风格 LaTeX 笔记，并生成可复习的 PDF。

这个 skill 适合用来整理高数、考研数学、竞赛数学等手写题目。它强调三件事：

- 先辨析手写解法是否正确，不把错误推导直接排版进去。
- 每道题先给“解题方向”，再写正式解答。
- 生成 PDF 后检查目录、公式、页眉和分页是否适合复习。

## 安装

把 `math-latex-notebook` 文件夹复制到你的 Codex skills 目录：

```bash
mkdir -p ~/.codex/skills
cp -R math-latex-notebook ~/.codex/skills/
```

然后重启 Codex。

## 使用方式

在 Codex 中上传手写图片，并说明你想整理成数学 PDF。例如：

```text
[$math-latex-notebook] 帮我把这几张高数题整理成一份 PDF 笔记。
```

如果你已经有一个 ElegantBook 项目，skill 会优先沿用现有结构：

- `main.tex`
- `chapters/`
- `handwritten/`
- `output/`
- `ElegantBook_Template/`

## 推荐笔记结构

每一类题目建议按这个顺序排版：

1. 本类题目
2. 题目与解题方向
3. 正文解答
4. 方法总结

“本类题目”只放题目类型和核心方法，不放答案；答案留在正文解答里。

## 编译

在 LaTeX 项目根目录运行：

```bash
latexmk -xelatex -interaction=nonstopmode -halt-on-error -outdir=output main.tex
```

如果需要强制重新生成：

```bash
latexmk -g -xelatex -interaction=nonstopmode -halt-on-error -outdir=output main.tex
```

## 注意

这个仓库只包含 Codex skill 本身，不包含你的个人笔记、手写图片或生成的 PDF。
