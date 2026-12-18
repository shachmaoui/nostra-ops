# NostraStream ops: state

آخر تحديث: 2026-12-18 19:36

## الثمن واللغة والرقم
- الإعلان اللي شافو الزبون كيحدد الثمن والسوق (فرنسي شاف 250 درهم كيخلص 250 درهم)؛ الرقم كيحدد اللغة والثمن غير إلا كان الزبون ما شافش ثمن: 212 → دارجة + 250 درهم · أوروبا → بلغة بلد الرقم + 39 € · باقي العالم → بلغة بلد الرقم + 39 $
- الرقم يظهر 0724484535 فكل مكان (النصوص، التطبيق، الشيت) · الرابط https://wa.me/212724484535 · أي m3u كيتصيفط فرسالة وحدة بصيغة get.php?username=…&password=…&type=m3u_plus&output=ts
- تجربة 24 ساعة: مرة وحدة لكل زبون · القاعدة داخلية وما تتقالش للزبون؛ وما تُعرضش من عندنا، غير إلا طلبها هو
- بلا «0 coupure» ولا «sans coupure» (حتى للزبون) · بلا اسم player واحد: «mit allen Apps» + أمثلة (IBO Player، BobPlayer، Flix) · بلا سمية «هشماوي سعيد» فأي إعلان ولا فيديو
- المدة: 12 / 6 / 3 شهور («شهر» ما بقاش كيتباع) · المكالمات ملغاة: واتساب فقط

## واتساب البراند
- من 18 Dec 15:09: سعيد هو اللي كيجاوب الزبناء؛ Pally كيقرا ويتعلم وما كيدير والو: لا مسح، لا تغيير، لا رسالة ولا جواب لأي زبون
- رسالة زبون جديد كتوصل لسعيد هو وحده
- الأتمتة «مراقبة واتساب البراند» كل ساعة 06:00–00:00 · واتساب الويب ديال +212724484535 مربوط والسيشن بحالها فالبراوزر

## التقسيم
- Pally: ClientsTV كامل (الكود، البناء، التوقيع، APK، config.json) · tv-order · التقرير كل ساعتين · الأفكار والإعلانات · يتعلم طريقة سعيد مع الزبناء (جلسة أسئلة وأجوبة قدام)
- Instinct: النشر (المواقع، القنوات) من بعد ما يوافق Said على النصوص
- Said: المنتج (البانيل: الرابط + المفتاح + النوع) · الأكواد · الأداء (Western Union / RIA / CashPlus) · النشر على TikTok و Status من تليفونه · الموافقات · الزبناء دابا

## المواقع الحية
| الموقع | الرابط | الحالة |
|---|---|---|
| marocannonces (كتاب التلوين) | https://www.marocannonces.com/categorie/369/Autres-Ventes/annonce/10510129/ | حي · إعلان TV 10510096 كيتسنى |
| Avito | إعلانين TV: 59286504 (Rabat، فرنسي) · 59281311 (Casablanca، عربي) + الكتاب | حيّين · تبديل الصور فمراجعة Avito |
| DiaspoRelais | https://diasporelais.com/listing/abonnement-nostratv/ + الكتاب | حيّين (Lamine، بائع موثّق) |
| Globi.ma | #721 كتاب (حي) · #722 TV | TV فمراجعة |
| OZAnnonces | #1856 كتاب (حي) · #1858 TV | TV فمراجعة (بلا رابط خارجي، الرقم مكتوب) |
| Hmazina | — | كيتسنى صورة حقيقية ديال الأجهزة من سعيد |
| yabiladi | حساب 1000000462 | موقوف: استئناف عند webmaster@yabiladi.com، كيتسنى الجواب |
| tv-order | https://shachmaoui.github.io/tv-order/ (fr/ · en/) | حية · فورم التجربة داخل (باقي endpoint) |
| قناة تيليغرام DE | https://t.me/NostraStreamDE | مشترك واحد · EN خاص |
| TikTok · Status | — | النشر من تليفون Said (4 لغات واجدين) |

## ClientsTV
- 3.10 → 3.22: موقّعين وواصلين · 3.22 هو التحديث الحي فconfig.json (MAC وDevice Key، خطوط متعددة، المدة المدفوعة، نسخ مشفرة يومية، التحقق SHA-256 قبل التثبيت)
- 3.23 (versionCode 33): السورس واجد (ops/nostra/app/ClientsTV-3.23-source.zip، https://shachmaoui.github.io/clients-data/src/ClientsTV-3.23-source.zip) + Apps Script مدمج (clientsPull محدّث + clientsPush): أي تعديل فالتطبيق كيدوز أوتوماتيك للشيت
- APK 3.23 الموقّع وصل 19:36 (sha256 79d3a0e5…ebb5664) وكيتزاد: clients-data/apk، release 486941840، update فconfig.json
- البناء والتوقيع ديال Pally (repo shachmaoui/clientstv-build، release 486941840، نفس الشهادة 65ca948b…f0207) · السورس فمجلد Drive «NostraTv — Builds» مشترك، و3.21/3.23 فclients-data/src
- باقي على سعيد: يلصق سكريبت 3.23 فApps Script وينشر «New version» على نفس /exec

## قواعد العمل
- كل إعلان جديد بزاوية وصورة مختلفة، بلا تكرار نفس النص
- ترتيب النشر: الكتاب أولا، TV من بعد · ما جوج إعلانات بحال بحال فنفس الموقع
- تقرير واحد كل ساعتين: زبناء جدد، نتائج، بلاكر
- الفحص: GitHub Actions (shachmaoui/crystal-check)، Pally كيتكلف بيه
- الأوامر ديال Said ف`ops/nostra/awamir/` (20 ملف)
- hosts وبانيلات جداد: config.json وحده بلا build («حدّث من الكونفيغ» فالتطبيق)
- الخطوط ديال التجربة ما تتسجلش؛ اللوائح الخاصة كتبقى مشفرة وما تدخلش repo عام
- المتصفح مسدود حتى الاثنين 21 دجنبر 00:00

## البلاكر
- مفتاح البانيل (الرابط + المفتاح + النوع) ما وصلش: بلا بيه التجربة الأوتوماتيكية والتفعيل والأكواد؛ فحص المتفرجين (active_cons) كيتدار من player_api.php إلا توفر username. هو قال «من بعد»، دابا التركيز على التطبيق
- التسجيل والتفعيل دابا: IBO Player / BobPlayer / FlixPro بالـMAC + Device Key (الزبون كيصيفط الـMAC والجهاز)
- ما كاين حتى طريقة خلاص خدامة دابا (PayPal مسدود، YouCan Pay لا)، الاختيار: Western Union / RIA / CashPlus بكود مرجع لكل زبون (تحويل واحد = اشتراك واحد)
- فورم التجربة: apps-script-trial-form.gs مازال ما تنشرش، و/exec خاصو يمشي فTRIAL_FORM_ENDPOINT
- سكريبت 3.23 (ClientsTV-3.23-Apps-Script.gs): خاصو يتلصق ويتنشر «New version» على نفس /exec؛ حتى يتنشر التطبيق كيصيفط لClients TV export
- فحص crystal (3 مليون سطر على mag.france-ott.net): الدور تلغى 02:09 بلا نتيجة (0 من أول ~20 ألف)، إعادة الإرسال هي الخطوة الجاية
- nova4k.xyz: الخط 404 (مات) · hosts فconfig servers: mag.france-ott.net، line.ottcst.org، line.ottcst.com:80 (crystal) · nsc6he.space، ni0een.space (Xtream)
- البريد: nostrastream@hotmail.com (البراند) · Gmail ديال البراند ما كاينش
