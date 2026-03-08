# 2.1 Transformer 架构

> GPT、BERT 等模型的基础

---

## 🏗️ Transformer 核心组成

```
输入 → 位置编码 → 编码器/解码器 → 输出
              ↑
         多头注意力 + 前馈网络
```

---

## 🔍 自注意力机制 (Self-Attention)

### 核心思想

每个词与其他词的关系（相关性）：

```
Attention(Q, K, V) = softmax(QK^T / √d_k) × V
```

- **Q (Query)**: 我要找什么
- **K (Key)**: 我有什么
- **V (Value)**: 实际内容

### 多头注意力

```python
# 多头 = 多个注意力并行
MultiHead(Q, K, V) = Concat(head_1, ..., head_h) × W^O

where head_i = Attention(QW_i^Q, KW_i^K, VW_i^V)
```

---

## 📍 位置编码 (Positional Encoding)

Transformer 没有顺序概念，需要添加位置信息：

```python
# 公式
PE(pos, 2i) = sin(pos / 10000^(2i/d))
PE(pos, 2i+1) = cos(pos / 10000^(2i/d))
```

---

## 🏛️ Encoder vs Decoder

| 组件 | Encoder | Decoder |
|------|---------|---------|
| 注意力 | 双向 (self-attention) | 单向 (masked self-attention) |
| 用途 | 理解输入 | 生成输出 |
| 模型 | BERT | GPT |

### 典型模型

| 模型 | 架构 | 特点 |
|------|------|------|
| BERT | Encoder | 双向理解 |
| GPT | Decoder | 自回归生成 |
| T5 | Encoder-Decoder | 序列到序列 |

---

## 📊 模型参数规模

| 模型 | 参数量 | 发布时间 |
|------|--------|----------|
| GPT-1 | 117M | 2018 |
| GPT-2 | 1.5B | 2019 |
| GPT-3 | 175B | 2020 |
| GPT-4 | ~1.7T (估计) | 2023 |
| LLaMA-3 | 8B/70B | 2024 |
| Mistral-7B | 7B | 2023 |

---

## 📚 推荐资源

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762) - 原始论文
- [Jay Alammar 博客](https://jalammar.github.io/illustrated-transformer/) - 图解 Transformer
