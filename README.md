# Apple Cloud Unlocker Pro

Official release channel for the ACU Pro desktop application for Windows.

| | |
|---|---|
| **Latest version** | 4.6.6, published 8 December 2026 |
| **Download** | [ACU_Pro_v4.6.6_Setup.exe](https://github.com/alymo7amed100-stack/acu-updates/releases/download/v4.6.6/ACU_Pro_v4.6.6_Setup.exe) (342,245,994 bytes) |
| **SHA-256** | `95fe7e3e9ef746ec86e47815705825c8ca5cf576775ca0e5d08e8e8c836b75d2` ([file](https://github.com/alymo7amed100-stack/acu-updates/releases/download/v4.6.6/ACU_Pro_v4.6.6_Setup.exe.sha256)) |
| **All releases** | [github.com/alymo7amed100-stack/acu-updates/releases](https://github.com/alymo7amed100-stack/acu-updates/releases) |

The version above was current when this page was written. The [latest release](https://github.com/alymo7amed100-stack/acu-updates/releases/latest) is always the authoritative one.

## What this is

Apple Cloud Unlocker Pro is a Windows desktop application for Apple device work. It reads the connected iPhone or iPad (model, storage, battery health and cycle count, activation and lock state), checks iCloud lock status, and files unlock orders against a member account that holds a credit balance.

Around that core, the application provides:

- **Device inspection** of the connected handset, with the marketed storage size and the battery's maximum capacity and charge cycles.
- **iCloud lock checks** before an order is filed.
- **Unlock orders** for iPhone and iPad, with region handling.
- **A member account** with a credit balance, top-up requests, and promo and gift codes.
- **Multiple stores on one account**: several PCs can sign in to the same account, orders are shared across them, and each PC keeps its own credit balance.
- **In-app firmware downloads** with progress.
- **In-app updates**: the application checks this repository for a newer release and installs it from inside the app.

Feature notes for each version are on that version's release page.

## Install

1. Download [ACU_Pro_v4.6.6_Setup.exe](https://github.com/alymo7amed100-stack/acu-updates/releases/download/v4.6.6/ACU_Pro_v4.6.6_Setup.exe), or the installer from the latest release page.
2. Verify the file against the published checksum (below). A mismatch means the download is incomplete or was altered: download it again.
3. Run the installer. It requires administrator rights and installs to `C:\Program Files\Apple Cloud Unlocker Pro`.
4. It creates a desktop shortcut and registers an uninstaller.
5. Running a newer installer over an earlier 4.x installation upgrades it in place. The device binding, the signed-in account, the credit balance and the order history are kept.

To verify the download in PowerShell:

```powershell
Get-FileHash .\ACU_Pro_v4.6.6_Setup.exe -Algorithm SHA256
```

The result must equal the SHA-256 in the table at the top of this page.

## Releases

Each release is tagged `v<version>` and carries two files:

- `ACU_Pro_v<version>_Setup.exe`: the installer.
- `ACU_Pro_v<version>_Setup.exe.sha256`: the checksum of that installer.

Release notes, when a version has them, are written in English and Arabic, and are the same notes the application shows in its update prompt. Earlier versions stay available on their own release pages.

Draft releases in this repository are unpublished builds. They are not linked from this page and are not offered to the application.

## For developers

**What lives here.** Release builds only. This repository holds no application source; each release is the installer and its checksum.

**How a release is produced.** The version is tagged in the application source repository. Its Windows build workflow builds the installer from that tag, computes the SHA-256 sidecar, and publishes both files here as a release named after the tag and marked as the latest release. Nothing is uploaded by hand.

**How the application updates itself.** The updater requests `https://api.github.com/repos/alymo7amed100-stack/acu-updates/releases/latest`, compares the release tag with the installed version, and downloads the `Setup.exe` asset of that release. A release marked draft or prerelease is not returned as the latest release, which is what keeps test builds away from users.

**Versioning.** Versions are `MAJOR.MINOR.PATCH`. The release tag, the installer filename and the version recorded inside the application carry the same number.

**Source.** The application source is kept in a private repository and is not publicly browsable. This repository is the public, machine-readable distribution channel.

**Checksums.** Every release publishes a `.sha256` next to the installer. Consumers of this channel should compare the two before running an installer; the application does the same check on the update it downloads.

---

## العربية

### Apple Cloud Unlocker Pro

قناة الإصدارات الرسمية لتطبيق ACU Pro لسطح مكتب ويندوز.

| | |
|---|---|
| **أحدث إصدار** | 4.6.6، بتاريخ 8 ديسمبر 2026 |
| **التحميل** | [ACU_Pro_v4.6.6_Setup.exe](https://github.com/alymo7amed100-stack/acu-updates/releases/download/v4.6.6/ACU_Pro_v4.6.6_Setup.exe) (342,245,994 بايت) |
| **بصمة SHA-256** | `95fe7e3e9ef746ec86e47815705825c8ca5cf576775ca0e5d08e8e8c836b75d2` ([الملف](https://github.com/alymo7amed100-stack/acu-updates/releases/download/v4.6.6/ACU_Pro_v4.6.6_Setup.exe.sha256)) |
| **كل الإصدارات** | [صفحة الإصدارات](https://github.com/alymo7amed100-stack/acu-updates/releases) |

الرقم أعلاه صحيح وقت كتابة هذه الصفحة، والمرجع الدائم هو [أحدث إصدار](https://github.com/alymo7amed100-stack/acu-updates/releases/latest).

### ما هذا التطبيق

Apple Cloud Unlocker Pro تطبيق سطح مكتب لويندوز يُستخدم في العمل على أجهزة آبل. يقرأ الجهاز المتصل من آيفون وآيباد (الموديل، وسعة التخزين، وصحة البطارية وعدد دورات الشحن، وحالة التفعيل والقفل)، ويتحقق من حالة قفل iCloud، ويسجّل طلبات فك القفل على حساب عضو له رصيد.

ويشمل التطبيق إلى جانب ذلك:

- **فحص الجهاز** المتصل، مع عرض السعة التجارية للتخزين وأقصى سعة للبطارية وعدد دورات الشحن.
- **التحقق من قفل iCloud** قبل تسجيل الطلب.
- **طلبات فك القفل** لأجهزة آيفون وآيباد، مع التعامل مع المناطق.
- **حساب عضو** له رصيد، وطلبات شحن، وأكواد خصم وأكواد هدايا.
- **أكثر من متجر على حساب واحد**: يمكن تسجيل الدخول إلى الحساب نفسه من عدة أجهزة كمبيوتر، وتُشارك الطلبات بينها، ويحتفظ كل جهاز برصيده المستقل.
- **تحميل الفيرموير** من داخل التطبيق مع شريط تقدم.
- **التحديث من داخل التطبيق**: يتحقق التطبيق من وجود إصدار أحدث في هذا المستودع ويثبّته من داخله.

وتفاصيل كل إصدار موجودة في صفحة ذلك الإصدار.

### التثبيت

1. حمّل [ACU_Pro_v4.6.6_Setup.exe](https://github.com/alymo7amed100-stack/acu-updates/releases/download/v4.6.6/ACU_Pro_v4.6.6_Setup.exe)، أو ملف التثبيت من صفحة أحدث إصدار.
2. تحقّق من الملف بمطابقته مع البصمة المنشورة أدناه. عدم التطابق يعني أن التنزيل غير مكتمل أو تعرّض للتغيير، فأعد التنزيل.
3. شغّل ملف التثبيت. يحتاج إلى صلاحيات المسؤول، ويُثبَّت في `C:\Program Files\Apple Cloud Unlocker Pro`.
4. ينشئ المثبّت اختصاراً على سطح المكتب ويسجّل برنامج إزالة التثبيت.
5. تشغيل مثبّت أحدث فوق تثبيت سابق من إصدارات 4.x يرقّيه في مكانه، مع الاحتفاظ بربط الجهاز والحساب المسجّل والرصيد وسجل الطلبات.

للتحقق من الملف في PowerShell:

```powershell
Get-FileHash .\ACU_Pro_v4.6.6_Setup.exe -Algorithm SHA256
```

ويجب أن تكون الناتجة مطابقة لبصمة SHA-256 في الجدول أعلى الصفحة.

### الإصدارات

كل إصدار يحمل وسماً بالشكل `v<الإصدار>` ويحتوي على ملفين:

- `ACU_Pro_v<الإصدار>_Setup.exe`: ملف التثبيت.
- `ACU_Pro_v<الإصدار>_Setup.exe.sha256`: بصمة ذلك الملف.

ملاحظات الإصدار، عند وجودها، تُكتب بالعربية والإنجليزية، وهي نفس الملاحظات التي يعرضها التطبيق عند التحديث. وتبقى الإصدارات السابقة متاحة في صفحاتها.

أما الإصدارات المسودّة في هذا المستودع فهي نسخ غير منشورة، ولا تُشار إليها من هذه الصفحة ولا تُعرض على التطبيق.

### للمطوّرين

**ما يوجد هنا.** ملفات الإصدارات فقط. لا يحتوي هذا المستودع على شيفرة التطبيق، فكل إصدار هو ملف التثبيت وبصمته.

**كيف يُنشر الإصدار.** يُنشأ وسم الإصدار في مستودع شيفرة التطبيق، فيبني سير عمل ويندوز ملف التثبيت من ذلك الوسم، ويحسب ملف البصمة، وينشر الملفين هنا كإصدار باسم الوسم ومحدَّد كأحدث إصدار. لا يُرفع شيء يدوياً.

**كيف يحدّث التطبيق نفسه.** يطلب المحدِّث العنوان `https://api.github.com/repos/alymo7amed100-stack/acu-updates/releases/latest`، ويقارن وسم الإصدار بالنسخة المثبتة، ثم ينزّل ملف `Setup.exe` الخاص بذلك الإصدار. والإصدار المسودّ أو التجريبي لا يُعاد كأحدث إصدار، وهو ما يمنع وصول نسخ الاختبار إلى المستخدمين.

**الترقيم.** الإصدارات بالشكل `الرئيسي.الفرعي.التصحيحي`، ويحمل الوسم واسم ملف التثبيت والرقم المسجّل داخل التطبيق الرقم نفسه.

**الشيفرة المصدرية.** تُحفظ شيفرة التطبيق في مستودع خاص غير متاح للاطلاع العام، وهذا المستودع هو قناة التوزيع العامة التي تقرأها الأدوات.

**البصمات.** كل إصدار ينشر ملف `.sha256` بجوار ملف التثبيت، ويُفترض بمن يستخدم هذه القناة أن يقارن الملفين قبل التشغيل، وهو ما يفعله التطبيق نفسه مع التحديث الذي ينزّله.
