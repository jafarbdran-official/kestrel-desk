---
title: "سلسلة ثغرات في GeoServer يستغلها مهاجمون وCISA تضيفها إلى قائمة الثغرات المستغلة"
date: "2026-11-30"
category: "أخبار تقنية"
slug: "geoserver-cisa"
summary: "أضافت وكالة الأمن السيبراني الأمريكية CISA في 27 نوفمبر ثغرتين في GeoServer، هما CVE-2026-120705 (حقن XML) وCVE-2026-129243 (تجاوز التفويض)، إلى كتالوج الثغرات المستغلة فعلياً، وهو الكتالوج الذي لا تُدرج فيه الوكالة إلا ثغرة أكّدت أن مهاجمين يستخدمونها واقعياً. وبحسب تحليلات منشورة، بدأ المهاجمون بفحص الخوادم بعد يوم واحد تقريباً من نشر التنبيهات."
cover: "/assets/covers/geoserver-cisa.webp"
tags: ["أخبار تقنية"]
title_en: "GeoServer flaw chain exploited by attackers as CISA adds it to its exploited vulnerabilities list"
summary_en: "On November 27, the US cybersecurity agency CISA added two GeoServer flaws, CVE-2026-120705 (XML injection) and CVE-2026-129243 (incorrect authorization), to its Known Exploited Vulnerabilities catalog, the catalog CISA only lists a flaw in once it confirms attackers are using it in the real world. According to published analyses, attackers began probing servers within about a day of the advisories."
source_url: ""
featured: false
---
### ثغرتان «عاليتان» تصنعان سلسلة حرجة

كل ثغرة وحدها مصنفة عالية الخطورة لا حرجة، لكنها تُستخدم ضمن سلسلة من عدة ثغرات تنتهي بتزوير جلسة مدير وتنفيذ شيفرات على الخادم دون مصادقة مسبقة، أي أن المهاجم يربط أبواباً صغيرة بعضها ببعض حتى يصل إلى سيطرة كاملة. وتأتي هذه السلسلة من تحديث أمني شمل أكثر من اثنتي عشرة مشكلة. ويُستخدم GeoServer لنشر الخرائط والبيانات الجغرافية، وكثيراً ما يكون مكشوفاً على الإنترنت لأنه مصمم لخدمة الخرائط للجمهور، ما يجعله هدفاً سهل المنال.

### الترقيع ليس نهاية المطاف

الإصدارات المصححة هي 2.27.7 و2.28.6 و3.0.2. وينصح الخبراء بعد الترقية بتغيير كلمات المرور وتوليد مفتاح توقيع جديد لخاصية التذكّر وتدوير بيانات الاعتماد المخزنة، لأن ما قُرئ سابقاً عبر الثغرة يبقى مكشوفاً.

وجهة نظري: الثغرات المتوسطة والعالية قد تصبح خطيرة جداً عند ربطها ببعضها، ولا يكفي التحديث وحده إن كان المهاجم قد سبقك. حدّث GeoServer اليوم، وأبعد واجهة الإدارة عن الإنترنت، ثم بدّل كل كلمات المرور والمفاتيح وراجع السجلات بحثاً عن دخول مشبوه.
