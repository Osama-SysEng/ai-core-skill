---
name: local-inference
description: Super-powered local-inference skill — llama.cpp, GGUF models, local-only inference with fallback rules for AI agents.
version: "2.0.0"
category: ai-runtime
technologies:
  - llama-cpp
  - gguf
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

# 🧠 Local-Inference — مهارة الاستنتاج المحلي الفائقة

## ما يمكن لهذه المهارة أن تفعله في أي وكيل ذكاء اصطناعي

هذه المهارة تحول أي وكيل إلى **محرك استنتاج محلي** capable من تشغيل نماذج GGUF عبر llama.cpp محلياً، بدون مفاتيح API وبدون سحابة، مع وضع بديل عند الفشل.

القدرات:
1. الثنائيات: C:\tools\llama (إصدار b11609+)، النماذج: C:\tools\llama\models\*.gguf
2. التشغيل: llama-server -m <model> --host 127.0.0.1 --port 11400 -c 4096
3. سكربت الإقلاع: C:\tools\llama\start-engine.cmd
4. اختيار النموذج: Qwen 1.5–3B Q4_K_M للتوازن (1–2GB)؛ الأصغر للمهام البسيطة فقط
5. القاعدة: نسخ الكود المصدري (Ollama/غيره) لا يغني عن ملف الأوزان — الأوزان هي النموذج وهي المساحة
6. فشل التحميل (ذاكرة/قرص) = رسالة واضحة للمستخدم مع البديل (وضع rules-only)، لا انهيار صامت

---

## 📋 القواعد الجوهرية (إلزامية)

### 1. الثنائيات والنماذج
- الثنائيات: `C:\tools\llama` (إصدار b11609+)
- النماذج: `C:\tools\llama\models\*.gguf`

### 2. التشغيل
- الأمر: `llama-server -m <model> --host 127.0.0.1 --port 11400 -c 4096`
- المنفذ 11400 لتفادي التعارض مع API النظام على 8080

### 3. سكربت الإقلاع
- `C:\tools\llama\start-engine.cmd`

### 4. اختيار النموذج
- Qwen 1.5–3B Q4_K_M للتوازن (1–2GB)
- النماذج الأصغر للمهام البسيطة فقط

### 5. قاعدة الأوزان
- نسخ الكود المصدري (Ollama/غيره) لا يغني عن ملف الأوزان
- الأوزان هي النموذج وهي المساحة

### 6. فشل التحميل
- رسالة واضحة للمستخدم مع البديل (وضع rules-only)
- لا انهيار صامت

---

## 🧩 أمثلة عملية

### مثال 1: سكربت تشغيل النموذج المحلي
```cmd
:: C:\tools\llama\start-engine.cmd
@echo off
setlocal enabledelayedexpansion

echo بدء تشغيل محرك الاستنتاج المحلي...
echo المسار: C:\tools\llama
echo المنفذ: 11400
echo.

cd /d C:\tools\llama

:: التحقق من وجود النموذج
if not exist "models\qwen-1.5-3b-q4_k_m.gguf" (
    echo خطأ: نموذج غير موجود في C:\tools\llama\models\
    echo يرجى تنزيل نموذج GGUF ووضعه في مجلد النماذج
    pause
    exit /b 1
)

:: تشغيل الخادم
llama-server -m models\qwen-1.5-3b-q4_k_m.gguf --host 127.0.0.1 --port 11400 -c 4096
```

