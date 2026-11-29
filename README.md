# 数字信号处理 · 从零到期末

按信号、采样、DFT、IIR、FIR、结构实现六步学习。六章覆盖 112 个教材课后题编号，21 项指定作业和 17 道往年题在所属支线逐步讲解。重点内容包括 DTFT 与 DFT 的 Parseval 定理、线性相位 FIR 的四种结构和设计方法、IIR 设计。思维导图和结构图使用 SVG。

- 网站入口为 [docs/index.html](docs/index.html)。
- 分章 Markdown 源稿位于 [handout](handout/)，逐题复核记录见 [核对记录](AUDIT.md)。
- 生成网页需要 Python 3 和 Pandoc 3。在仓库根目录运行 **python build.py**。
- GitHub Pages 从 **main** 分支的 **/docs** 发布。网页保留原生 MathML 作为无 JavaScript 时的回退，并使用随站点分发的 MathJax 3.2.2（MathML → SVG）统一公式字形；无需 CDN，可离线阅读。构建时统一将一元负号标记为 MathML 运算符。第三方许可证见 [MathJax LICENSE](docs/assets/mathjax/LICENSE)。
