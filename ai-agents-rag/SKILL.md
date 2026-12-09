---
name: ai-agents-rag
description: Super-powered AI agents skill — Prompt engineering, Tool-calling, RAG, Multi-agent orchestration with safety gates and idempotency for AI agents.
version: "2.0.0"
category: ai-agents
technologies:
  - llm
  - rag
  - qdrant
  - ollama
  - multi-agent
  - tool-calling
agent_compatible:
  - OpenCode
  - Claude-Code
  - Cline
  - Hermes-agent
permissions_needed:
  - edit
  - shell
  - read
---

# 🤖 AI-Agents-RAG — مهارة الوكلاء الذكية وRAG الفائقة

## ما يمكن لهذه المهارة أن تفعله في أي وكيل ذكاء اصطناعي

هذه المهارة تحول أي وكيل إلى **مصمم أنظمة ذكاء اصطناعي متقدمة** capable من بناء وكلاء ذكية مع استدعاء الأدوات، RAG، والت orchestration متعدد الوكلاء مع بوابات أمان ومطابقة idempotency.

القدرات:
1. تصميم العقود أولاً (Pydantic schemas) ثم الوكلاء
2. بناء أنظمة RAG مع Qdrant + Ollama محلياً
3. التشتيت العربي يحترم حدود الجمل
4. تقييم الاسترجاع قبل التوليد
5. orchestration متعدد الوكلاء مع Trace IDs + idempotency
6. موافقة بشرية للإجراءات عالية التأثير
7. وضع محاكاة افتراضي لكل فعل خارجي

---

## 📋 القواعد الجوهرية (إلزامية)

### 1. التصميم بالعقود أولاً
- صمّم العقود أولا (Pydantic schemas) ثم الوكلاء
- كل أداة: اسم، وصف، مخطط دخل/خرج، حد تكلفة (راجع درس AISA_MAX_COST_USD)

### 2. RAG (استرجاع معزز بالتوليد)
- Qdrant + Ollama محلياً
- chunking عربي يحترم حدود الجمل
- قيّم الاسترجاع قبل التوليد (لا توليد قبل التحقق من جودة الاسترجاع)

### 3. Multi-Agent
- orchestrator + Trace IDs + idempotency
- موافقة بشرية للإجراءات عالية التأثير (راجع درس Allamni)

### 4. Simulation-first (المحاكاة أولاً)
- أي فعل خارجي (إرسال/تحكم/دفع) خلف بوابة `human_approved`
- وضع محاكاة افتراضي (راجع دروس Fleet/Safety)

### 5. الصدق والشفافية
- لا تدّعي نماذج أو بيانات غير موجودة
- صرّح بـmocked في README (راجع درس Mawasilati)

---

## 🧩 أمثلة عملية

### مثال 1: وكيل مع استدعاء أدوات وعقود Pydantic
```python
from pydantic import BaseModel, Field
from typing import Optional, List, Dict, Any
from enum import Enum

class ToolCall(BaseModel):
    name: str = Field(..., description="اسم الأداة")
    description: str = Field(..., description="وصف الأداة")
    input_schema: Dict[str, Any] = Field(..., description="مخطط المدخلات")
    output_schema: Dict[str, Any] = Field(..., description="مخطط المخرجات")
    max_cost_usd: float = Field(0.01, description="حد التكلفة بالدولار")

class AgentResponse(BaseModel):
    success: bool
    data: Optional[Dict[str, Any]] = None
    trace_id: str
    human_approval_required: bool = False
    cost_usd: float = 0.0
```

### مثال 2: نظام RAG مع Qdrant
```python
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams
import ollama

client = QdrantClient(host="localhost", port=6333)

def create_collection(name: str, vector_size: int = 384):
    client.recreate_collection(
        collection_name=name,
        vectors_config=VectorParams(size=vector_size, distance=Distance.COSINE),
    )

def search_similar(query: str, collection: str, limit: int = 5):
    # توليد تضمين للاستعلام
    response = ollama.embeddings(model="nomic-embed-text", prompt=query)
    query_vector = response["embedding"]
    
    # البحث في Qdrant
    results = client.search(
        collection_name=collection,
        query_vector=query_vector,
        limit=limit,
    )
    return results
```

### مثال 3: Multi-Agent Orchestrator مع Trace ID
```python
import uuid
from typing import Dict, Any

class Orchestrator:
    def __init__(self):
        self.agents: Dict[str, Any] = {}
        self.trace_store: Dict[str, list] = {}
    
    def route(self, task: str, agent_name: str) -> Dict[str, Any]:
        trace_id = str(uuid.uuid4())
        
        if trace_id not in self.trace_store:
            self.trace_store[trace_id] = []
        
        self.trace_store[trace_id].append({
            "agent": agent_name,
            "task": task,
            "status": "processing",
        })
        
        # تنفيذ الوكيل مع idempotency
        result = self.agents[agent_name].execute(task, trace_id=trace_id)
        
        self.trace_store[trace_id].append({
            "agent": agent_name,
            "status": "completed",
            "result": result,
        })
        
        return {"trace_id": trace_id, "result": result}
    
    def requires_human_approval(self, action_type: str) -> bool:
        high_impact = {"payment", "delete", "send_email", "update_settings"}
        return action_type in high_impact
```

---

## 🔌 دليل التكامل مع الوكلاء

```yaml
description: "AI-Agents-RAG skill — Prompt + Tool-calling + RAG + Multi-agent"
mode: edit
permissions: [edit, shell, read]
```

---

## 🧪 testes

```python
# tests/test_ai_agents_skill.py
import pytest

def test_tool_has_cost_limit():
    """التحقق من أن كل أداة لها حد تكلفة."""
    tool = ToolCall(name="search", description="검색", input_schema={}, output_schema={}, max_cost_usd=0.01)
    assert tool.max_cost_usd <= 1.0

def test_human_approval_required():
    """التحقق من أن الإجراءات عالية التأثير تحتاج موافقة بشرية."""
    orch = Orchestrator()
    assert orch.requires_human_approval("payment") == True
    assert orch.requires_human_approval("read") == False
```

---

## 📊 معيار الإنجاز

- [ ] العقود مصممة بـ Pydantic قبل الوكلاء
- [ ] كل أداة لها اسم، وصف، مخطط دخل/خرج، حد تكلفة
- [ ] RAG يستخدم Qdrant + Ollama مع chunking عربي
- [ ] تقييم الاسترجاع يتم قبل التوليد
- [ ] Multi-agent مع Trace IDs + idempotency
- [ ] بوابة human_approved للإجراءات عالية التأثير
- [ ] وضع محاكاة افتراضي لكل فعل خارجي
- [ ] لا ادعاء بنماذج غير موجودة (mocked موثق في README)

---

## 🔒 حقوق الاستخدام

مفتوحة المصدر تحت رخصة **MIT**.