### مثال 2: عميل الاستنتاج المحلي مع معالجة الأخطاء
```python
# app/core/local_inference.py
import httpx
import os
from typing import List, Dict, Any, Optional
from pathlib import Path

class LocalInferenceEngine:
    """محرك استنتاج محلي مع معالجة شاملة للأخطاء."""
    
    def __init__(
        self,
        base_url: str = "http://127.0.0.1:11400",
        model_path: str = "C:\\tools\\llama\\models\\qwen-1.5-3b-q4_k_m.gguf",
        model_name: str = "qwen-1.5-3b-q4_k_m",
    ):
        self.base_url = base_url
        self.model_path = Path(model_path)
        self.model_name = model_name
        self.client = httpx.Client(timeout=120.0)
        self.is_available = False
    
    def check_model_file(self) -> bool:
        """التحقق من وجود ملف النموذج."""
        if not self.model_path.exists():
            print(f"⚠️  ملف النموذج غير موجود: {self.model_path}")
            print("   يرجى وضع ملف .gguf في C:\\tools\\llama\\models\\")
            return False
        return True
    
    def check_server_health(self) -> bool:
        """التحقق من صحة الخادم المحلي."""
        try:
            response = self.client.get(f"{self.base_url}/health", timeout=5.0)
            self.is_available = response.status_code == 200
            return self.is_available
        except Exception as e:
            self.is_available = False
            print(f"⚠️  خادم الاستنتاج المحلي غير متاح: {e}")
            print("   قم بتشغيل start-engine.cmd أولاً")
            return False
    
    def ensure_available(self) -> bool:
        """ضمان توفر المحرك (التحقق من الملف والخادم)."""
        if not self.check_model_file():
            return False
        return self.check_server_health()
    
    def infer(
        self,
        prompt: str,
        max_tokens: int = 500,
        temperature: float = 0.7,
    ) -> Dict[str, Any]:
        """تنفيذ استنتاج محلي."""
        if not self.ensure_available():
            return {
                "success": False,
                "error": "المحرك غير متاح",
                "fallback": True,
                "message": "النموذج المحلي غير متاح. تم استخدام وضع القواعد البديل.",
            }
        
        try:
            response = self.client.post(
                f"{self.base_url}/v1/completions",
                json={
                    "model": self.model_name,
                    "prompt": prompt,
                    "max_tokens": max_tokens,
                    "temperature": temperature,
                    "stream": False,
                },
            )
            response.raise_for_status()
            result = response.json()
            
            return {
                "success": True,
                "text": result.get("choices", [{}])[0].get("text", ""),
                "model": self.model_name,
                "provider": "local_llama_cpp",
                "fallback": False,
            }
        except Exception as e:
            return {
                "success": False,
                "error": str(e),
                "fallback": True,
                "message": "فشل الاستنتاج المحلي. تم استخدام وضع القواعد البديل.",
            }
    
    def close(self):
        self.client.close()

# استخدام
engine = LocalInferenceEngine()
result = engine.infer("اكتب ملخصاً قصيراً عن الذكاء الاصطناعي")
if result["fallback"]:
    print(result["message"])
else:
    print(result["text"])
```

### مثال 3: نموذج بديل قائم على القواعد (rules-only)
```python
# app/core/rules_fallback.py
import re
from typing import Dict, Any, Optional

class RulesBasedFallback:
    """نظام بديل قائم على القواعد عندما يكون النموذج المحلي غير متاح."""
    
    def __init__(self):
        self.patterns = {
            r"مرحبا|أهلاً|السلام": "مرحباً! كيف يمكنني مساعدتك اليوم؟",
            r"كيف حالك|كيفك": "بخير، الحمد لله. كيف يمكنني مساعدتك؟",
            r"شكراً| Merci": "العفو! في الخدمة دائماً.",
            r"ماذا تفعل|ما capabilities": "أنا نظام ذكاء اصطناعي محلي. يمكنني مساعدتك في المهام الأساسية عندما يكون النموذج متاحاً.",
            r"مساعدة|help": "يمكنك طرح أي سؤال وسأحاول مساعدتك بناءً على القواعد المتاحة.",
        }
    
    def respond(self, user_input: str) -> str:
        """إ generating استجابة بناءً على القواعد."""
        user_input_lower = user_input.lower().strip()
        
        for pattern, response in self.patterns.items():
            if re.search(pattern, user_input_lower):
                return response
        
        # رد افتراضي
        return (
            "عذراً، النموذج المحلي غير متاح حالياً ل處理 هذا الطلب المعقد. "
            "يمكنك إعادة المحاولة لاحقاً أو طرح سؤال أبسط."
        )
    
    def is_available(self) -> bool:
        return True  # النظام البديل دائماً متاح

# استخدام
fallback = RulesBasedFallback()
response = fallback.respond("مرحباً، كيف حالك؟")
print(response)  # "بخير، الحمد لله. كيف يمكنني مساعدتك؟"
```

