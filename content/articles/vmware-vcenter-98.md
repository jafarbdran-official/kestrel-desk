---
title: "ثغرة في VMware vCenter استُغلت منذ سبتمبر: تجاوز المصادقة بدرجة 9.8 ودون حل بديل"
date: "2026-11-29"
category: "أخبار تقنية"
slug: "vmware-vcenter-98"
summary: "كشفت «برودكوم» (Broadcom) عن ثغرة حرجة في خدمة الدليل داخل VMware vCenter، رمزها CVE-2026-123890 ودرجتها 9.8 من 10 على مقياس CVSS لتقييم خطورة الثغرات. وبحسب شركة «رابيد7» (Rapid7)، يستطيع مهاجم لديه وصول شبكي إلى الخادم تجاوز المصادقة والدخول بصلاحية المدير دون أي بيانات اعتماد. ولا يوجد حل بديل، فالمطلوب هو الترقيع."
cover: "/assets/covers/vmware-vcenter-98.webp"
tags: ["أخبار تقنية"]
title_en: "VMware vCenter flaw exploited since September: a 9.8 authentication bypass with no workaround"
summary_en: "Broadcom disclosed a critical flaw in the directory service of VMware vCenter, tracked as CVE-2026-123890 and rated 9.8 out of 10 on the CVSS severity scale. According to Rapid7, an attacker with network access to the server can bypass authentication and gain administrator access without any credentials. There is no workaround, so patching is required."
source_url: ""
featured: false
---
### استُغلت قبل الإصلاح بشهرين

بحسب تقرير موقع «سايبر ديلي» (Cyber Daily)، أبلغت «مانديانت» (Mandiant) و«غوغل ثريت إنتليجنس» (Google Threat Intelligence) عن استغلال الثغرة منذ سبتمبر 2026 على يد جهة مرتبطة بالصين تُعرف باسم ARMORY CASTLE وتُتابَع أيضاً باسم UNC5221، أي قبل نحو شهرين من صدور الإصلاح في 19 نوفمبر. واستخدمت الجهة برمجية خبيثة تُسمى BONESAW لتسهيل الاستغلال عن بُعد. وأضافت وكالة الأمن السيبراني الأمريكية CISA الثغرة إلى كتالوج الثغرات المستغلة في 20 نوفمبر، وهو الكتالوج الذي يلزم الجهات الحكومية الأمريكية بترقيع ما فيه ضمن مهلة محددة لأنه يثبت أن الاستغلال واقع فعلاً.

### النسخ المصابة والمصححة

تغطي نشرة Broadcom VMSA-2026-0009 خمس ثغرات في vCenter وVMware Tools وSDDC Manager. والنسخ المصححة هي 8.0 U3m و9.0.2.0200 و9.1.1.0200، أما عملاء النسخة 7.0 فعليهم التواصل مع الدعم. ولم يُعلن عدد المنشآت المتضررة.

وجهة نظري: خطورة هذه الثغرة أنها لا تقف عند خادم واحد، فمن يملك vCenter بصلاحية المدير يملك الأجهزة الافتراضية كلها خلفه. واستغلالها قبل الإعلان بشهرين يعني أن الترقيع اليوم لا يكفي: على المؤسسات أن تفترض احتمال الاختراق السابق وتفحص السجلات وتغيّر بيانات الاعتماد. وأهم خطوة أخرى ألا تكون واجهة الإدارة مكشوفة على الإنترنت أصلاً.
