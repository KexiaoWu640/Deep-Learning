# Deep-Learning 学习记录

本仓库是个人深度学习 / 大语言模型的学习工作区。核心内容围绕
Sebastian Raschka 的 *Build a Large Language Model (From Scratch)* 展开：
包括我写的**理论学习笔记**、**项目代码解读**，以及配套的**从零实现代码**。

---

## 📘 我自己写的两份文档

| 文档 | 内容 | 篇幅 |
|---|---|---|
| [**理论学习笔记.md**](LLMs-from-scratch/理论学习笔记.md) | 理论主线：从交叉熵推导到注意力机制、GPT 架构每个组件存在的理由、预训练/微调/对齐理论，以及 RMSNorm、SwiGLU、RoPE、GQA、MLA、MoE、线性注意力等现代架构演进的理论逻辑。含公式速查表与「理论 ↔ 代码」对照表 | 约 1350 行，52 个公式推导 |
| [**项目解读报告.md**](LLMs-from-scratch/解读报告-README.md) | 代码导览：仓库结构、逐文件解剖核心实现、全部 bonus 材料清单、架构改进的实测数字、环境配置、学习路线与避坑指南 | 约 960 行 |

建议阅读顺序：先看**解读报告**了解全貌 → 再读**理论学习笔记**深入原理。

---

## 📂 目录结构

```
Deep-Learning/
├── README.md                      ← 你在这里
├── .gitignore
├── Untitled-1.ipynb               ← 我的练手 notebook（PyTorch 基础 / FashionMNIST）
└── LLMs-from-scratch/             ← 从零实现 LLM 的完整代码（学习用副本）
    ├── 理论学习笔记.md              ★ 理论文档
    ├── 解读报告-README.md           ★ 代码解读文档
    ├── ch01/ … ch07/              ← 正文代码 + 大量 bonus 材料
    ├── appendix-A/ … appendix-E/   ← PyTorch 入门、LoRA、训练循环技巧
    ├── setup/                      ← 环境配置指南
    └── pkg/llms_from_scratch/      ← 可 pip 安装的 Python 包
```

---

## 许可范围

本仓库中由我独立编写的代码和原创学习笔记采用 [MITNC-1.0（MIT + NO CLAUDE）](LICENSE)。书籍配套代码、上游示例和其他第三方资料沿用原作者的许可证。

## 🔖 关于 `LLMs-from-scratch/` 的声明

该目录是 **[rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)
的学习副本**，原作者为 Sebastian Raschka，采用 **Apache License 2.0**。
版权归原作者所有，本仓库仅作个人学习用途，原许可证见
[LICENSE.txt](LLMs-from-scratch/LICENSE.txt)。

- 上游快照 commit：`cdbd33e6d57a71e20ea31434841095fac50cecd8`
- 想获取最新版本或提交 issue，请访问**上游原始仓库**
- 本副本去除了原有 `.git` 目录（如需完整的 git 历史，请重新 clone 上游）

若你是原作者且认为本仓库的转载方式不妥，请通过 issue 联系我，我会立即处理。

---

## 🚀 快速开始

```bash
# 1. 安装依赖
pip install -r LLMs-from-scratch/requirements.txt

# 2. 自检环境
python LLMs-from-scratch/setup/02_installing-python-libraries/python_environment_check.py

# 3. 从第 2 章开始按顺序跑 notebook
jupyter lab LLMs-from-scratch/ch02/01_main-chapter-code/ch02.ipynb
```

正文全部章节都可以在普通笔记本上跑完，不需要 GPU（有 NVIDIA GPU 会自动使用）。

> **注**：`data/`（FashionMNIST，约 82 MB）和 `.venv/`（约 3.5 GB）体积过大且可自动生成，
> 已通过 `.gitignore` 排除，不上传到 GitHub。

---

## 📚 参考资源

- 原书 / 上游仓库：<https://github.com/rasbt/LLMs-from-scratch>
- 作者博客：<https://sebastianraschka.com>
- 续作 *Build a Reasoning Model (From Scratch)*：<https://github.com/rasbt/reasoning-from-scratch>
