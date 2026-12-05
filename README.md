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
---

## 🚀 Usage / طريقة الاستخدام

```bash
sudo python3 arp_spoofer.py -t <TARGET_IP> -r <GATEWAY_IP> [-i INTERFACE] [-d DELAY]


Options / الخيارات
Flag                                                           Description (EN)                                                      الوصف (AR)

t, -- target-                                                 Victim IP address                                                     عنوان IP الضحية

r, -- router-                                                 Gateway/Router IP                                                      عنوان IP للبوابة

i, -- interface-                                          Network interface (e.g. eth0)                                                واجهة الشبكة

d, -- delay-                                            Delay between packets (default 2s)                                           التأخير بين الحزم
Example / مثال
# 1. Enable IP forwarding (Crucial for MITM)
sudo sysctl -w net.ipv4.ip_forward=1

# 2. Run the attack
sudo python3 arp_spoofer.py -t 192.168.149.150 -r 192.168.149.2 -i eth0
🛑 When you press Ctrl+C, the tool will automatically send 10 legitimate ARP replies to the victim and gateway to restore the original network state. Please wait 15 seconds for the restoration to complete.

🧪 Lab Setup / إعداد المختبر
English:

Set up 3 VMs: Attacker (Kali), Victim (Windows), Router.

Enable IP forwarding on the attacker.

Run the tool. Victim traffic will pass through the attacker.

Stop with Ctrl+C — the tool will restore ARP tables automatically.

العربية:

جهّز 3 أجهزة: المهاجم (كالي)، الضحية (ويندوز)، والراوتر.

فعّل IP Forwarding على المهاجم.

شغّل الأداة، وسيمر ترافيك الضحية عبر المهاجم.

أوقف الأداة بـ Ctrl+C — ستقوم الأداة باستعادة جداول ARP تلقائياً.

📜 License / الترخيص
MIT License — see LICENSE.

⭐ Contributing / المساهمة
Pull requests and issues are welcome!
طلبات السحب والمشاكل مرحّب بها!

*(ملاحظة: إذا كنت لسا ما حطيت قسم الـ Overview والمميزات فوقهم، خبرني وبعطيك إياهم كمان بجزء واحد).*
