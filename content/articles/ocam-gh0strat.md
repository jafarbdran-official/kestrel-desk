---
title: "نسخة مزيفة من برنامج oCam تثبّت التطبيق الحقيقي وتزرع معه برمجية التجسس Gh0stRAT"
date: "2026-11-29"
category: "أخبار تقنية"
slug: "ocam-gh0strat"
summary: "كشف فريق WatchGuard Red Cell عن حملة تنتشر فيها برمجية التجسس Gh0stRAT داخل نسخة مزيفة من برنامج تسجيل الشاشة oCam، ويربطها الباحثون بمجموعة Silver Fox دون أن يثبتوا هوية من نفّذ هذه الحالة تحديداً. وبحسب التقارير، بحث مستخدم في منتصف سبتمبر عن oCam في غوغل وفتح بوابة تنزيل من طرف ثالث، فجاء الملف من خادم مختلف على Cloudflare Workers بحجم نحو 114 ميغابايت، رغم أن الرابط ينتهي باسم ملف مضغوط."
cover: "/assets/covers/ocam-gh0strat.webp"
tags: ["أخبار تقنية"]
title_en: "Fake oCam download installs the real app and plants Gh0stRAT spyware alongside it"
summary_en: "WatchGuard Red Cell uncovered a campaign spreading the Gh0stRAT spyware inside a fake copy of the oCam screen recorder. Researchers link it to the Silver Fox group but do not prove who operated this particular case. According to the reports, a user searched Google for oCam in mid-September and opened a third-party download portal, and the file came from a separate Cloudflare Workers host, about 114 MB, even though th"
source_url: ""
featured: false
---
المثبّت ثبّت تطبيق oCam الأصلي فعلاً، فلا يلاحظ المستخدم شيئاً، ثم شغّل مثبّتاً ثانياً يفحص وجود برامج حماية صينية معروفة ويسقط حزمة ملفات مناسبة لها، ويحمّل الحمولة في الذاكرة دون كتابتها على القرص. وتستطيع البرمجية تسجيل ضغطات المفاتيح والتقاط الشاشة والوصول إلى الكاميرا والميكروفون وتنفيذ أوامر الصدفة. ثم شغّل المثبّت أمر PowerShell يعطّل حماية المجلدات ويضيف استثناءات واسعة في Microsoft Defender. وفي هذه الحالة أوقف نظام كشف الأجهزة العدوى بعد نحو 90 ثانية. وتشير WatchGuard إلى أن المجموعة نشطة منذ 2019 وسبق أن استخدمت تقنية تسميم نتائج البحث لنشر مثبّتات مفخخة لعشرين تطبيقاً شهيراً على الأقل.

وجهة نظري: أن يعمل البرنامج بعد تثبيته لا يعني أنه سليم، وهذا هو جوهر الخدعة. لا تنزّل البرامج من بوابات الطرف الثالث التي تظهر في البحث، وادخل إلى موقع المطوّر مباشرة، وراجع قائمة الاستثناءات في Defender بين حين وآخر، فأي مجلد مستثنى لا تعرف سببه علامة خطر.
