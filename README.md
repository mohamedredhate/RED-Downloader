<div dir="rtl" align="center">

<img src="./resources/icon.png" alt="RED Downloader" width="96">

# RED Downloader

**RED CRAFT — بروتوكول نقل فائق السرعة**

تطبيق سطح مكتب مجاني ومفتوح المصدر لتحميل الفيديو والصوت من YouTube ومئات المواقع الأخرى، بواجهة عربية كاملة (RTL) وهوية بصرية حمراء خاصة.

</div>

## الدعم والروابط الرسمية

- **الصفحة الرئيسية:** https://ytdn.netlify.app
- **المستودع:** https://github.com/mohamedredhate/RED-Downloader
- **المستودع الأصلي:** https://github.com/aandrew-me/ytDownloader
- **دعم المشروع الأصلي:** https://support-andrew.netlify.app

## الميزات

- **تحميل فيديو وصوت** من مئات المواقع (YouTube، Facebook، Instagram، TikTok، X، وغيرها) بجودات وصيغ متعددة.
- **قوائم تشغيل ودفعات** — تحميل قائمة كاملة أو نطاق محدد، أو عدة روابط دفعة واحدة، مع اختيار عناصر القائمة يدويًا.
- **استخراج صوت MP3/M4A/Opus** وغيرها مباشرة من أي فيديو.
- **ضغط وسائط دفعي** بتسريع عتادي، وإعدادات جاهزة للمراسلة (WhatsApp / Telegram)، وحجم مستهدف أو نسبة مئوية.
- **بحث داخل التطبيق** في YouTube دون مغادرة التطبيق.
- **نطاقات زمنية وفصول وترجمات** — تنزيل مقطع محدد أو فصول مختارة أو الترجمات منفصلة.
- **سجل تحميلات واشتراكات** مع تنزيل تلقائي للفيديوهات الجديدة.
- **إعدادات متقدمة**: بروكسي، كوكيز المتصفح، أسماء ملفات مخصصة، وتضمين المصغرات.

## التشغيل من المصدر

يتطلب [Node.js](https://nodejs.org/) (مع npm) وFFmpeg في مجلد `ffmpeg/bin`.

```bash
git clone https://github.com/mohamedredhate/RED-Downloader.git
cd RED-Downloader
npm install
npm start
```

لتنزيل FFmpeg تلقائيًا في مجلد المشروع شغّل سكربت منصتك: `./linux.sh` أو `./mac.sh` أو `.\windows.ps1`.

## بناء المثبّتات

```bash
# Windows (exe / msi / zip)
npm run windows

# Linux (AppImage / deb / rpm / snap / zip)
npm run linux

# macOS (zip / dmg)
npm run mac
```

تخرج الحزم في مجلد `release/` باسم المنتج **RED Downloader**.

## التقنيات

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) — محرك التحميل
- [Electron](https://www.electronjs.org/) — إطار سطح المكتب
- [FFmpeg](https://ffmpeg.org/) — معالجة الوسائط والضغط
- [Node.js](https://nodejs.org/) — المنطق والجسر الآمن بين الواجهة والنظام

## اللغات

واجهة عربية افتراضية (RTL)، مع 23 لغة أخرى قابلة للتبديل من الإعدادات. ملفات الترجمة في مجلد `translations/`، والمصدر هو `en.json`.

## الترخيص

هذا المشروع مرخّص بموجب [GPL-3.0](LICENSE) ومبني على المشروع مفتوح المصدر ytDownloader.
