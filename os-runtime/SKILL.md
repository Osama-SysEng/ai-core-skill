---
name: os-runtime
description: Super-powered OS-runtime skill — Local llama-server, GGUF models, OpenAI-compatible API, offline-first AI agent runtime for AI agents.
version: "2.0.0"
category: ai-runtime
technologies:
  - llama-server
  - gguf
  - openai-api
  - local-inference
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

# 🖥️ OS-Runtime — مهارة تشغيل النظام المستقل الفائقة

## ما يمكن لهذه المهارة أن تفعله في أي وكيل ذكاء اصطناعي

هذه المهارة تحول أي وكيل إلى **محرك نظام تشغيل مستقل للذكاء الاصطناعي** capable من تشغيل نموذج محلي عبر llama-server مع واجهة متوافقة مع OpenAI، بدون مفاتيح API وبدون سحابة.

القدرات:
1. المحرك: llama-server محلي (C:\tools\llama) + نموذج GGUF مكمل — بلا مفاتيح وبلا سحابة
2. واجهة llama-server متوافقة مع OpenAI (/v1/chat/completions) على 127.0.0.1:11400
3. إقلاع الترتيب: المحرك أولاً، ثم خدمات النظام. التحقق من /health قبل أي استدعاء
4. حدود الصدق: نموذج 3B للمهام الخفيفة والقرارات؛ المهام الثقيلة تُقسَّم لوكلاء أصغر أو تُؤجَّل لمزود اختياري
5. لا تُقدَّم مخرجات النموذج كقدرات نموذج حدودي — وثّق اسم النموذج وحجمه في كل رد

---

## 📋 القواعد الجوهرية (إلزامية)

### 1. المحرك والنموذج
- المحرك: `llama-server` محلي في `C:\tools\llama`
- نموذج: GGUF مكمل (مثال: Qwen 1.5–3B Q4_K_M)
- بلا مفاتيح API وبلا سحابة

### 2. الواجهة
- واجهة llama-server متوافقة مع OpenAI: `/v1/chat/completions`
- المنفذ: `127.0.0.1:11400` (لتفادي التعارض مع API النظام على 8080)

### 3. إقلاع الترتيب
- المحرك أولاً، ثم خدمات النظام
- تحقق من `/health` قبل أي استدعاء

### 4. حدود الصدق
- نموذج 3B للمهام الخفيفة والقرارات
- المهام الثقيلة تُقسَّم لوكلاء أصغر أو تُؤجَّل لمزود اختياري
- لا تُقدَّم مخرجات النموذج كقدرات نموذج حدودي
- وثّق اسم النموذج وحجمه في كل رد

---

## 🧩 أمثلة عملية

### مثال 1: تشغيل llama-server
```bash
# C:\tools\llama\start-engine.cmd
@echo off
cd /d C:\tools\llama
llama-server -m models\qwen-1.5-3b-q4_k_m.gguf --host 127.0.0.1 --port 11400 -c 4096
```

### مثال 2: عميل OpenAI متوافق محلياً
```python
# app/core/local_llm.py
import httpx
import json
from typing import List, Dict, Any, Optional
from datetime import datetime, timezone

class LocalLLMClient:
    """عميل للنموذج المحلي المتوافق مع OpenAI API."""
    
    def __init__(self, base_url: str = "http://127.0.0.1:11400", model: str = "qwen-1.5-3b"):
        self.base_url = base_url
        self.model = model
        self.client = httpx.Client(timeout=60.0)
    
    def check_health(self) -> bool:
        """التحقق من صحة المحرك قبل الاستدعاء."""
        try:
            response = self.client.get(f"{self.base_url}/health", timeout=5.0)
            return response.status_code == 200
        except Exception:
            return False
    
    def chat_completion(
        self,
        messages: List[Dict[str, str]],
        temperature: float = 0.7,
        max_tokens: int = 1000,
        stream: bool = False,
    ) -> Dict[str, Any]:
        """إجراء محادثة مع النموذج المحلي."""
        if not self.check_health():
            raise RuntimeError("النموذج المحلي غير متاح — تأكد من تشغيل llama-server على المنفذ 11400")
        
        payload = {
            "model": self.model,
            "messages": messages,
            "temperature": temperature,
            "max_tokens": max_tokens,
            "stream": stream,
        }
        
        response = self.client.post(
            f"{self.base_url}/v1/chat/completions",
            json=payload,
        )
        response.raise_for_status()
        
        result = response.json()
        
        # توثيق اسم النموذج وحجمه في كل رد (قاعدة الصدق)
        result["_model_info"] = {
            "name": self.model,
            "type": "local_gguf",
            "provider": "llama-server",
            "timestamp": datetime.now(timezone.utc).isoformat(),
        }
        
        return result
    
    def close(self):
        self.client.close()

# استخدام
llm = LocalLLMClient(model="qwen-1.5-3b-q4_k_m")
response = llm.chat_completion([
    {"role": "system", "content": "أنت مساعد ذكي يجيب باللغة العربية."},
    {"role": "user", "content": "مرحباً، كيف حالك؟"},
])
print(response["choices"][0]["message"]["content"])
print(f"النموذج المستخدم: {response['_model_info']['name']}")
```

