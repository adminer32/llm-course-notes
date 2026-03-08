# 3.1 RAG (检索增强生成)

> 让 LLM 访问外部知识

---

## 🤔 什么是 RAG？

```
用户问题 → 检索 → 相关文档 → 生成回答
           ↓
        向量数据库
```

### 解决的问题

- 知识过时
- 幻觉 (hallucination)
- 隐私/安全

---

## 🏗️ RAG 架构

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│   文档      │ →   │  向量数据库   │ →   │   LLM      │
│ (PDF/网页)  │     │ (Chroma等)   │     │  (生成回答) │
└─────────────┘     └──────────────┘     └─────────────┘
      ↓                    ↓
  分词/嵌入              相似度搜索
```

---

## 📝 实现步骤

### 1. 文档处理

```python
from langchain_community.document_loaders import PyPDFLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter

# 加载 PDF
loader = PyPDFLoader("document.pdf")
pages = loader.load()

# 分块
splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200
)
docs = splitter.split_documents(pages)
```

### 2. 向量嵌入

```python
from langchain_community.embeddings import HuggingFaceEmbeddings

embeddings = HuggingFaceEmbeddings(
    model_name="sentence-transformers/all-MiniLM-L6-v2"
)

# 存入向量数据库
from langchain_community.vectorstores import Chroma
db = Chroma.from_documents(docs, embeddings)
```

### 3. 检索

```python
# 查询
query = "什么是机器学习？"
docs = db.similarity_search(query, k=3)

# 获取上下文
context = "\n\n".join([doc.page_content for doc in docs])
```

### 4. 生成

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="gpt-4")
prompt = f"基于以下上下文回答问题：\n\n{context}\n\n问题：{query}"
response = llm.invoke(prompt)
```

---

## 🗄️ 向量数据库

| 数据库 | 特点 |
|--------|------|
| **Chroma** | 轻量，易用 |
| **Weaviate** | 开源，分布式 |
| **Pinecone** | 云服务，稳定 |
| **Milvus** | 大规模生产级 |
| **Qdrant** | 高性能 |

---

## 📚 推荐资源

- [LangChain 官方文档](https://python.langchain.com/)
- [RAG 教程](https://github.com/langchain-ai/rag-from-scratch)
