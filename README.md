# INTROVERT

Local Hi-Fi music player for Android (`com.introvert.hifi`).
- **Website (RU):** https://introvert-hifi.github.io/introvert-hifi/
- **Website (EN):** https://introvert-hifi.github.io/introvert-hifi/en/
- **Latest APK (4.5.1):** [Download INTROVERT-4.5.1.apk](https://github.com/introvert-hifi/introvert-hifi/releases/latest/download/INTROVERT-4.5.1.apk)

---

## English

**INTROVERT 4.5.1** is a free local Hi-Fi music player for Android built for your own collection on phone storage or a home server. No accounts, no ads, no tracking, no streaming catalog.

### Release 4.5.1
- **APK:** `INTROVERT-4.5.1.apk` (`113.88 MB`, `119,413,554` bytes)
- **Requirements:** Android 10+, `arm64-v8a` and `armeabi-v7a`
- **Signing certificate:** `CN=INTROVERT HiFi`
- **SHA-256:** `224625ba29241f0b2f913c849fcc53e951dc27f34726f7b14fd81c5d4bd67d6a`

### What is inside
- **Signal Judge:** shows source rate and actual output path rate separately, flags resampling, DSD to PCM conversion, active Bluetooth codec, and direct USB route when confirmed. Never claims fake or wireless bit-perfect.
- **Library X-Ray (Beta):** spectral audit for sharp cutoffs and upsampling with protection for natural high-frequency roll-off on vintage jazz, acoustic recordings, and vinyl rips. Includes album summary and shareable passport cards.
- **Muse & Nonstop:** on-device taste learning from real listens, skips, and repeats with the 2D Prism mood pad, Android Quick Settings tiles, and seamless transitions.
- **Fuse (experimental):** pair an instrumental from one track with a vocal from another right on the phone. Requires a one-time ~64 MB local model download on tap; heavy CPU and battery usage.
- **Cast, UPnP / OpenHome & NAS:** custom Google Cast implementation without Google Cast SDK, local ALAC to PCM decoding for picky renderers, plus WebDAV, SMB/CIFS, SFTP, and Subsonic/OpenSubsonic.
- **UI:** landscape layout, neutral obsidian Liquid Glass surfaces, 3D Prism cover transition, 9 launcher icons, and an opt-in "Show Folders in Library" toggle.

### Links
- [Privacy Policy (RU)](privacy.html)
- [4PDA thread](https://4pda.to/forum/index.php?showtopic=1126272)
- Contact: `ruslanziga777@gmail.com`

---

## Русский

Автономная страница загрузок **INTROVERT 4.5.1** для Android (`com.introvert.hifi`).
Бесплатный локальный Hi-Fi плеер для коллекции на телефоне или домашнем сервере. Без аккаунта, рекламы, аналитики и навязанных рекомендаций.

### Актуальный релиз (4.5.1)
- **Файл APK:** `INTROVERT-4.5.1.apk` (`113.88 МБ`, `119 413 554` байт)
- **Требования:** Android 10+, `arm64-v8a` и `armeabi-v7a`
- **Подпись APK:** `CN=INTROVERT HiFi`
- **SHA-256 (`INTROVERT-4.5.1.apk`):** `224625ba29241f0b2f913c849fcc53e951dc27f34726f7b14fd81c5d4bd67d6a`
- **Тема на 4PDA:** [тема 1126272](https://4pda.to/forum/index.php?showtopic=1126272)

### Основные возможности 4.5.1
- **Судья тракта (Signal Judge):** раздельно показывает частоту исходника и тракта, ресемплинг, DSD -> PCM, активный Bluetooth-кодек и прямой USB-маршрут.
- **Рентген фонотеки (Beta):** спектральная проверка файлов с защитой естественного спада у старого джаза, акустики и винил-рипов, обзор по альбому и карточки-паспорта.
- **Муза и Нон-стоп:** локальный подбор волн с 2D-падом «Призма», плитки быстрых настроек и сведение треков без пауз на устройстве.
- **«Сплав» (тестовый режим):** сведение минуса одного трека и вокала другого на телефоне (требуется разовая загрузка локальной модели ~64 МБ по кнопке; повышенный расход CPU и батареи).
- **Cast и UPnP / OpenHome:** собственная реализация Google Cast без Google Cast SDK, локальное декодирование ALAC в PCM, WebDAV, SMB/CIFS, SFTP и Subsonic/OpenSubsonic.
- **Интерфейс:** альбомный режим, дымчатое стекло, 3D-переход обложки «Призма», 9 иконок лаунчера, опциональный тумблер «Показывать «Папки» в Медиатеке».

### Проверка контрольных сумм (`SHA256SUMS.txt`)
```bash
(cd релиз/github-pages && grep -v 'INTROVERT-4.5.1.apk' SHA256SUMS.txt | shasum -a 256 -c -)
shasum -a 256 релиз/сборки/4.5.1/INTROVERT-4.5.1.apk
```