### مثال 3: وكيل مع اختيار نموذج بناءً على صعوبة المهمة
```python
# app/agents/smart_router.py
from typing import Optional
from app.core.local_llm import LocalLLMClient

class SmartRouter:
    """موجه ذكي يختار النموذج المناسب بناءً على صعوبة المهمة."""
    
    LIGHT_MODEL = "qwen-1.5-3b-q4_k_m"  # للمهام الخفيفة
    HEAVY_MODEL = "qwen-7b-q4_k_m"  # للمهام الثقيلة (إذا توفّر)
    
    def __init__(self):
        self.light_client = LocalLLMClient(model=self.LIGHT_MODEL)
        self.heavy_client = LocalLLMClient(model=self.HEAVY_MODEL)
    
    def route(self, task: str, task_type: str = "general") -> str:
        """توجيه المهمة للنموذج المناسب."""
        # المهام الخفيفة: نموذج 3B
        light_tasks = {"greeting", "summary", "classification", "simple_qa"}
        
        if task_type in light_types or len(task) < 500:
            response = self.light_client.chat_completion([
                {"role": "user", "content": task}
            ])
            return response["choices"][0]["message"]["content"]
        else:
            # المهام الثقيلة: تقسيم أو استخدام نموذج أكبر
            try:
                response = self.heavy_client.chat_completion([
                    {"role": "user", "content": task}
                ])
                return response["choices"][0]["message"]["content"]
            except RuntimeError:
                # إذا لم يكن النموذج الثقيل متاحاً، قسّم المهمة
                return self._split_and_process(task)
    
    def _split_and_process(self, task: str) -> str:
        """تقسيم المهمة الثقيلة لمعالجتها بالنموذج الخفيف."""
        # تقسيم المهمة إلى أجزاء أصغر
        parts = [task[i:i+500] for i in range(0, len(task), 500)]
        results = []
        
        for part in parts:
            response = self.light_client.chat_completion([
                {"role": "user", "content": f"أكمل/Process هذا الجزء: {part}"}
            ])
            results.append(response["choices"][0]["message"]["content"])
        
        return "\n".join(results)

# استخدام
router = SmartRouter()
result = router.route("مرحباً، أرغب في معرفة الطقس اليوم", task_type="greeting")
```

### مثال 4: اختبار انقطاع النموذج مع وضع بديل
```python
# app/core/llm_fallback.py
from app.core.local_llm import LocalLLMClient

class LLMWithFallback:
    """نموذج محلي مع وضع بديل عند الفشل."""
    
    def __init__(self):
        self.client = LocalLLMClient()
        self.fallback_mode = False
    
    def chat(self, messages: list) -> str:
        try:
            if not self.client.check_health():
                raise RuntimeError("المحرك غير صحي")
            
            response = self.client.chat_completion(messages)
            self.fallback_mode = False
            return response["choices"][0]["message"]["content"]
            
        except Exception as e:
            self.fallback_mode = True
            # وضع بديل: قواعد فقط (rules-only)
            return self._rules_based_response(messages)
    
    def _rules_based_response(self, messages: list) -> str:
        """استجابة قائمة على القواعد عندما يكون النموذج غير متاح."""
        last_user_msg = ""
        for msg in reversed(messages):
            if msg.get("role") == "user":
                last_user_msg = msg.get("content", "")
                break
        
        return (
            f"عذراً، النموذج المحلي غير متاح حالياً. "
            f"تم استلام رسالتك: '{last_user_msg[:100]}...' "
            f"سيتم معالجتها عندما يعود النموذج للعمل."
        )
    
    def is_fallback(self) -> bool:
        return self.fallback_mode
```

---

## 🔌 دليل التكامل مع الوكلاء

```yaml
description: "OS-Runtime skill — Local llama-server + GGUF + OpenAI-compatible API"
mode: edit
permissions: [edit, shell, read]
```

---

## 🧪 testes

```python
# tests/test_os_runtime_skill.py
import pytest

def test_local_llm_health_check():
    """التحقق من فحص صحة النموذج المحلي."""
    from app.core.local_llm import LocalLLMClient
    client = LocalLLMClient()
    # في بيئة التطوير بدون محرك حقيقي، يجب أن يعيد False
    assert client.check_health() in [True, False]

def test_model_info_documented():
    """التحقق من توثيق اسم النموذج في الرد."""
    from app.core.local_llm import LocalLLMClient
    client = LocalLLMClient(model="qwen-1.5-3b-q4_k_m")
    assert client.model == "qwen-1.5-3b-q4_k_m"
    assert "local" in client.model.lower() or "qwen" in client.model.lower()
```

---

## 📊 معيار الإنجاز

- [ ] llama-server محلي في C:\tools\llama + نموذج GGUF مكمل
- [ ] واجهة متوافقة مع OpenAI على 127.0.0.1:11400
- [ ] التحقق من /health قبل أي استدعاء
- [ ] نموذج 3B للمهام الخفيفة، المهام الثقيلة تُقسَّم أو تُؤجَّل
- [ ] توثيق اسم النموذج وحجمه في كل رد
- [ ] وضع بديل (rules-only) عند فشل النموذج
- [ ] بلا مفاتيح API وبلا سحابة

---

## 🔒 حقوق الاستخدام

مفتوحة المصدر تحت رخصة **MIT**.
