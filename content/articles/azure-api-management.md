---
title: "ثغرة في Azure API Management سُرّقت عبرها مفاتيح عملاء مايكروسوفت.. والنرويج تربطها بهجمات على شركات طاقة"
date: "2026-11-25"
category: "أخبار تقنية"
slug: "azure-api-management"
summary: "حذّرت مايكروسوفت عملاءها من أن ثغرة أمنية في الطبقات الكلاسيكية من خدمة Azure API Management (APIM Classic) استُغلت فعلياً لسرقة مفاتيح وأسرار واجهات برمجية مخزنة لدى العملاء، في حين ربطت السلطات النرويجية الثغرة بهجمات سيبرانية استهدفت شركات طاقة في البلاد."
cover: "/assets/covers/azure-api-management.webp"
tags: ["أخبار تقنية"]
title_en: "Azure API Management flaw exploited to steal Microsoft customers' API keys; Norway links it to energy sector attacks"
summary_en: "Microsoft has warned customers that a security vulnerability in the Classic tiers of Azure API Management (APIM Classic) was actively exploited to steal stored API keys and secrets, while Norwegian authorities have linked the flaw to cyberattacks against energy companies in the country."
source_url: ""
featured: false
---
ووفق بلاغ أمني أرسلته الشركة إلى العملاء، رُصدت الثغرة في 18 نوفمبر/تشرين الثاني ونُشر إجراء التخفيف في اليوم التالي، غير أن التحقيق خلص إلى أن «جهة غير مصرح لها» كان بإمكانها الوصول إلى الأسرار المخزنة في نسخ APIM Classic قبل اكتشاف المشكلة. وتشمل البيانات المعرضة للخطر الأسرار المخزنة في Named Values، وأسرار العملاء المرتبطة بموفري الهوية وOpenID Connect، ومفاتيح الاشتراكات، والرموز المستخدمة لاستدعاء واجهات الإدارة المباشرة، وهي بيانات قد تفتح الطريق إلى تطبيقات وأنظمة خلفية أوسع.

وأوضحت مايكروسوفت أن الثغرة أصابت طبقات Developer وBasic وStandard وPremium من APIM Classic عند عدم ضبطها وفق أفضل الممارسات، فيما لم تتأثر طبقة Consumption ولا طبقات APIM v2. وشددت على أن إغلاق مسار الوصول لا يلغي تلقائياً بيانات الاعتماد التي ربما سُرقت قبل الإصلاح، مطالبة العملاء بتدوير المفاتيح فوراً ومراجعة السجلات.

من جانبها، قالت الهيئة الوطنية النرويجية للأمن (NSM) إن جهة مجهولة استهدفت رموز الوصول والأسرار المخزنة في الخدمة، وإن قطاع الطاقة النرويجي كان أول من اكتشف الثغرة، مع تأثر جهات في دول وقطاعات أخرى. وكانت شركة Equinor قد أعلنت في 17 نوفمبر تعرضها لهجوم سيبراني.

الخلاصة التي أراها: الأسرار المخزنة في خدمات الوساطة السحابية هدف استراتيجي، لأن سرقتها تفتح كل الأبواب دفعة واحدة. القاعدة الذهبية: دوّر مفاتيحك دورياً ولا تنتظر بلاغاً، وقلّص صلاحيات كل مفتاح إلى أضيق حد ممكن.
