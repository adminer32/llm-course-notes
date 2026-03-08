# 📚 LLM Course 学习笔记

> 基于 [mlabonne/llm-course](https://github.com/mlabonne/llm-course) 整理

**⭐ 76k+ stars** - 最火的 LLM 学习课程

---

## 🎯 课程结构

```
┌─────────────────────────────────────────────┐
│              LLM Fundamentals               │
│         (数学、Python、神经网络)             │
│                 ↓                           │
│             LLM Scientist                   │
│         (微调、量化、Transformer)           │
│                 ↓                           │
│              LLM Engineer                   │
│           (RAG、部署、提示工程)            │
└─────────────────────────────────────────────┘
```

---

## 📖 目录

### 第一部分：基础

| 文件 | 描述 |
|------|------|
| [数学基础](./01-Fundamentals/数学基础.md) | 线性代数、微积分、概率论 |
| [Python机器学习](./01-Fundamentals/Python机器学习.md) | NumPy、Pandas、Scikit-learn |
| [神经网络](./01-Fundamentals/神经网络.md) | MLP、反向传播、过拟合 |
| [NLP](./01-Fundamentals/NLP自然语言处理.md) | 文本处理、词嵌入、RNN/LSTM |

### 第二部分：LLM 科学家

| 文件 | 描述 |
|------|------|
| [Transformer架构](./02-LLM-Scientist/Transformer架构.md) | Attention、位置编码 |
| [模型微调](./02-LLM-Scientist/模型微调.md) | LoRA、QLoRA、DPO |
| [模型量化](./02-LLM-Scientist/模型量化.md) | GPTQ、GGUF、AWQ |

### 第三部分：LLM 工程师

| 文件 | 描述 |
|------|------|
| [RAG](./03-LLM-Engineer/RAG检索增强生成.md) | 向量数据库、知识库 |
| [本地部署](./03-LLM-Engineer/本地部署.md) | llama.cpp、Ollama |
| [提示工程](./03-LLM-Engineer/提示工程.md) | Few-shot、CoT、ReAct |

### 附录

| 文件 | 描述 |
|------|------|
| [Notebooks](./Notebooks.md) | 实战代码集合 |

---

## 🚀 快速开始

### 1. 环境准备

```bash
# 创建环境
conda create -n llm python=3.10
conda activate llm

# 安装基础库
pip install torch numpy pandas scikit-learn
```

### 2. 推荐学习顺序

1. **初学者**: 01-Fundamentals → 03-LLM-Engineer (先会用)
2. **进阶**: 02-LLM-Scientist (深入理解)
3. **深入**: 全部

---

## 📚 推荐资源

- [LLM Engineer's Handbook](https://packt.link/a/9781836200079) - 配套书籍
- [DeepWiki](https://deepwiki.com/mlabonne/llm-course/) - 在线交互版
- [Hugging Face Course](https://huggingface.co/learn) - Transformers
- [Fast.ai](https://course.fast.ai/) - 实践课程

---

## 🤝 贡献

欢迎提交 PR 完善笔记！

---

*由 AI 助手整理 - 2026-03-08*
