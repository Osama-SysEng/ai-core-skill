---
name: vision-nlp
description: Super-powered Computer Vision + Arabic NLP skill — OpenCV, MediaPipe, Arabic dialect processing with confidence scoring and audit trails for AI agents.
version: "2.0.0"
category: ai-ml
technologies:
  - opencv
  - mediapipe
  - nlp
  - arabic
  - dialects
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

# 👁️ Vision-NLP — مهارة الرؤية الحاسوبية ومعالجة اللغات الطبيعية الفائقة

## ما يمكن لهذه المهارة أن تفعله في أي وكيل ذكاء اصطناعي

هذه المهارة تحول أي وكيل إلى **خبير رؤية حاسوبية ومعالجة لغات طبيعية** capable من تحليل الصور والفيديوهات، ومعالجة النصوص باللغة العربية واللهجات العربية، مع نقاط ثقة ومسارات تدقيق كاملة.

القدرات:
1. رؤية حاسوبية مع OpenCV/MediaPipe للنماذج الأولية
2. توثيق FPS ودقة القياس على عينات حقيقية
3. وحدات التشخيص والتحكيم مع confidence + إصدار النموذج + audit trail
4. معالجة النصوص العربية: الفصحى + المصري + الدرجات
5. مطابقة عربية بمجزوءات قصيرة (جذور ٣-٤ حروف)
6. صور الهمزة المختلفة (ألف مقطوعة vs ألف وصل)
7. ملفات الميديا الكبيرة خارج git (LFS أو تخزين خارجي)

---

## 📋 القواعد الجوهرية (إلزامية)

### 1. رؤية حاسوبية (CV)
- OpenCV/MediaPipe للنماذج الأولية
- وثّق FPS ودقة القياس على عينات حقيقية قبل ادعاء أرقام
- لا أرقام تسويقية بلا دليل

### 2. وحدات التشخيص والتحكيم
- كل نتيجة تحمل `confidence` + نموذج الإصدار + audit trail
- مسار تدقيق لكل قرار 취

### 3. NLP عربي
- عالج الفصحى + المصري + الدرجات (فصل قواميس اللهجات)
- اختبر بأمثلة لهجية حقيقية

### 4. مطابقة عربية بمجزوءات قصيرة (قاعدة ذهبية)
- الكلمة المفتاحية يجب أن تكون **مجزأةً من** الكلمة التي يكتبها المستخدم، لا مساوية لها
- "مراجعة" لا تطابق "راجع"، و"ثغرة" لا تطابق "ثغرات"
- استخدم جذوراً من ٣-٤ حروف:
  - "راج" يلتقط راجع/مراجعة/تراجع
  - "ثغر" يلتقط ثغرة/ثغرات
- وأدرج صورتَي الهمزة: "امن" و"أمن" حرفان مختلفان (One of them will not match)
- تجنّب الجذور العامة ("خدم" يلتقط "مستخدم") — 너무 عامة
- اختبار: كل مجال/تخصص يجب أن يحمل مفردات عربية، ومهمة عربية يجب أن تصل للوكيل الصحيح

### 5. ملفات الميديا
- ملفات الميديا الكبيرة خارج git (LFS أو تخزين خارجي)
- لا مفاتيح API في الكود

---

## 🧩 أمثلة عملية

### مثال 1: معالجة صورة مع OpenCV ونقاط ثقة
```python
import cv2
import numpy as np
from typing import Dict, Any, List

class CVResult:
    def __init__(self, confidence: float, model_version: str, detections: List[Dict]):
        self.confidence = confidence
        self.model_version = model_version
        self.detections = detections
        self.audit_trail = []

def detect_objects(image_path: str, model_version: str = "yolov8n-v1.2") -> CVResult:
    image = cv2.imread(image_path)
    if image is None:
        raise ValueError(f"Cannot load image: {image_path}")
    
    # محاكاة كشف الكائنات
    detections = [
        {"label": "person", "confidence": 0.92, "bbox": [100, 100, 200, 300]},
        {"label": "car", "confidence": 0.85, "bbox": [300, 200, 450, 350]},
    ]
    
    avg_confidence = sum(d["confidence"] for d in detections) / len(detections) if detections else 0.0
    
    result = CVResult(
        confidence=avg_confidence,
        model_version=model_version,
        detections=detections,
    )
    result.audit_trail.append({
        "step": "object_detection",
        "model": model_version,
        "input": image_path,
        "output_count": len(detections),
    })
    
    return result
```

