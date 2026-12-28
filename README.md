# INTROVERT

Автономная страница загрузок **INTROVERT 4.5.1** для Android (`com.introvert.hifi`).
Страница рассчитана на публикацию через GitHub Pages и раздачу релизного APK через GitHub Releases без собственных серверов и внешних CDN.

## Актуальный релиз (4.5.1)

- **Файл APK:** `INTROVERT-4.5.1.apk` (`113.88 МБ`, `119 413 554` байт)
- **Требования:** Android 10+, `arm64-v8a` и `armeabi-v7a`
- **Модель распространения:** бесплатно, без рекламы, подписок и аналитики
- **Подпись APK:** `CN=INTROVERT HiFi`
- **SHA-256 (`INTROVERT-4.5.1.apk`):** `224625ba29241f0b2f913c849fcc53e951dc27f34726f7b14fd81c5d4bd67d6a`
- **Тема на 4PDA:** [тема 1126272](https://4pda.to/forum/index.php?showtopic=1126272)

## Настройка под GitHub Pages и GitHub Releases

1. Опубликуйте каталог `релиз/github-pages/` в корне ветки или директории GitHub Pages (`index.html`, `privacy.html`, `SHA256SUMS.txt`, `assets/`).
2. Прикрепите `INTROVERT-4.5.1.apk` к GitHub Release с именем файла `INTROVERT-4.5.1.apk`.
3. По умолчанию кнопки скачивания в `index.html` ведут на тему проекта на 4PDA. Когда страница размещена на `<owner>.github.io/<repo>/`, скрипт автоматически перенаправляет ссылки `[data-apk-download]` на `https://github.com/<owner>/<repo>/releases/latest/download/INTROVERT-4.5.1.apk` и открывает ссылку `[data-releases-link]` на `https://github.com/<owner>/<repo>/releases/latest`.
4. Для кастомного домена или корневого сайта `<owner>.github.io/` укажите репозиторий явно в `index.html`:
   ```html
   <meta name="github-repo" content="owner/repo">
   ```

## Проверка контрольных сумм (`SHA256SUMS.txt`)

`SHA256SUMS.txt` содержит хэш `INTROVERT-4.5.1.apk` (сам APK прикладывается к GitHub Release и лежит в `релиз/сборки/4.5.1/`) и контрольные суммы всех файлов сайта:

```bash
# Проверка файлов и ассетов страницы
(cd релиз/github-pages && grep -v 'INTROVERT-4.5.1.apk' SHA256SUMS.txt | shasum -a 256 -c -)

# Сверка релизного APK с эталоном из SHA256SUMS.txt
shasum -a 256 релиз/сборки/4.5.1/INTROVERT-4.5.1.apk
```

## Состав ассетов

- `assets/fonts/`: локальные шрифты `Geist` (`regular`, `medium`, `semibold`, `bold`) и `JetBrains Mono`.
- `assets/welcome/`: 11 3D-иллюстраций (`512x512` RGBA PNG) для интерактивного 9-слайдового знакомства.
- `assets/phone/`: 8 скриншотов реального приложения (`600x1300` JPEG): `player`, `home`, `judge`, `vinyl`, `shelf`, `nonstop`, `muse`, `splav`.
- `assets/icons/`: 9 адаптивных иконок лаунчера (`192x192` RGBA PNG).
- `assets/icon-512.png`: основная иконка приложения (`512x512` PNG).

## Основные возможности 4.5.1

- **Судья тракта (Signal Judge):** раздельно показывает частоту исходника и тракта, ресемплинг, DSD -> PCM, активный Bluetooth-кодек и прямой USB-маршрут.
- **Рентген фонотеки (Beta):** спектральная проверка файлов с защитой естественного спада у старого джаза, акустики и винил-рипов, обзор по альбому и карточки-паспорта.
- **Муза и Нон-стоп:** локальный подбор волн с 2D-падом «Призма», плитки быстрых настроек и сведение треков без пауз на устройстве.
- **«Сплав» (тестовый режим):** сведение минуса одного трека и вокала другого на телефоне (требуется разовая загрузка локальной модели ~64 МБ по кнопке; повышенный расход CPU и батареи).
- **Cast и UPnP / OpenHome:** собственная реализация Google Cast без Google Cast SDK, локальное декодирование ALAC в PCM, WebDAV, SMB/CIFS, SFTP и Subsonic/OpenSubsonic.
- **Интерфейс:** альбомный режим, дымчатое стекло, 3D-переход обложки «Призма», 9 иконок лаунчера, опциональный тумблер «Показывать «Папки» в Медиатеке».

## Ссылки

- Политика конфиденциальности: `privacy.html`
- Тема на 4PDA: [https://4pda.to/forum/index.php?showtopic=1126272](https://4pda.to/forum/index.php?showtopic=1126272)
- Почта: `ruslanziga777@gmail.com`
