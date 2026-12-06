# 🌦️ Weather Wizard

[فارسی](#فارسی) · [English](#english)

<a id="فارسی"></a>
## 🇮🇷 فارسی

افزونهٔ وردپرس برای نمایش آب‌وهوای شهر انتخابی در نوشته یا برگه. درخواست OpenWeatherMap از سرور وردپرس ارسال می‌شود و کلید API به مرورگر فرستاده نمی‌شود.

### 🚀 امکانات

- شورت‌کد `[weather_wizard city="Tehran"]`؛ شهر پیش‌فرض تهران است.
- صفحهٔ تنظیمات در «تنظیمات ← Weather Wizard» برای ثبت کلید API.
- اعتبارسنجی نام شهر، محدودیت درخواست‌های بدون کش و کش ۱۰ دقیقه‌ای هر شهر.
- نمایش دما، وضعیت و نماد ساده برای هر ویجت؛ خطای API در همان ویجت نشان داده می‌شود.

### 🛠️ نصب و راه‌اندازی

فایل‌های مخزن را در پوشهٔ `wp-content/plugins/weather-wizard/` بگذارید و افزونه را فعال کنید. از [OpenWeatherMap](https://openweathermap.org/) کلید معتبر بگیرید و آن را در صفحهٔ تنظیمات افزونه ثبت کنید. سپس شورت‌کد را در نوشته یا برگه قرار دهید.

### 🔒 امنیت و محدودیت

کلید فقط در تنظیمات سرور نگه داشته می‌شود. مسیر REST عمومی است چون بازدیدکنندگان باید بتوانند هوا را ببینند؛ کش و محدودیت تقریبی درخواست‌های بدون کش مصرف API را کاهش می‌دهد. شمارنده برای هر `REMOTE_ADDR` پس از هر درخواست پذیرفته‌شده دوباره با اعتبار ۱۰ دقیقه ذخیره می‌شود؛ پس از رسیدن به ۳۰ درخواست، درخواست‌های بدون کش تا انقضای شمارنده با خطای 429 رد می‌شوند. این شمارنده مبتنی بر transient وردپرس است و افزایش آن اتمی نیست؛ بنابراین در درخواست‌های هم‌زمان یا در صورت حذف زودهنگام کش، تضمین سخت‌گیرانه‌ای برای سقف مصرف نیست. پشت CDN یا پراکسی ممکن است چند بازدیدکننده IP مشترک داشته باشند. برای سایت پرترافیک، محدودیت نرخ و سهمیهٔ سراسری را در لایهٔ سرور یا سرویس‌دهندهٔ API نیز اعمال کنید. سرویس خارجی، اتصال اینترنت و کلید معتبر لازم‌اند؛ محدودیت نرخ یا قطعی OpenWeatherMap می‌تواند نتیجه را تحت تأثیر قرار دهد.

### 👤 پدیدآورنده

طراحی و برنامه‌نویسی: م. امین عسکری | [AminAskariX.ir](https://aminaskarix.ir)

### 📜 مجوز

MIT؛ متن کامل در [LICENSE](LICENSE).

<a id="english"></a>
## 🇬🇧 English

A WordPress shortcode plugin for displaying a city's weather in a post or page. WordPress requests OpenWeatherMap on the server, so the API key is not sent to visitors' browsers.

### 🚀 Features

- `[weather_wizard city="Tehran"]` shortcode, defaulting to Tehran.
- Settings → Weather Wizard page for the API key.
- City validation, per-IP uncached request limit, and ten-minute per-city cache.
- Temperature, condition, simple icon, and in-widget errors.

### 🛠️ Install and configure

Place the files under `wp-content/plugins/weather-wizard/`, activate the plugin, obtain a valid [OpenWeatherMap](https://openweathermap.org/) key, and save it in plugin settings. Add the shortcode to a post or page.

### 🔒 Security and limitations

The key stays in server-side settings. The REST route is public so visitors can load weather; caching and a best-effort per-IP counter reduce API consumption. Each accepted uncached request refreshes the counter's ten-minute expiration; once the counter reaches 30, further uncached requests receive HTTP 429 until it expires. This is not a fixed ten-minute window. WordPress transient increments are not atomic and transients may expire early, so this is not a strict quota under concurrent traffic. Behind a reverse proxy or CDN, multiple visitors may share the same `REMOTE_ADDR`. For high-traffic sites, enforce additional rate limits and an overall quota at the server or API-provider layer. The external service, internet access, and valid key are still required.

### 👤 Author

Design and development: M. Amin Askari | [AminAskariX.ir](https://aminaskarix.ir)

### 📜 License

MIT; see [LICENSE](LICENSE).
