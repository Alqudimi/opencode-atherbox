<div dir="rtl">

# OpenCode Atherbox

[![CI](https://github.com/Alqudimi/opencode-atherbox/actions/workflows/ci.yml/badge.svg)](https://github.com/Alqudimi/opencode-atherbox/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/Alqudimi/opencode-atherbox/blob/main/LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/Alqudimi/opencode-atherbox?style=social)](https://github.com/Alqudimi/opencode-atherbox/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/Alqudimi/opencode-atherbox)](https://github.com/Alqudimi/opencode-atherbox/issues)

**مثبّت ومدير إزالة آمن لامتدادات OpenCode v2**

Safety-first installer and removal manager for OpenCode v2 extensions

> بناء وصيانة [Abdulaziz Mohammed Alqudimi](https://github.com/Alqudimi) — Alqudimi Technology · abodx1234freey@gmail.com

---

## جدول المحتويات

- [نظرة عامة](#نظرة-عامة)
- [الميزات الرئيسية](#الميزات-الرئيسية)
- [كيف يعمل](#كيف-يعمل)
- [البدء السريع](#البدء-السريع)
  - [المتطلبات](#المتطلبات)
  - [التثبيت](#التثبيت)
  - [الاستخدام](#الاستخدام)
- [بنية المشروع](#بنية-المشروع)
- [التوثيق](#التوثيق)
- [المساهمة](#المساهمة)
- [الأمان](#الأمان)
- [الترخيص](#الترخيص)
- [الدعم](#الدعم)

## نظرة عامة

Atherbox is a safety-first shell-based installer and removal manager for OpenCode v2 extensions — it never installs OpenCode itself, only manages extensions with rollback-safe lifecycle scripts, CI, and Pages docs.

**OpenCode Atherbox** أحد مشاريع مجموعة [Alqudimi](https://github.com/Alqudimi?tab=repositories) — ذكاء اصطناعي، معالجة لغة عربية، أدوات مطورين، وهندسة قائمة على الأدلة. هذا المستودع يخدم مجال **agent-infra** وهو من نوع **cli**.

**التقنيات المستخدمة:** Shell (Bash) · OpenCode v2

## الميزات الرئيسية

- تثبيت وإزالة نظيفة لامتدادات OpenCode v2
- سكربتات دورة حياة آمنة تدعم التراجع
- خط CI مع توثيق عبر GitHub Pages
- سير عمل إصدارات لحزم الامتدادات

## كيف يعمل

Extension lifecycle manager: install scripts stage changes, verify them, and only then commit; removal reverses steps in order. The project deliberately refuses to manage the OpenCode core itself.

## البدء السريع

### المتطلبات

- طرفية لينكس/ماك (bash)
- أدوات coreutils الأساسية

### التثبيت

```bash
git clone https://github.com/Alqudimi/opencode-atherbox.git
cd opencode-atherbox
chmod +x atherbox.sh
```

### الاستخدام

```bash
./atherbox.sh --help
```

## بنية المشروع

| المسار | الغرض |
|---|---|
| `athbox scripts` | Install/remove lifecycle scripts |
| `.github/workflows/` | CI, Pages, release pipelines |
| `docs/` | Documentation |

## التوثيق

| المستند | اللغة | الغرض |
|---|---|---|
| [README_AR.md](README_AR.md) | العربية | هذا الملف — الدليل العربي الشامل |
| [README.md](README.md) | English | Project overview in English |
| [docs/GUIDE_AR.md](docs/GUIDE_AR.md) | العربية | الدليل الكامل خطوة بخطوة |
| [docs/GUIDE.md](docs/GUIDE.md) | English | Complete step-by-step guide |
| [docs/FAQ.md](docs/FAQ.md) | عربي + English | الأسئلة الشائعة |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | عربي + English | حل المشاكل الشائعة |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | English | تصميم النظام |
| [docs/SETUP.md](docs/SETUP.md) | English | التهيئة التفصيلية |
| [CONTRIBUTING.md](CONTRIBUTING.md) | English | دليل المساهمة |
| [SECURITY.md](SECURITY.md) | English | سياسة الأمان |

## المساهمة

المساهمات مرحب بها! اقرأ [CONTRIBUTING.md](CONTRIBUTING.md) لمعرفة سير العمل والمعايير. نُقدّر بشكل خاص مساهمات التوثيق بالعربية والإنجليزية معاً.

1. اعمل Fork للمستودع
2. أنشئ فرعاً (`git checkout -b feature/amazing`)
3. ارفع تغييراتك (`git commit -m "إضافة: ميزة رائعة"`)
4. ادفع الفرع (`git push origin feature/amazing`)
5. افتح Pull Request

## الأمان

وجدت مشكلة أمنية؟ اقرأ [SECURITY.md](SECURITY.md) — أبلغ عنها بشكل خاص فقط، وليس عبر المشاكل العامة.

## الترخيص

مرخص بموجب **رخصة MIT** — راجع [LICENSE](LICENSE) للنص الكامل.

```
MIT License — Copyright (c) 2026 Abdulaziz Mohammed Alqudimi
```

## الدعم

- 📖 راجع [التوثيق](#التوثيق) و[الأسئلة الشائعة](docs/FAQ.md) أولاً
- 🐛 [افتح مشكلة](../../issues/new/choose) للأخطاء أو طلبات الميزات
- 📧 راسل المشرف: abodx1234freey@gmail.com
- ⭐ امنح المستودع نجمة إذا ساعدك

---

**[⬆ العودة للأعلى](#readme)**

صُنع بـ ❤️ بواسطة [Abdulaziz Mohammed Alqudimi](https://github.com/Alqudimi) · [Alqudimi Technology](https://github.com/Alqudimi)

</div>
