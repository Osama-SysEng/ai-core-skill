# ai-core-skill

AI Core Skill — وكلاء الذكاء الاصطناعي core: RAG، رؤية حاسوبية، NLP بالعربية، استنتاج محلي، تشغيل نظام مستقل

## 📚 المهارات المضمنة في هذا المستودع

- **ai-agents-rag**: Prompt + Tool-calling + RAG + Multi-agent orchestration
- **vision-nlp**: Computer Vision + Arabic dialects NLP
- **local-inference**: llama.cpp + GGUF local inference
- **os-runtime**: Local llama-server + GGUF + OpenAI-compatible AI runtime

## 🚀 كيفية استخدام المهارات في أي وكيل ذكاء اصطناعي

### OpenCode
أنشئ ملف في `C:\Users\ce\.config\opencode\agents\<اسم-المهارة>.md`:

```yaml
description: "<وصف المهارة>"
mode: edit
permissions: [edit, shell, read]
```

واحفظ محتوى ملف `SKILL.md` الخاص بكل مهارة كم-div system prompt للوكيل.

### Claude Code
أضف إلى `.claude/skills/<اسم-المهارة>/SKILL.md`

### Cline
أضف تعليمات إلى `.clinerules` في جذر المشروع مع Custom Instructions في الواجهة.

### Hermes-agent
المهارة = مجلد `skills/<اسم-المهارة>/SKILL.md` (عنوان + متى تُستخدم + خطوات).

## 📁 هيكل المستودد

```
ai-core-skill/
├── README.md                 — هذا الملف
├── LICENSE                   — رخصة MIT
├── INDEX.md                  — فهرس مفصل لكل مهارة
├── <skill-1>/
│   └── SKILL.md              — محتوى المهارة الأولى
├── <skill-2>/
│   └── SKILL.md              — محتوى المهارة الثانية
└── ...
```

## 🔒 حقوق الاستخدام

مفتوحة المصدر تحت رخصة **MIT** — متاحة لجميع المطورين ووكلاء الذكاء الاصطناعي.

## 🌐 جزء من مكتبة المهارات الفائقة

هذه المجموعة هي واحدة من 8 مجموعات في مكتبة المهارات الفائقة (Super Skills Library) على حساب GitHub: https://github.com/Osama-SysEng

المجموعات الأخرى:
- ai-core-skill
- backend-data-skill
- devops-infra-skill
- security-quality-skill
- fullstack-skill
- iot-media-skill
- methodology-skill
- operations-skill
