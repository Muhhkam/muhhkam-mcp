<div dir="rtl">

# خادم MCP لنظام مُحكَم (Muhhkam)

مُحكَم نظام محاسبي سحابي متكامل بواجهة عربية. يربط خادم MCP الخاص به ChatGPT وClaude وغيرهما من أدوات MCP بحسابك في مُحكَم: اسأل عن أرقامك، وابحث عن مستنداتك، وجهّز مسوداتك من المحادثة، بصلاحيات حسابك.

[English](README.md) · [muhhkam.com/mcp](https://muhhkam.com/mcp)

يضم هذا المستودع التوثيق فقط، والخادم يعمل على `app.muhhkam.com`.

## الخادم

| | |
| --- | --- |
| رابط الخادم | `https://app.muhhkam.com/api/mcp` |
| طريقة الاتصال | Streamable HTTP |
| تسجيل الدخول | OAuth بحسابك في مُحكَم |
| الباقة | خدمة MCP متاحة في الباقة الشاملة فقط: 99 ريالًا شهريًا أو 990 ريالًا سنويًا، والأسعار لا تشمل ضريبة القيمة المضافة. |
| الاسم في سجل MCP | `com.muhhkam/accounting` |

تحتاج إلى اشتراك الباقة الشاملة في مُحكَم وصلاحيات مناسبة. شاشات مُحكَم نفسها، ومنها تسجيل الدخول والموافقة على الربط، باللغة العربية.

## الربط

### ChatGPT (خادم MCP مخصص)

1. **أضف خادمًا مخصصًا.** من إعدادات التطبيقات أو الإضافات، اختر إضافة خادم MCP مخصص.
2. **أدخل بيانات الاتصال.** اكتب الاسم «مُحكَم»، وألصق رابط الخادم في Server URL، واختر OAuth.
3. **سجّل الدخول ووافق.** أكمل إضافة الاتصال، ثم سجّل الدخول إلى مُحكَم ووافق على الربط.

### Claude (موصل مخصص)

1. **افتح إعدادات الموصلات.** من الإعدادات، افتح الموصلات، ثم اختر إضافة موصل مخصص.
2. **أضف مُحكَم.** اكتب الاسم «مُحكَم»، وألصق رابط الخادم في حقل عنوان الاتصال.
3. **أكمل الربط بحسابك.** اختر الاتصال، ثم سجّل الدخول إلى مُحكَم ووافق على الربط.

### وكلاء MCP آخرون

يمكن ربط مُحكَم بأي وكيل يدعم خوادم MCP البعيدة وتسجيل الدخول عبر OAuth، مثل Gemini وAntigravity وCursor وGitHub Copilot وWindsurf. أضف رابط الخادم أعلاه كخادم بعيد (HTTP)، ثم سجّل الدخول إلى مُحكَم ووافق على الربط. تختلف خطوات الإضافة من أداة إلى أخرى، والخطوات الموضحة أعلاه خاصة بـ ChatGPT وClaude.

قد تختلف أسماء القوائم حسب إصدار الأداة وخطتك. إذا كان حسابك مرتبطًا بأكثر من منشأة، حدّد المنشأة قبل أول طلب.

## ماذا يمكنك أن تفعل

| المهمة | ما تشمله | جرّب |
| --- | --- | --- |
| صورة أوضح لأرقامك | ملخص مالي ومقارنة بين الفترات، كشوف حسابات العملاء والموردين، وتقارير الدخل والمركز المالي وأعمار الديون. | «لخّص المبيعات والمصروفات والنقدية المتاحة لهذا الشهر.» |
| تفاصيل المستند، في متناولك | ابحث عن الفواتير والمستندات، راجع البنود والمبالغ المستحقة، واطلب نسخة PDF للمستندات المدعومة بقالب منشأتك. | «اعرض الفواتير المتأخرة وتواريخ استحقاقها.» |
| من طلب واضح إلى مسودة | جهّز مسودة فاتورة مبيعات أو مشتريات أو عرض سعر أو سند قبض. راجع البنود والإجماليات قبل طلب الاعتماد. | «جهّز مسودة عرض سعر لهذا العميل، واعرضها عليّ.» |
| بيانات تكمل سياق عملك | ابحث عن العملاء والموردين والأصناف والحسابات. أضف بيانات عميل أو مورد أو حدّثها، وأضف حسابًا بحسب طلبك وصلاحياتك. | «اعرض كشف حساب هذا العميل من بداية الشهر.» |

## الاعتماد قرارك

تبدأ المستندات كمسودات. تمرّ بمعاينة واضحة، ثم موافقتك الصريحة قبل اعتمادها في حساباتك.

1. **ابدأ بالمسودة.** حدّد العميل أو المورد والبنود المطلوبة. تُجهّز المسودة داخل مُحكَم.
2. **شاهد التفاصيل أولًا.** راجع المستند كما حُفظ، مع البنود والإجماليات وآثار الاعتماد.
3. **أكّد قرارك.** يُعتمد المستند بعد موافقتك الصريحة في المحادثة. وتغيير المسودة يستلزم معاينة جديدة.

كل طلب يعمل بحسابك وعضويتك في المنشأة وصلاحياتك واشتراكك في مُحكَم.

## الأدوات

كما يعرضها الخادم في 7 ديسمبر 2026.

| المجال | الأدوات |
| --- | --- |
| المنشآت والتقارير | `list_organizations`، `get_financial_summary`، `get_report`، `get_party_statement` |
| المستندات | `list_documents`، `get_document`، `get_document_pdf`، `list_letter_templates` |
| البحث | `search_parties`، `search_accounts`، `search_items`، `search_projects` |
| مسودات المبيعات | `save_quote_draft`، `save_sales_invoice_draft`، `save_customer_receipt_draft`، `save_credit_note_draft`، `save_delivery_note_draft` |
| مسودات المشتريات | `save_purchase_order_draft`، `save_purchase_invoice_draft`، `save_goods_receipt_draft`، `save_supplier_payment_draft`، `save_debit_note_draft`، `save_cash_expense_draft` |
| المخزون والخزينة والقيود والخطابات | `save_inventory_document_draft`، `save_treasury_transfer_draft`، `save_journal_draft`، `save_letter_draft` |
| العملاء والموردون والحسابات والأصناف والمشاريع | `save_party`، `save_account`، `save_item`، `save_project` |
| الاعتماد (معاينة ثم تأكيدك) | `preview_approval`، `approve_document` |
| التسوية البنكية | `preview_bank_statement_import`، `import_bank_statement`، `preview_bank_auto_match`، `apply_bank_auto_match` |
| التمويل والضمانات | `get_financing`، `save_financing_facility`، `save_guarantee`، `save_financing_contract_draft`، `preview_financing_activation`، `activate_financing_contract`، `preview_financing_payment`، `record_financing_payment`، `preview_financing_accruals`، `run_financing_accruals` |
| ترتيب المسودات والبيانات المنقولة | `set_document_number`، `delete_draft`، `assign_project`، `allocate_voucher`، `convert_refund_journals` |

## المساعدة

support@muhhkam.com · [muhhkam.com/contact](https://muhhkam.com/contact)

</div>