### مثال 2: مطابقة عربية بمجزوءات قصيرة
```python
import re
from typing import List, Set

class ArabicMatcher:
    def __init__(self):
        # جذور من ٣-٤ حروف لكل مجال
        self.roots = {
            "مراجعة": {"راج", "مراج"},
            "ثغرة": {"ثغر"},
            "خدمة": {"خدم", "خدمه"},
            "أمن": {"أمن", "امن"},  # صورتي الهمزة
        }
    
    def normalize_arabic(self, text: str) -> str:
        """تطبيع النص العربي."""
        text = re.sub(r'[أإآ]', 'ا', text)  # توحيد алеف
        text = re.sub(r'ى', 'ي', text)      # توحيد ياء
        text = re.sub(r'ؤ', 'و', text)      # توحيد واو
        text = re.sub(r'ئ', 'ي', text)      # توحيد ياء
        return text
    
    def match_root(self, keyword: str, user_input: str) -> bool:
        """التحقق من أن الكلمة المفتاحية مجزأة من المدخل."""
        keyword_norm = self.normalize_arabic(keyword)
        user_norm = self.normalize_arabic(user_input)
        
        # الكلمة يجب أن تكون مجزأة (substring) من المدخل، لا مساوية
        return keyword_norm in user_norm and keyword_norm != user_norm
    
    def find_matches(self, domain: str, user_input: str) -> List[str]:
        """البحث عن مطابقات في مجال معين."""
        if domain not in self.roots:
            return []
        
        matches = []
        for root in self.roots[domain]:
            if self.match_root(root, user_input):
                matches.append(root)
        return matches

# استخدام
matcher = ArabicMatcher()
print(matcher.find_matches("مراجعة", "أريد مراجعة الطلب"))  # ["راج"]
print(matcher.find_matches("أمن", "نظام آمن"))               # ["أمن", "امن"]
```

### مثال 3: وحدة تشخيص مع Audit Trail
```python
from datetime import datetime, timezone
import json

class DiagnosticUnit:
    def __init__(self, name: str, version: str):
        self.name = name
        self.version = version
        self.audit_log = []
    
    def analyze(self, data: Any) -> Dict[str, Any]:
        result = {
            "unit": self.name,
            "version": self.version,
            "timestamp": datetime.now(timezone.utc).isoformat(),
            "confidence": 0.85,
            "result": data,
            "audit_trail": self.audit_log.copy(),
        }
        
        self.audit_log.append({
            "action": "analyze",
            "timestamp": result["timestamp"],
            "input_type": type(data).__name__,
        })
        
        return result
```

---

## 🔌 دليل التكامل مع الوكلاء

```yaml
description: "Vision-NLP skill — Computer Vision + Arabic NLP"
mode: edit
permissions: [edit, shell, read]
```

---

## 🧪 testes

```python
# tests/test_vision_nlp_skill.py
import pytest

def test_arabic_root_matching():
    """التحقق من مطابقة الجذور العربية."""
    matcher = ArabicMatcher()
    assert matcher.match_root("راج", "مراجعة") == True
    assert matcher.match_root("مراجعة", "راجع") == False  # غير مجزأة
    assert matcher.match_root("ثغر", "ثغرات") == True

def test_hamza_variants():
    """التحقق من صورتي الهمزة."""
    matcher = ArabicMatcher()
    assert "أمن" != "امن"  # حرفان مختلفان
    assert matcher.normalize_arabic("أمن") == matcher.normalize_arabic("امن")

def test_confidence_scoring():
    """التحقق من نقاط الثقة."""
    result = CVResult(confidence=0.92, model_version="v1.2", detections=[])
    assert 0.0 <= result.confidence <= 1.0
    assert result.model_version == "v1.2"
```

---

## 📊 معيار الإنجاز

- [ ] OpenCV/MediaPipe مع توثيق FPS ودقة على عينات حقيقية
- [ ] كل نتيجة تحمل confidence + model_version + audit_trail
- [ ] NLP يدعم الفصحى + المصري + الدرجات
- [ ] مطابقة عربية بمجزوءات قصيرة (جذور ٣-٤ حروف)
- [ ] صوري الهمزة معتبرتين مختلفتين
- [ ] ملفات الميديا الكبيرة خارج git
- [ ] لا مفاتيح API في الكود

---

## 🔒 حقوق الاستخدام

مفتوحة المصدر تحت رخصة **MIT**.