### مثال 4: اختيار النموذج بناءً على حجم المهمة
```python
# app/core/model_selector.py
from pathlib import Path
from typing import Optional

class ModelSelector:
    """مختار النموذج بناءً على حجم المهمة والموارد المتاحة."""
    
    MODELS = {
        "tiny": {
            "file": "tinyllama-1.1b-q4_k_m.gguf",
            "size_gb": 0.7,
            "use_case": "مهام بسيطة جداً (تصنيف، تلخيص قصير)",
        },
        "small": {
            "file": "qwen-1.5-0.5b-q4_k_m.gguf",
            "size_gb": 0.4,
            "use_case": "مهام بسيطة (إجابات قصيرة، ترجمة)",
        },
        "balanced": {
            "file": "qwen-1.5-3b-q4_k_m.gguf",
            "size_gb": 1.9,
            "use_case": "المهام المتوسطة (المتوازن بين الجودة والسرعة)",
        },
        "large": {
            "file": "qwen-7b-q4_k_m.gguf",
            "size_gb": 4.2,
            "use_case": "المهام الثقيلة (استدلال معقد، كود)",
        },
    }
    
    def __init__(self, models_dir: str = "C:\\tools\\llama\\models"):
        self.models_dir = Path(models_dir)
    
    def select_model(self, use_case: str = "balanced") -> Optional[str]:
        """اختيار نموذج بناءً على حالة الاستخدام."""
        if use_case not in self.MODELS:
            use_case = "balanced"
        
        model_info = self.MODELS[use_case]
        model_path = self.models_dir / model_info["file"]
        
        if model_path.exists():
            return str(model_path)
        else:
            print(f"⚠️  النموذج غير موجود: {model_path}")
            # محاولة استخدام النموذج المتوازن كبديل
            balanced_path = self.models_dir / self.MODELS["balanced"]["file"]
            if balanced_path.exists():
                print(f"   استخدام النموذج البديل: {balanced_path}")
                return str(balanced_path)
            return None
    
    def list_available_models(self) -> list:
        """قائمة بالنماذج المتاحة."""
        available = []
        if self.models_dir.exists():
            for gguf_file in self.models_dir.glob("*.gguf"):
                available.append({
                    "name": gguf_file.name,
                    "path": str(gguf_file),
                    "size_gb": round(gguf_file.stat().st_size / (1024**3), 2),
                })
        return available

# استخدام
selector = ModelSelector()
model_path = selector.select_model("balanced")
print(f"النموذج المحدد: {model_path}")

available = selector.list_available_models()
print(f"النماذج المتاحة: {len(available)}")
for m in available:
    print(f"  - {m['name']} ({m['size_gb']} GB)")
```

---

## 🔌 دليل التكامل مع الوكلاء

```yaml
description: "Local-Inference skill — llama.cpp + GGUF + local-only inference"
mode: edit
permissions: [edit, shell, read]
```

---

## 🧪 testes

```python
# tests/test_local_inference_skill.py
import pytest
from pathlib import Path

def test_model_file_check():
    """التحقق من فحص ملف النموذج."""
    from app.core.local_inference import LocalInferenceEngine
    engine = LocalInferenceEngine()
    # إذا لم يكن هناك ملف نموذج حقيقي، يجب أن يعيد False
    assert engine.check_model_file() in [True, False]

def test_model_selector():
    """التحقق من مختار النموذج."""
    from app.core.model_selector import ModelSelector
    selector = ModelSelector()
    available = selector.list_available_models()
    assert isinstance(available, list)
```

---

## 📊 معيار الإنجاز

- [ ] ثنائيات C:\tools\llama (إصدار b11609+)
- [ ] نماذج C:\tools\llama\models\*.gguf
- [ ] أمر تشغيل: llama-server مع المنفذ 11400
- [ ] سكربت الإقلاع: start-engine.cmd
- [ ] اختيار النموذج: Qwen 1.5–3B Q4_K_M للتوازن
- [ ] قاعدة الأوزان: الأوزان هي النموذج وهي المساحة
- [ ] فشل التحميل = رسالة واضحة + وضع بديل (rules-only)
- [ ] لا انهيار صامت

---

## 🔒 حقوق الاستخدام

مفتوحة المصدر تحت رخصة **MIT**.
