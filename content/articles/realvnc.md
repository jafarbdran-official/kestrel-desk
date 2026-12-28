---
title: "ثغرة حرجة في RealVNC تتيح تنفيذ أوامر عن بعد قبل تسجيل الدخول وتستدعي تحديثاً عاجلاً"
date: "2026-11-30"
category: "أخبار تقنية"
slug: "realvnc"
summary: "أصدرت شركة RealVNC تحديثات أمنية لسد ثغرة حرجة في إدارة الذاكرة تؤثر على الاتصالات المعتمدة على بروتوكول UDP، وصنّفتها بدرجة 9.8 على مقياس CVSS ورقمها CVE-2026-137738. وبحسب نشرة الشركة الرسمية، قد يستغل المهاجم الثغرة لتنفيذ أوامر عن بعد أو لإيقاف البرنامج، وذلك قبل المصادقة، وقد يصل التنفيذ إلى صلاحيات الجذر على بعض المنصات."
cover: "/assets/covers/realvnc.webp"
tags: ["أخبار تقنية"]
title_en: "Critical RealVNC flaw allows pre-authentication remote code execution, urgent update advised"
summary_en: "RealVNC has released security updates for a critical memory-safety flaw in UDP-based connections, rated 9.8 on the CVSS scale and tracked as CVE-2026-137738. According to the company's official advisory, an attacker could exploit it to execute code remotely or crash the software before authentication, and on some platforms the code could run as root."
source_url: ""
featured: false
---
تشمل الثغرة تطبيقات سطح المكتب والجوال: RealVNC Viewer من 8.4.0 إلى 8.6.1، وServer من 6.4.0 إلى 7.19.0، وClassic Viewer من 6.4.0 إلى 7.18.2، إضافة إلى تطبيقات iOS وAndroid. وتتأثر الاتصالات المستضافة سحابياً والاتصالات المباشرة المضبوطة يدوياً، بينما لا تتعرض اتصالات TCP فقط. وتتوفر الإصدارات المصححة، ومنها Viewer 8.6.2 وServer 7.19.1. وتقول الشركة إنها لا تعلم بوجود استغلال فعلي للثغرة وقت النشر.

وجهة نظري: أدوات الوصول عن بعد هدف مفضل للمهاجمين لأن ثغرة واحدة قبل المصادقة تعني باباً مفتوحاً على الجهاز. حدّث كل نسخ RealVNC اليوم، ولا تترك أي خادم VNC مكشوفاً على الإنترنت، وضع الوصول خلف VPN أو جدار حماية، وتحقق من إصدار تطبيق الجوال أيضاً.
