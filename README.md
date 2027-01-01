<p align="center">
  <img src="assets/icon-512.png" alt="INTROVERT logo" width="96" height="96">
</p>

<h1 align="center">INTROVERT</h1>

<p align="center">
  Local Hi-Fi music player for Android (<code>com.introvert.hifi</code>).<br>
  Honest signal path, on-device Muse & Fuse, Cast without Google Services, zero ads.
</p>

<p align="center">
  <a href="https://github.com/introvert-hifi/introvert-hifi/releases/latest/download/INTROVERT-4.5.1.apk"><strong>Download APK 4.5.1 (113.88 MB)</strong></a> ·
  <a href="https://introvert-hifi.github.io/introvert-hifi/en/">Website (EN)</a> ·
  <a href="https://introvert-hifi.github.io/introvert-hifi/">Сайт (RU)</a> ·
  <a href="https://github.com/introvert-hifi/introvert-hifi/discussions">Discussions</a> ·
  <a href="SECURITY.md">Verify APK</a>
</p>

<p align="center">
  <img src="assets/phone-en/player.jpg" alt="Player" width="190">
  &nbsp;
  <img src="assets/phone-en/judge.jpg" alt="Signal Judge" width="190">
  &nbsp;
  <img src="assets/phone-en/sources.jpg" alt="Library and sources" width="190">
  &nbsp;
  <img src="assets/phone-en/vinyl.jpg" alt="Vinyl mode" width="190">
</p>

---

## English

**INTROVERT 4.5.1** is a free local Hi-Fi music player for Android built for your own collection on phone storage or a home server. No accounts, no ads, no tracking, no streaming catalog.

