# 1.4 自然语言处理 (NLP)

> 让机器理解人类语言

---

## 📝 文本预处理

| 技术 | 描述 |
|------|------|
| 分词 (Tokenization) | 将文本切分成词/子词 |
| 词干提取 (Stemming) | 还原到词根 |
| 词形还原 (Lemmatization) | 还原到词元 |
| 停用词去除 | 移除常见词 |

### 示例

```python
# 英文分词
from nltk.tokenize import word_tokenize
tokens = word_tokenize("Hello world!")

# 中文分词
import jieba
words = jieba.lcut("我爱机器学习")
```

---

## 📊 特征提取

### Bag of Words (BoW)

```python
from sklearn.feature_extraction.text import CountVectorizer
vectorizer = CountVectorizer()
X = vectorizer.fit_transform(corpus)
```

### TF-IDF

```python
from sklearn.feature_extraction.text import TfidfVectorizer
vectorizer = TfidfVectorizer()
X = vectorizer.fit_transform(corpus)
```

---

## 🔤 词嵌入 (Word Embeddings)

| 方法 | 描述 |
|------|------|
| Word2Vec | 词向量学习 |
| GloVe | 全局词向量 |
| FastText | 子词嵌入 |

### 使用示例

```python
# gensim
from gensim.models import Word2Vec
model = Word2Vec(sentences, vector_size=100, window=5, min_count=1)
```

---

## 🔄 RNN 与序列模型

### RNN 问题

- 梯度消失/爆炸
- 难以捕捉长距离依赖

### LSTM (Long Short-Term Memory)

```
门控机制：
- 遗忘门：决定丢弃什么
- 输入门：决定存储什么  
- 输出门：决定输出什么
```

### GRU

比 LSTM 更简单，效果相近

---

## 📚 推荐资源

- [Hugging Face Course](https://huggingface.co/learn) - Transformers 入门
- [NLP 课程](https://www.deeplearning.ai/courses/) - deeplearning.ai

---

## 下一步

进入 [[../02-LLM-Scientist/]] 学习 LLM 架构
