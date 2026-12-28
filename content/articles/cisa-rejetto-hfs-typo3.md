---
title: "CISA تضيف ثغرة Rejetto HFS الحرجة وثغرة TYPO3 إلى قائمة الثغرات المستغلة فعلياً"
date: "2026-12-01"
category: "أخبار تقنية"
slug: "cisa-rejetto-hfs-typo3"
summary: "أضافت وكالة الأمن السيبراني الأمريكية CISA يوم 30 نوفمبر 2026 ثغرتين إلى كتالوج الثغرات المستغلة فعلياً: الأولى في خادم الملفات Rejetto HFS برقم CVE-2026-61500، والثانية في نظام إدارة المحتوى TYPO3 برقم CVE-2026-125160. والإضافة تعني أن الوكالة لديها دليل على استغلال الثغرتين فعلاً."
cover: "/assets/covers/cisa-rejetto-hfs-typo3.webp"
tags: ["أخبار تقنية"]
title_en: "CISA adds critical Rejetto HFS flaw and a TYPO3 flaw to its exploited vulnerabilities list"
summary_en: "On 30 November 2026, the US cybersecurity agency CISA added two flaws to its Known Exploited Vulnerabilities catalog: CVE-2026-61500 in the Rejetto HTTP File Server (HFS), and CVE-2026-125160 in the TYPO3 content management system. The listing means CISA has evidence the flaws are exploited in the wild."
source_url: ""
featured: false
---
### ثغرة Rejetto HFS

بحسب الوصف المنشور، الثغرة مصنفة 9.3 على مقياس CVSS v4، وتنبع من استخدام مولّد أرقام عشوائية ضعيف. يستطيع مهاجم بلا مصادقة، عن بعد، استنتاج مفتاح توقيع ملف تعريف الارتباط الخاص بالجلسة من قيم يمكن توقعها في ردود تسجيل الدخول، ثم تزوير جلسة مدير وتنفيذ شيفرات عبر خاصية server_code. والإصلاح صدر في يوليو 2026. وتقول The Hacker News إن شركة VulnCheck رصدت محاولات استغلال قبل نحو شهرين لأغراض استطلاع محدودة، وإن شركة GreyNoise كشفت الأسبوع الماضي عن حملة استخدم فيها مهاجم خادم HFS مخترقاً كمحطة وسيطة لاستهداف خوادم Check Point Security Management.

### ثغرة TYPO3

هذه ثغرة متوسطة (6.3) تكشف في رسائل الخطأ مسارات التخزين لملفات الرفع وعنوان الملفات التي يرفعها المهاجم، وقد تتيح هجمات XSS في بعض الإعدادات. وكان TYPO3 قد أقرّ في 17 نوفمبر بأنها مستغلة، دون تفاصيل عن طبيعة الهجمات. الإصدارات المصححة: 10.4.63 ELTS و11.5.57 ELTS و12.4.52 ELTS و13.4.40 LTS و14.3.12 LTS. وتنصح TYPO3 بسياسة Content-Security-Policy مشددة على مجلد الرفع، وهي مطبقة افتراضياً على Apache عبر ملف fileadmin/.htaccess ويجب ضبطها يدوياً على nginx.

### المهلة

على الجهات الفيدرالية المدنية الأمريكية إصلاح ثغرة HFS قبل 3 ديسمبر 2026 وثغرة TYPO3 قبل 14 ديسمبر 2026، وتشجع CISA الجميع على إعطاء أولوية للثغرات الموجودة في الكتالوج.

وجهة نظري: ثغرة HFS مصححة منذ يوليو، ومع ذلك دخلت الكتالوج الآن، وهذا ما يحدث دائماً: المهاجم يبحث عن الخادم الذي لم يُحدَّث. إن كنت تشغّل HFS فحدّثه اليوم وافحص الجلسات والإعدادات، ولا تتركه مكشوفاً على الإنترنت دون حاجة. ومن يشغّل TYPO3 فليطبق الإصدار المصحح وسياسة CSP على مجلد الرفع.

الصورة: لقطة من صفحة تنبيه CISA. التفاصيل الفنية منقولة من تغطية The Hacker News بتاريخ 1 ديسمبر 2026: https://thehackernews.com/2026/12/hackers-exploit-rejetto-hfs-to-target.html
