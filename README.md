# TiTaN SelfSaz — The Ultimate Telegram Self-Bot Suite

<div align="center">

<img src="./assets/banner.png" alt="TiTaN SelfSaz — Premium Telegram Self-Bot Suite" width="100%">

# ⚡ TiTaN SelfSaz Pro v13.0
### پیشرفته‌ترین و کامل‌ترین سورس سلف‌بات تلگرام با معماری ماژولار، هوش مصنوعی، ساعت جهانی و پنل دوزبانه
### The Ultimate Modular Telegram Self-Bot Suite with AI, World Clock & Interactive Bilingual Panels

[![Python Version](https://img.shields.io/badge/Python-3.10%20%7C%203.11%20%7C%203.12-blue?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Framework](https://img.shields.io/badge/Framework-Pyrogram%20v2.0-blueviolet?style=for-the-badge&logo=telegram&logoColor=white)](https://pyrogram.org)
[![Platform](https://img.shields.io/badge/Deploy-Railway%20%7C%20VPS%20%7C%20Docker-00C7B7?style=for-the-badge&logo=railway&logoColor=white)](https://railway.app)
[![AI Engine](https://img.shields.io/badge/AI%20Engine-9Router%20%2F%20GPT--4o--Mini-success?style=for-the-badge&logo=openai&logoColor=white)](https://github.com)
[![Status](https://img.shields.io/badge/Status-100%25%20Tested%20%26%20Active-brightgreen?style=for-the-badge)](https://github.com)

[فارسی](#-راهنمای-فارسی) • [English](#-english-guide) • [دستورات](#-جدول-دستورات-۲۴-گانه--complete-command-reference) • [نصب روی Railway](#-راهنمای-نصب-روی-railway)

---

</div>

## 🌐 زبان / Language Selection

- [🇮🇷 مستندات و راهنمای فارسی](#-راهنمای-فارسی)
- [🇬🇧 English Documentation](#-english-guide)

---

<a name="-راهنمای-فارسی"></a>
# 🇮🇷 مستندات و راهنمای جامع فارسی

## 📖 معرفی پروژه

**TiTaN SelfSaz (سلف‌ساز تیتان)** یک سیستم سلف‌بات تلگرام فوق‌پیشرفته، چندکاربره و ماژولار است که بر پایه کتابخانه قدرتمند **Pyrogram** و دیتابیس **MySQL** توسعه داده شده است. این سلف‌بات به صورت اختصاصی برای استقرار بدون دردسر روی **Railway**، **VPS** و سرویس‌های ابری بهینه‌سازی شده و شامل بیش از **۲۰۰ قابلیت و دستور در ۲۴ دسته‌بندی تخصصی** است.

---

## ✨ ویژگی‌های برجسته و کلیدی

### 🌍 ۱. ساعت جهانی ۱۶ کشور (World Clock Pro)
- **پشتیبانی از ۱۶ کشور جهان با تایم‌زون‌های رسمی:**
  🇮🇷 ایران (`Asia/Tehran`) | 🇩🇪 آلمان (`Europe/Berlin`) | 🇺🇸 آمریکا (`America/New_York`) | 🇬🇧 انگلیس (`Europe/London`) | 🇯🇵 ژاپن (`Asia/Tokyo`) | 🇫🇷 فرانسه (`Europe/Paris`) | 🇨🇦 کانادا (`America/Toronto`) | 🇦🇪 امارات (`Asia/Dubai`) | 🇹🇷 ترکیه (`Europe/Istanbul`) | 🇷🇺 روسیه (`Europe/Moscow`) | 🇨🇳 چین (`Asia/Shanghai`) | 🇰🇷 کره جنوبی (`Asia/Seoul`) | 🇮🇹 ایتالیا (`Europe/Rome`) | 🇪🇸 اسپانیا (`Europe/Madrid`) | 🇦🇺 استرالیا (`Australia/Sydney`) | 🇧🇷 برزیل (`America/Sao_Paulo`)
- **۱۰ فونت پرمیوم برای ارقام ساعت:** توپر (`𝟐۱:۴۲`)، سنس بولد (`𝟮۱:𝟰۲`)، دوخط (`𝟚۱:𝟜۲`)، مونو (`𝟸۱:𝟺۲`)، فارسی (`۲۱:۴۲`)، دایره‌ای (`②①:④②`)، پرانتزی (`⑴⑵:⑶⑷`)، زیرنویس (`₂₁:₄₂`)، بالانویس (`²¹:⁴²`) و استاندارد (`21:42`).
- **طراحی شیک بدون کاراکتر `|`:** نمایش یکپارچه و تمیز مانند `🇮🇷 ایران 21:42` یا `🇩🇪 Germany 19:12`.
- **کنسول تعاملی با دکمه‌های شیشه‌ای:** دستور `.clocksetting` یا `.worldclock` به همراه سوییچ تک‌لمسی ساعت اسم (`.settime`) و ساعت بیو.
- **به‌روزرسانی خودکار:** جاب پس‌زمینه دقیق هر ۱ دقیقه ساعت نام، بیو یا تصویر پروفایل را به‌روزرسانی می‌کند.

---

### 🤖 ۲. هوش مصنوعی پیشرفته (9Router AI Pro)
- **موتور چندمدلی با بازیابی خودکار (Multi-Model Auto-Fallback):** در صورت بروز محدودیت یا خطای ۴۰۴، سیستم به طور خودکار بین مدل‌های برتر (`gpt-4o-mini`، `claude-3-5-haiku`، `gemini-1.5-flash`، `deepseek-chat`، `gpt-3.5-turbo` و `my`) سوئیچ می‌کند تا هرگز خطایی مشاهده نشود.
- **پاسخ مستقیم:** بدون کادرهای اضافی، هوش مصنوعی مستقیماً روی پیام کاربر ریپلای زده و پاسخ تمیز می‌دهد.
- **طراحی کد و نقل‌قول‌ها:** کدها داخل تگ‌های کدنویسی تلگرام (`<pre><code>`) و توضیحات/کامنت‌ها داخل بلوک‌های شیک (`<blockquote>`) قرار می‌گیرند.
- **حافظه و یادگیری دائمی:** قابلیت آموزش اطلاعات به هوش مصنوعی با `.ai learn` و مشاهده حافظه با `.ai memory`.
- **صدا و چهره:** تبدیل متن به صدا (`.tts`، `.ttsf`، `.ttsm`)، ساخت تصویر با پرامپت (`.pgpt`) و تغییر دهنده صدای وویس (`.vc`).

---

### 🛡️ ۳. منشی و عضویت اجباری اختصاصی (Monshi2 Pro)
- **سرویس اختصاصی Join-Helper:** هندل عضویت اجباری توسط ربات اختصاصی بدون فشار به ربات اصلی سلف.
- **پنل مدیریتی کامل:** تنظیم کول‌داون، حذف خودکار کارت عضویت، لیست سفید کاربران و تنظیم کانال‌های عمومی و خصوصی.

---

### 🎨 ۴. ویرایشگر تصویر و میم‌ساز محلی (Pillow Engine)
- **پردازش ۱۰۰٪ آفلاین و آنی با Pillow:** اعمال فیلترهای رنگی (`.blue`، `.green`، `.red`، `.grey`، `.grey2`، `.sepia`، `.threshold`، `.blurple`، `.filter`، `.blur`، `.pixel` و ...) با سرعت فوق‌العاده بالا و بدون وابستگی به سایت‌های خارجی.
- **سازنده میم و توییت:** تولید توییت ترامپ (`.trump`)، پیام دیسکورد کلاید (`.clyde`)، میم تغییر نظر (`.mind`)، انیمه کانا (`.kanna`)، فرمول ریاضی لاتک (`.latex`) و برگه یادداشت (`.write`).

---

### 💱 ۵. بازار و قیمت لحظه‌ای (Market Pro)
- قیمت محصولات ترب (`.qeymat`) و باسلام (`.price`).
- قیمت لحظه‌ای رمزارزها (`.crypto`) و لیست کامل بازار کریپتو (`.cryptolist`).
- قیمت و رهگیری تراکنش‌های شبکه ترون (`.trx` و `.tara`).
- ماشین حساب تبدیل ارزها (`.c`) و نرخ صرافی نوبیتکس (`.arz`).

---

### 🎮 ۶. سرگرمی، انیمیشن و بازی‌ها
- بازی‌های تعاملی تاس (`.tas`)، دارت (`.dart`)، فوتبال (`.football`)، بسکتبال (`.basketball`)، بولینگ (`.bowling`) و مینی‌گیم‌های تلگرام (`.game`).
- بیش از ۳۵ انیمیشن متنی متحرک شامل `.moon`، `.clock`، `.thunder`، `.earth`، `.heart`، `.love`، `.tank`، `.tembak`، `.dino`، `.bomb` و ...

---

### 💻 ۷. کامپایلر آنلاین و ابزارهای توسعه
- اجرای کدهای پایتون (`.py` و `.exec`)، جاوااسکریپت (`.js`)، پی‌اچ‌پی (`.php`)، کاتلین (`.kotlin`)، گو (`.go`)، جاوا (`.java`) و لوآ (`.lua`).
- استخراج فایل‌های فشرده (`.unzip`)، تغییر نام فایل (`.rname`)، او‌سی‌آر متن از تصویر (`.ocr`)، کوتاه کننده لینک (`.link`) و اسکرین‌شات از وب‌سایت‌ها (`.shot`).

---

<a name="-جدول-دستورات-۲۴-گانه--complete-command-reference"></a>
## 📋 جدول دستورات ۲۴ گانه / Complete Command Reference

| شماره | دسته‌بندی (فارسی / English) | دستورات کلیدی (English Syntax) | توضیحات و کارایی |
|:---:|:---|:---|:---|
| **۱** | **سراسری - شخصی**<br>Global & Personal | `.mute`, `.unmute`, `.block`, `.unblock`, `.setenemy`, `.delenemy`, `.setlove`, `.dellove`, `.monshi`, `.afk`, `.tagalert`, `.spam`, `.slowspam`, `.statspam`, `.fastspam`, `.tagall`, `.del`, `.pin`, `.ban` | مدیریت چت، سکوت، بلاک، دشمن/عشق، منشی، اسپم و تگ سراسری |
| **۲** | **پروفایل و ساعت**<br>Profile & Clock | `.setname`, `.setlastname`, `.setbio`, `.fontname`, `.settime`, `.clocksetting`, `.worldclock`, `.setprofile`, `.delprofile`, `.autopic` | تنظیم نام، بیو، عکس پروفایل، ساعت دیجیتال و فونت نام |
| **۳** | **دانلودر رسانه**<br>Media Downloader | `.igdl`, `.iginfo`, `.down`, `.youtube`, `.app`, `.apk` | دانلود از اینستاگرام، یوتیوب، اپلیکیشن بازار و دانلود مستقیم |
| **۴** | **آپلودر فایل**<br>File Uploader | `.neko`, `.telegraph` | آپلود دائمی فایل‌ها در سرور Neko و تصاویر در Telegraph |
| **۵** | **حالت‌های متن**<br>Text Styling Modes | `.bold`, `.spoiler`, `.italic`, `.code`, `.underline`, `.strike`, `.emoji`, `.quote`, `.mention`, `.setreact`, `.lad` | ارسال خودکار متن‌های ضخیم، مخفی، کج، کد، ایموجی و ری‌اکشن |
| **۶** | **حالت‌های اکشن**<br>Action Chat Modes | `.typing`, `.playing`, `.record_vid`, `.choose_sticker`, `.upload_vid`, `.upload_doc`, `.upload_audio`, `.speaking`, `.online`, `.offline` | شبیه‌سازی اکشن‌های تایپینگ، ضبط وویس، آپلود و آنلاین دائمی |
| **۷** | **وبهوک و ربات**<br>Webhook & Bot Config | `.setwebhook`, `.delwebhook`, `.delupdate`, `.webhookinfo`, `.botinfo` | مدیریت وبهوک و دریافت مشخصات فنی ربات‌های تلگرام |
| **۸** | **قفل‌ها و امنیت**<br>Chat Security & Locks | `.pvlock`, `.monshi2`, `.locks`, `.lock`, `.unlock`, `.lock all`, `.unlock all` | قفل امنیتی پیوی، منشی جوین اجباری و قفل‌های مدیریتی گروه |
| **۹** | **کرون جاب**<br>Cron Job | `.cron` | اجرای وب‌سرویس‌ها و لینک‌ها با زمانبندی خودکار کرون |
| **۱۰** | **آنتی لاگین**<br>Anti-Login Security | `.antilog` | جلوگیری از ورود سشن‌های غیرمجاز به حساب کاربری |
| **۱۱** | **تبچی تبلیغاتی**<br>Tabchi Management | `.tabchi status`, `.tabchipv`, `.tabchigp`, `.setbannerpv`, `.setbannergp`, `.settimerpv`, `.sendall`, `.join`, `.leaveallgc` | سیستم تبلیغاتی خودکار تبچی در گروه‌ها و پیوی‌ها |
| **۱۲** | **ویرایشگر تصویر**<br>Photo Effects & Editor | `.trump`, `.clyde`, `.mind`, `.kanna`, `.latex`, `.write`, `.o`, `.blue`, `.green`, `.red`, `.grey`, `.sepia`, `.threshold`, `.blur`, `.pixel` | فیلترهای رنگی آفلاین Pillow و سازنده میم‌ها و توییت‌ها |
| **۱۳** | **گیف و لوگو ساز**<br>Logo & GIF Creator | `.logo`, `.logo2`, `.lg`, `.gif`, `.giff` | ساخت لوگوهای متنی و گیف‌های انیمیشنی سفارشی |
| **۱۴** | **کامپایلر آنلاین**<br>Code Compiler | `.py`, `.js`, `.php`, `.kotlin`, `.go`, `.java`, `.lua`, `.exec` | اجرای آنلاین کدهای برنامه‌نویسی و ترمینال مستقیم |
| **۱۵** | **ابزارهای کاربردی**<br>Essential Tools | `.unzip`, `.rname`, `.check`, `.q`, `.qq`, `.weather`, `.azan`, `.t`, `.c`, `.e`, `.ip`, `.whoisip`, `.link`, `.shot`, `.github`, `.dict`, `.clone`, `.ocr`, `.dl` | ابزارهای استعلام، هواشناسی، اذان، کوتاه‌کننده، اسکرین‌شات و OCR |
| **۱۶** | **مدیریت اکانت**<br>Account & Admins | `.addadmin`, `.deladmin`, `.adminlist`, `.clearadminlist`, `.id`, `.limit`, `.creation`, `.session` | مدیریت ادمین‌های کمکی، استعلام لیمیت و سال ساخت اکانت |
| **۱۷** | **کتاب و دانستنی**<br>Book & Knowledge | `.joke`, `.poem`, `.know`, `.quote`, `.wiki`, `.google`, `.fal`, `.estekhare`, `.zekr`, `.hadis`, `.dastan`, `.memo` | بانک جوک، شعر، دانستنی، فال حافظ، استخاره قرآن و ذکر ایام |
| **۱۸** | **سرگرمی و بازی**<br>Fun & Animations | `.tas`, `.dart`, `.bowling`, `.basketball`, `.football`, `.game`, `.bazi`, `.hehe`, `.moon`, `.clock`, `.thunder`, `.heart`, `.love`, `.tank`, `.dino`, `.bomb` | تاس و دارت تلگرام، بازی‌های آنلاین و بیش از ۳۵ انیمیشن متنی |
| **۱۹** | **بازار و ارز دیجیتال**<br>Market & Crypto | `.price`, `.qeymat`, `.cryptolist`, `.crypto`, `.c`, `.trx`, `.arz`, `.tara`, `.estelam` | استعلام قیمت ترب و باسلام، رمزارزها، ترون و پیگیری تراکنش |
| **۲۰** | **استیکر و گیف**<br>Stickers & GIFs | `.sticker`, `.stickerinfo`, `.error`, `.tiny`, `.ts`, `.tg`, `.palm`, `.wink`, `.hug`, `.pat` | تبدیل متن/عکس به استیکر، دریافت اطلاعات پک و ری‌اکشن‌ها |
| **۲۱** | **هوش مصنوعی**<br>AI Assistant Pro | `.ai`, `.ai learn`, `.ai memory`, `.ai forget`, `.ai reset`, `.ai /fast`, `.ai /smart`, `.ai /code`, `.tts`, `.ttsf`, `.ttsm`, `.v`, `.vl`, `.sv`, `.pgpt`, `.vc` | دستیار هوشمند 9Router چندمدلی، وویس طبیعی و ساخت عکس |
| **۲۲** | **عکس و گالری**<br>Photo & Animals | `.nude`, `.nude2`, `.nude3`, `.boob`, `.ayang`, `.couple`, `.robo`, `.color`, `.pic`, `.bing`, `.uns`, `.photo`, `.pikachu`, `.fox`, `.dog`, `.cat` | تصاویر خاص، گالری حیوانات، عکس‌های آنسپلش و بینگ |
| **۲۳** | **موزیک و پلیر**<br>Music & Audio | `.music`, `.youtube`, `.musicc`, `.remix`, `.demo`, `.classic`, `.ahang`, `.melo`, `.global` | جستجو و دانلود آهنگ‌های تلگرام، یوتیوب، ریمیکس و ملوبات |
| **۲۴** | **تنظیمات سیستم**<br>System Operations | `.restart`, `.shutdown`, `.ping`, `self`, `.on_off_status`, `.cpu`, `.memory`, `.system-inf` | ری‌استارت، خاموش کردن، آمار مصرف پردازنده و مشخصات سرور |

---

<a name="-راهنمای-نصب-روی-railway"></a>
## 🚀 راهنمای نصب و استقرار گام‌به‌گام (Railway Deployment)

### ۱. پیش‌نیازها
1. یک حساب کاربری در [Railway.app](https://railway.app)
2. توکن ربات اصلی از [@BotFather](https://t.me/BotFather) (`BOT_TOKEN`)
3. توکن ربات هلپر از [@BotFather](https://t.me/BotFather) (`HELPER_BOT_TOKEN`)
4. توکن ربات عضویت اجباری از [@BotFather](https://t.me/BotFather) (`JOIN_HELPER_BOT_TOKEN`)
5. دریافت `API_ID` و `API_HASH` از [my.telegram.org](https://my.telegram.org)
6. شناسه عددی اکانت ادمین از [@userinfobot](https://t.me/userinfobot) (`ADMIN_ID`)
7. کلید API سرویس 9Router (`NINEROUTER_API_KEY`)

---

### ۲. متغیرهای محیطی در Railway (Environment Variables)

در داشبورد Railway، متغیرهای زیر را در بخش **Variables** تنظیم کنید:

| نام متغیر (Variable) | مقدار / توضیح | سرویس مورد نیاز |
|:---|:---|:---:|
| `API_ID` | کد API ID دریافتی از تلگرام | Worker, Helper, Join-Helper |
| `API_HASH` | کد API Hash دریافتی از تلگرام | Worker, Helper, Join-Helper |
| `ADMIN_ID` | شناسه عددی تلگرام شما (مالک سلف) | Worker, Helper, Join-Helper |
| `BOT_TOKEN` | توکن ربات سلف‌ساز اصلی | Worker |
| `HELPER_BOT_TOKEN` | توکن ربات هلپر و پنل تیتان | Helper |
| `JOIN_HELPER_BOT_TOKEN` | توکن ربات اختصاصی جوین اجباری منشی ۲ | Join-Helper |
| `JOIN_HELPER_ID` | یوزرنیم ربات جوین اجباری (مثال: `MyJoinBot`) | Worker, Join-Helper |
| `NINEROUTER_API_KEY` | کلید API سرور 9Router | Worker |
| `NINEROUTER_BASE_URL` | `https://9router-production-8331.up.railway.app/v1` | Worker |
| `NINEROUTER_MODEL` | مدل پیش‌فرض هوش مصنوعی (مثال: `gpt-4o-mini` یا `my`) | Worker |
| `DATABASE_URL` | آدرس اتصال به دیتابیس MySQL (توسط پلاگین MySQL ریل‌وی ایجاد می‌شود) | تمام سرویس‌ها |

---

### ۳. ساختار سرویس‌های Railway (Procfile)

فایل `Procfile` شامل ۳ پردازش مستقل است:
```text
worker: python3 bot.py
helper: python3 helper.py
join-helper: python3 join_helper.py
```
در Railway کافیست یک پروژه بسازید، پلاگین **MySQL** را ادد کنید، و ۳ سرویس از ریپازیتوری خود ایجاد کنید که به ترتیب دستورات زیر را اجرا کنند:
- **سرویس ۱ (worker):** `python3 bot.py`
- **سرویس ۲ (helper):** `python3 helper.py`
- **سرویس ۳ (join-helper):** `python3 join_helper.py`

---

### ۴. فعال‌سازی اکانت سلف در تلگرام
1. وارد ربات سلف‌ساز (`BOT_TOKEN`) شوید و دکمه **«روشن کردن سلف»** را بزنید.
2. شماره تلفن اکانت و کد تایید ارسالی تلگرام را وارد کنید.
3. پس از دریافت پیام تایید، سلف‌بات شما در تمام چت‌ها فعال است!
4. برای باز کردن پنل راهنما، در هر چت یا سیود مسیجز دستور `.help` یا `.panel` را بفرستید.

---

<a name="-english-guide"></a>
# 🇬🇧 English Documentation & Architecture

## 📖 Overview

**TiTaN SelfSaz** is a state-of-the-art, asynchronous Telegram Self-Bot suite built on **Pyrogram v2.0** and **MySQL**. It features an interactive identity card panel, multi-model AI assistant with knowledge memory, 16-country World Clock engine, Pillow-powered offline image filters, online compiler sandbox, and advanced moderation tools.

---

## 🏗️ Technical Architecture & Key Modules

```
├── bot.py                     # Main Self-Bot Worker & Multi-user session manager
├── helper.py                  # Bilingual Interactive Titan Help Panel Bot
├── join_helper.py             # Dedicated Forced Subscription Bot Service
├── Procfile                   # Multi-process Procfile for Railway/Heroku
├── requirements.txt           # Python dependencies (Pyrogram, Pillow, pytz, edge-tts, etc.)
└── source/
    ├── self.py                # Core userbot runtime engine (200+ commands)
    ├── plugins.py             # World Clock engine, Pillow meme filters & utilities
    ├── functions.py           # Helper async utilities
    ├── rextester_Api.py       # Online code compilation API wrapper
    ├── pyPrivnote.py          # Secure self-destructing private notes
    ├── aiohttp_helper.py      # Async HTTP client wrappers
    └── Self.zip               # Pre-packaged runtime bundle extracted upon deployment
```

---

## 🌍 World Clock Pro Architecture

The World Clock engine is integrated directly into the self-bot runtime:
- **Timezone Resolution:** Uses `pytz` across 16 country zones with zero external latency.
- **Dynamic Profile Updates:** Updates Telegram Profile Last Name (`.timename`) and Bio (`.timebio`) automatically every minute.
- **Font Styling:** 10 alphanumeric font sets (Bold `𝟐𝟏:𝟒𝟐`, Double `𝟚𝟙:𝟜𝟚`, Sans `𝟮𝟭:𝟰𝟮`, Mono `𝟸𝟷:𝟺𝟸`, etc.).
- **Interactive Console:** Accessible via `.clocksetting` with real-time glass button preview and single-tap toggle switches.

---

## 🤖 9Router AI Assistant Pro

- **OpenAI Compatible Endpoint:** Integrated with 9Router v1 endpoints.
- **Multi-Model Auto-Fallback:** Automatically queries alternative models (`gpt-4o-mini`, `claude-3-5-haiku`, `gemini-1.5-flash`, `deepseek-chat`) if the primary route encounters rate limits or 404s.
- **Rich Message Formatting:** Formats code blocks in Telegram `<pre><code>` and quotes/commentary in Telegram `<blockquote>`.
- **Knowledge Engine:** Persistent memory store with `.ai learn <fact>` and `.ai memory`.

---

## 🛠️ Quick Installation (VPS / Linux)

```bash
# 1. Clone repository
git clone https://github.com/stggxgfdfgfhdd/update-self.git
cd update-self

# 2. Create virtual environment
python3 -m venv .venv
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure environment variables (.env)
cp .env.example .env
nano .env

# 5. Run services
python3 bot.py &
python3 helper.py &
python3 join_helper.py &
```

---

## 📜 License & Credits

Distributed under the **MIT License**.
© 2026 **TiTaN SelfSaz LLC**. All rights reserved. Developed with high-performance standards for Telegram power users.
