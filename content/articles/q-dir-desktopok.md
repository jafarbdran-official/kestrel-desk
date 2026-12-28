---
title: "موقع Q-Dir وDesktopOK الرسمي وزّع نسخاً مفخخة ببرمجية تحكم عن بُعد"
date: "2026-11-29"
category: "أخبار تقنية"
slug: "q-dir-desktopok"
summary: "أكد باحثو مركز استخبارات الأمن في AhnLab (ASEC) أن مثبّتات أداتين معروفتين لنظام ويندوز، هما Q-Dir وDesktopOK، جرى العبث بها على موقع SoftwareOK الرسمي، فصارت تثبّت برمجية تحكم عن بُعد مكتوبة بلغة Python. وبحسب BleepingComputer، حملت النسخ المفخخة توقيعاً رقمياً صادراً باسم المطوّر الأصلي، وطالت التنزيلات الجديدة وتحديثات النسخ المثبّتة سابقاً."
cover: "/assets/covers/q-dir-desktopok.webp"
tags: ["أخبار تقنية"]
title_en: "Official Q-Dir and DesktopOK site distributed installers trojanized with a remote access tool"
summary_en: "Researchers at AhnLab's Security Intelligence Center (ASEC) confirmed that installers for two well-known Windows utilities, Q-Dir and DesktopOK, were tampered with on the official SoftwareOK site and now install a Python-based remote access tool. According to BleepingComputer, the trojanized versions carry a digital signature issued to the original developer, and affected both new downloads and updates of existing in"
source_url: ""
featured: false
---
وبحسب The Hacker News، النسخ المؤكد تفخيخها هي Q-Dir بالإصدارات 12.83.0.0 و12.84.0.0 و12.85.0.0، وDesktopOK بالإصدارين 12.82.0.0 و12.85.0.0. يشغّل المثبّت البرنامج الأصلي لتخفيف الشك، ويحمّل في الوقت نفسه حزمة من خادم خارجي، ثم يفك ضغطها بأداة 7-Zip الشرعية ويشغّل البرمجية، وتثبّت نفسها بمهمة مجدولة تنتحل اسم Microsoft Edge. وتستطيع البرمجية تنفيذ أوامر الصدفة وشيفرات Python ونقل الملفات والتقاط صور للشاشة وجمع بيانات الجهاز. ولم يُعرف كيف استُبدلت الملفات على الموقع، ولم يُنشر عدد الأجهزة المصابة. وتنصح AhnLab من ثبّت أو حدّث إحدى الأداتين مؤخراً بمعاملة جهازه كمخترق، ونشرت قيم SHA-256 للتمييز بين الملفات السليمة والمفخخة.

وجهة نظري: التوقيع الرقمي هنا لا يثبت سلامة الملف، لأن المهاجم وصل إلى مصدر التوزيع نفسه. وأخطر ما في الحادثة أن التحديث التلقائي الموثوق صار قناة الإصابة. إن استخدمت الأداتين فتحقق من الإصدار وقيمة SHA-256، وابحث عن مهمة مجدولة باسم يشبه Edge لكنها تشغّل Python، وإن وجدتها فاعزل الجهاز وغيّر كلمات المرور من جهاز نظيف.
