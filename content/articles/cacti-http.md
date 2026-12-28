---
title: "ثغرة صفر في Cacti تتيح تنفيذ أوامر عن بُعد بأربعة طلبات HTTP فقط ودون تسجيل دخول"
date: "2026-11-27"
category: "أخبار تقنية"
slug: "cacti-http"
summary: "كشف باحث يستخدم الاسم المستعار ek0ms savi0r عن ثغرة صفر في Cacti، الأداة مفتوحة المصدر لمراقبة الشبكات، تتيح تنفيذ أوامر عن بُعد دون تسجيل دخول. وتنفيذ الأوامر عن بُعد يعني قدرة المهاجم على تشغيل أي أمر على الخادم كأنه جالس أمامه. وتُعرف الثغرة باسم 4HTTP2SHELL و4HTTP2ROOT، ولم يُخصَّص لها رقم CVE بعد، وقد نُشر مثال استغلال عملي لها، ما يعني أن أي مهاجم يستطيع تقليدها فوراً."
cover: "/assets/covers/cacti-http.webp"
tags: ["أخبار تقنية"]
title_en: "Cacti zero-day gives remote code execution in just four HTTP requests, no login needed"
summary_en: "A researcher using the alias ek0ms savi0r disclosed a zero-day in Cacti, the open-source network monitoring tool, that allows remote code execution without logging in. Remote code execution means the attacker can run any command on the server as if sitting in front of it. The flaw is tracked as 4HTTP2SHELL and 4HTTP2ROOT, has no CVE yet, and a working proof-of-concept exploit is public, which means any attacker can c"
source_url: ""
featured: false
---
### كيف تعمل الثغرة

تصيب الثغرة الإصدار 1.2.31، وهو الأحدث، عندما يكون حساب الضيف مفعّلاً. يكفي أربعة طلبات HTTP على واجهة الضيف الافتراضية: أولاً تُكتب قيمة غير رقمية في إعداد يتحكم بعدد الرسوم المعروضة، ولأن Cacti لا تتحقق من كونها رقماً تتحول إلى حقن SQL من المرتبة الثانية، أي حقن لا ينفذ فوراً بل يُخزَّن ويُفعَّل لاحقاً حين تقرأه الأداة. ثم يُعدَّل سجل في جدول المُجمِّع (poller)، وهو المكوّن الذي يجمع بيانات المراقبة دورياً، وفي الخطوة الأخيرة تقرأ الأداة هذا السجل وتمرره إلى دالة popen في PHP دون أي تنقية، فيُنفَّذ الأمر.

### لماذا الخطر أكبر من خادم واحد

تحذّر شركة «ووتش تاور» (watchTowr) من أن Cacti تحتفظ عادةً ببيانات اتصال الراوترات والمحوّلات والخوادم، فاختراقها يعطي المهاجم موطئ قدم يتجاوز خادم المراقبة نفسه، وقد يتيح إسكات التنبيهات بتعديل جدول المُجمِّع، فيعمل المهاجم داخل الشبكة والمراقبة نائمة. وحتى الآن، تنصح الجهات المعنية بتعطيل حساب الضيف وحصر الوصول إلى واجهة الويب ومراجعة أوامر المُجمِّع بحثاً عن قيم غريبة.

وجهة نظري: أدوات المراقبة تُهمَل أمنياً لأنها تُعتبر داخلية، لكنها تملك مفاتيح الشبكة. عطّلوا حساب الضيف اليوم، وضعوا Cacti خلف VPN أو قائمة عناوين مسموحة، وافحصوا جدول poller_item بحثاً عن أوامر لا تعرفونها، وراقبوا صدور التصحيح الرسمي.