### Release 4.5.1
- **APK:** [`INTROVERT-4.5.1.apk`](https://github.com/introvert-hifi/introvert-hifi/releases/latest/download/INTROVERT-4.5.1.apk) (`113.88 MB`, `119,413,554` bytes — universal APK containing `libonnxruntime.so` for `arm64-v8a` `34.63 MB` & `armeabi-v7a` `24.60 MB`, plus bundled `Kim_Vocal_2_wfp16.onnx` `29.59 MB` compressed; the rest of the app is ~15–20 MB)
- **Requirements:** Android 10+, `arm64-v8a` and `armeabi-v7a`
- **Signing certificate:** `CN=INTROVERT HiFi`
- **SHA-256:** `224625ba29241f0b2f913c849fcc53e951dc27f34726f7b14fd81c5d4bd67d6a`
- **Updates:** Works with **Obtainium** via GitHub Releases.

### What is inside
- **Signal Judge:** shows source rate and actual output path rate separately, flags resampling, DSD to PCM conversion, and direct USB route when confirmed. Reports Bluetooth A2DP codec honestly as `UNKNOWN` (Android gates it behind `BLUETOOTH_PRIVILEGED`). Never claims fake or wireless bit-perfect.
- **Library X-Ray (Beta):** spectral audit for sharp cutoffs and upsampling with protection for natural high-frequency roll-off on vintage jazz, acoustic recordings, and vinyl rips. Includes album summary and shareable passport cards.
- **Muse & Nonstop:** on-device taste learning from real listens, skips, and repeats with the 2D Prism mood pad, Android Quick Settings tiles, and seamless transitions.
- **Fuse (experimental):** pair an instrumental from one track with a vocal from another right on the phone. In **v4.5.1**, the quantized `Kim_Vocal_2_wfp16.onnx` model (~32 MB) is bundled inside the APK (`assets/stemmix/`); builds without bundled weights download `Kim_Vocal_2.onnx` (~64 MB, SHA-256 verified) on tap. Heavy CPU and battery usage.
- **Cast, UPnP / OpenHome & NAS:** custom Google Cast implementation without Google Cast SDK, local ALAC to PCM decoding for picky renderers, plus WebDAV, SMB/CIFS, SFTP, and Subsonic/OpenSubsonic.
- **UI:** landscape layout, neutral obsidian Liquid Glass surfaces, 3D Prism cover transition, 9 launcher icons, and an opt-in "Show Folders in Library" toggle.

### How to verify the APK
See [`SECURITY.md`](SECURITY.md) for step-by-step `apksigner` and `SHA-256` verification instructions and [`THIRD_PARTY_LICENSES.txt`](THIRD_PARTY_LICENSES.txt) for bundled open-source notices.

### Links
- [Privacy Policy (EN)](en/privacy.html) · [Политика конфиденциальности (RU)](privacy.html)
- [GitHub Discussions](https://github.com/introvert-hifi/introvert-hifi/discussions) — phone + USB DAC reports and feedback
- [4PDA thread](https://4pda.to/forum/index.php?showtopic=1126272)
- Contact: `ruslanziga777@gmail.com`

---

## Русский

Бесплатный локальный Hi-Fi плеер **INTROVERT 4.5.1** для Android (`com.introvert.hifi`).
Рассчитан на собственную коллекцию на телефоне или домашнем сервере. Без аккаунта, рекламы, аналитики и навязанных рекомендаций.

### Актуальный релиз (4.5.1)
- **Файл APK:** [`INTROVERT-4.5.1.apk`](https://github.com/introvert-hifi/introvert-hifi/releases/latest/download/INTROVERT-4.5.1.apk) (`113.88 МБ`, `119 413 554` байт — универсальный APK: `libonnxruntime.so` для `arm64-v8a` `34.63 МБ` и `armeabi-v7a` `24.60 МБ`, встроенная модель `Kim_Vocal_2_wfp16.onnx` `29.59 МБ` в сжатом виде, остальное приложение ~15–20 МБ)
- **Требования:** Android 10+, `arm64-v8a` и `armeabi-v7a`
- **Подпись APK:** `CN=INTROVERT HiFi`
- **SHA-256 (`INTROVERT-4.5.1.apk`):** `224625ba29241f0b2f913c849fcc53e951dc27f34726f7b14fd81c5d4bd67d6a`
- **Тема на 4PDA:** [тема 1126272](https://4pda.to/forum/index.php?showtopic=1126272)

### Основные возможности 4.5.1
- **Судья тракта (Signal Judge):** раздельно показывает частоту исходника и тракта, ресемплинг, DSD -> PCM и прямой USB-маршрут. Кодек Bluetooth A2DP честно отображается как `UNKNOWN` (Android закрывает его правом `BLUETOOTH_PRIVILEGED`).
- **Рентген фонотеки (Beta):** спектральная проверка файлов с защитой естественного спада у старого джаза, акустики и винил-рипов, обзор по альбому и карточки-паспорта.
- **Муза и Нон-стоп:** локальный подбор волн с 2D-падом «Призма», плитки быстрых настроек и сведение треков без пауз на устройстве.
- **«Сплав» (тестовый режим):** сведение минуса одного трека и вокала другого на телефоне. В **4.5.1** квантованная модель `Kim_Vocal_2_wfp16.onnx` (~32 МБ) встроена в APK (`assets/stemmix/`); в сборках без встроенных весов предусмотрена разовая загрузка `Kim_Vocal_2.onnx` (~64 МБ, SHA-256) по кнопке. Повышенный расход CPU и батареи.
- **Cast и UPnP / OpenHome:** собственная реализация Google Cast без Google Cast SDK, локальное декодирование ALAC в PCM, WebDAV, SMB/CIFS, SFTP и Subsonic/OpenSubsonic.
- **Интерфейс:** альбомный режим, дымчатое стекло, 3D-переход обложки «Призма», 9 иконок лаунчера, опциональный тумблер «Показывать «Папки» в Медиатеке».

### Проверка подписи и контрольных сумм
Инструкция по проверке `CN=INTROVERT HiFi` и `SHA-256` находится в [`SECURITY.md`](SECURITY.md). Лицензии сторонних библиотек: [`THIRD_PARTY_LICENSES.txt`](THIRD_PARTY_LICENSES.txt).

```bash
(cd релиз/github-pages && grep -v 'INTROVERT-4.5.1.apk' SHA256SUMS.txt | shasum -a 256 -c -)
shasum -a 256 релиз/сборки/4.5.1/INTROVERT-4.5.1.apk
```
