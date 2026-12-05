# 🛡️ ARP Spoofer Tool

> ⚠️ **DISCLAIMER / تنبيه**
> This tool is for **educational and ethical penetration testing only**. 
> Using it on networks you do not own or have written permission to test is **illegal**.
>
> هذه الأداة مخصصة **للتعليم واختبار الاختراق الأخلاقي فقط**. 
> استخدامها على شبكات لا تملكها أو لا تملك إذناً كتابياً باختبارها هو **غير قانوني**.

---

## 📖 Overview / نظرة عامة

**English:**  
A Python-based ARP Spoofing tool built with [Scapy](https://scapy.net/). Performs ARP poisoning between a target and a gateway for Man-in-the-Middle (MITM) lab scenarios. Includes robust ARP table restoration on exit.

**العربية:**  
أداة ARP Spoofing بلغة Python مبنية على مكتبة Scapy. تنفذ هجوم ARP Poisoning بين جهاز الضحية والبوابة (Gateway) لسيناريوهات MITM في بيئة مختبرية. تتميز بقدرتها على استعادة جدول ARP للضحية تلقائياً عند الإيقاف.

---

## ✨ Features / المميزات

- ✅ **Clean Output** (No Scapy warnings) / مخرجات نظيفة بدون تحذيرات
- ✅ **Robust ARP Restore** — Uses `Ether` + `ARP Reply` with correct MAC to force victim's cache update / استعادة قوية لجدول الضحية
- ✅ **Auto MAC Resolution** / استخراج عناوين MAC تلقائياً
- ✅ **Interface Selection** (`-i`) / اختيار واجهة الشبكة
- ✅ **Adjustable Delay** (`-d`) / ضبط التأخير بين الحزم
- ✅ **Bilingual Docs** / توثيق بالعربي والإنجليزي

---

## 🧰 Requirements / المتطلبات

- Python 3.7+
- [Scapy](https://scapy.net/)
- Linux (or Windows with Npcap)
- **Root/sudo** privileges / صلاحيات الجذر

Install dependencies:
```bash
pip install -r requirements.txt
