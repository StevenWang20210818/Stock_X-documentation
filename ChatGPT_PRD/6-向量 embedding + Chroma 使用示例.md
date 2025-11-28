下面给你一个 **“向量 Embedding + ChromaDB 使用示例（适用于你的股票新闻分析微服务）”**
整个示例采用 **Python + FastAPI + Chroma + OpenAI 风格 Embedding API（可替换为任何模型）**，你将可以：

✔ 为每支股票存储新闻的向量
✔ 查询相关新闻（向量相似度搜索）
✔ 每个用户拥有自己独立的向量库命名空间
✔ 可直接集成 Celery 工作流做每日分析

**完全贴合你未来的 LLM 分析架构。**

---

# 📌 架构示意：Embedding → Chroma → Retrieval

---

# 🗂 目录结构示例

```
analysis-service/
 └── app/
      ├── main.py
      ├── chroma_client.py
      ├── embeddings.py
      ├── tasks/
      │      └── vector_store.py
      └── requirements.txt
```

---

# 1️⃣ requirements.txt（关键依赖）

```txt
chromadb==0.5.4
fastapi
uvicorn
httpx
pydantic
python-dotenv
```

如你使用 OpenAI / OpenRouter / DeepSeek 等 embedding：

```txt
openai
```

---

# 2️⃣ Chroma 客户端（本地 or 云端）

`chroma_client.py`

```python
import chromadb
from chromadb.config import Settings

client = chromadb.Client(
    Settings(
        chroma_db_impl="duckdb+parquet",
        persist_directory="./chroma-data"   # 本地文件系统
    )
)

def get_or_create_collection(name: str):
    return client.get_or_create_collection(name=name, metadata={"hnsw:space": "cosine"})
```

说明：

* **duckdb+parquet** → 持久化到文件，可作为家庭服务器运行
* 未来可以切换到 **Chroma Server 模式** 或 **云端分布式模式**
* 每个用户可以建自己的向量库，其实就是不同的 collection

---

# 3️⃣ Embedding 函数（可用任何模型替换）

以 OpenAI / OpenRouter 为例：

`embeddings.py`

```python
import os
from openai import OpenAI

client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))

async def get_embedding(text: str) -> list[float]:
    res = client.embeddings.create(
        model="text-embedding-3-large",
        input=text
    )
    return res.data[0].embedding
```

如果你未来用 **DeepSeek**：

```python
client = OpenAI(base_url="https://api.deepseek.com", api_key=...)
```

或者你也可以用 **本地 embedding 模型（如 bge-large）**。

---

# 4️⃣ 向量写入（每日新闻 → Embedding → Chroma）

`tasks/vector_store.py`

```python
from app.chroma_client import get_or_create_collection
from app.embeddings import get_embedding
import uuid
import asyncio

async def store_news(user_id: int, stock: str, articles: list[dict]):
    """
    每条新闻创建向量并写入 Chroma
    """
    collection_name = f"user_{user_id}_news"
    col = get_or_create_collection(collection_name)

    ids = []
    docs = []
    metadatas = []
    embeds = []

    for article in articles:
        text = article["title"] + "\n" + article.get("content", "")
        emb = await get_embedding(text)

        doc_id = str(uuid.uuid4())

        ids.append(doc_id)
        docs.append(text)
        metadatas.append({
            "stock": stock,
            "source": article.get("source"),
            "timestamp": article.get("timestamp"),
        })
        embeds.append(emb)

    col.add(ids=ids, documents=docs, metadatas=metadatas, embeddings=embeds)

    return {"inserted": len(ids)}
```

你可以在 Celery 里调用这个函数，让所有分析自动化。

---

# 5️⃣ 向量相似搜索（用户查询 → Retrieval）

例如用户要查 "Apple 的供应链风险相关新闻"：

`main.py`

```python
from fastapi import FastAPI
from app.chroma_client import get_or_create_collection

app = FastAPI()

@app.get("/search/{user_id}")
def search_news(user_id: int, query: str):
    col = get_or_create_collection(f"user_{user_id}_news")

    results = col.query(
        query_texts=[query],
        n_results=5
    )

    return {
        "matches": [
            {
                "text": results["documents"][0][i],
                "metadata": results["metadatas"][0][i],
                "distance": results["distances"][0][i]
            }
            for i in range(len(results["documents"][0]))
        ]
    }
```

输出示例：

```json
{
  "matches": [
    {
      "text": "Apple 收购 AI 芯片公司...",
      "metadata": {"stock": "AAPL", "source": "Reuters"},
      "distance": 0.12
    }
  ]
}
```

---

# 6️⃣ 与你的股票分析任务如何结合？

📌 **每天清晨定时：Celery Worker 执行 ——> 抓取新闻 ——> Embedding ——> 写入 Chroma**
📌 **开盘前分析：向量检索相关新闻，做情绪/事件分析**
📌 **收盘后：把一天的重要新闻 embedding 永久存档**

---

# 7️⃣ 可扩展性（Scaling Up）

| 部署方式                               | 特点                   |
| ---------------------------------- | -------------------- |
| **Mac mini 本地存储（DuckDB + Chroma）** | 成本低、读取快、足够你跑几十万条向量   |
| **Docker Chroma Server（分布式）**      | 普通家庭网络即可运行，支持多用户并发查询 |
| **云端托管（K8s）**                      | 支持 1000+ 用户和海量向量     |

你未来可以轻松升级，因为代码完全兼容。

---

# 💡 你下一步可以选：

### 我可以为你生成以下其中一个：

1. **集成 Celery 工作流版本（抓取 → embedding → 分析 → 写入数据库）**
2. **Chroma + LLM 的 RAG 分析示例（股票情绪总结 / 新闻摘要）**
3. **为每个用户自动创建独立向量库的权限系统**
4. **完整的 analysis-service 项目模板（可直接初始化运行）**

你想继续哪一个？
