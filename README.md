# Lounge

Неофициальный клиент Apple Music для Google TV и Android TV. Не связан с Apple и не одобрен ею. Нужна своя подписка Apple Music.
[English below](#english)

## Установка прямо на телевизоре

Компьютер не нужен. Подходит Google TV и Android TV на Android 10 и новее.

1. Откройте на телевизоре Google Play и установите **Downloader** (разработчик AFTVnews).
2. Разрешите ему установку приложений: «Настройки → Приложения → Безопасность и ограничения → Неизвестные источники → Downloader».
   Если такого пункта нет: «Настройки → Система → О устройстве», семь раз нажмите на номер сборки и вернитесь в настройки приложений.
3. Откройте Downloader и введите в строку адреса:
   `github.com/chillingmoscow/lounge-tv/releases/latest/download/lounge.apk`
4. Нажмите «Установить», откройте Lounge и войдите в свой Apple ID.

Дальше приложение само предложит новую версию. В первый раз Android спросит разрешение на установку уже для Lounge.

## Что стоит знать

- Вход происходит на странице самой Apple внутри приложения.
- Приложение неофициальное: оно может перестать работать после изменений у Apple.
- Для поиска текстов и переводов название трека, исполнитель и строки песни отправляются сторонним сервисам.
- Настройки Dolby Atmos и Lossless выключены по умолчанию. Они включают отдельный плеер, который обращается к закрытым адресам Apple; с ними выше риск поломок и проблем с аккаунтом.

## English

An unofficial Apple Music client for Google TV and Android TV (Android 10+). Not affiliated with or endorsed by Apple. You need your own Apple Music subscription.

Install from the TV itself: get **Downloader** (by AFTVnews) from Google Play, allow it to install unknown apps in the TV settings, open
`github.com/chillingmoscow/lounge-tv/releases/latest/download/lounge.apk` in it, and install. The app offers its own updates.

The app is unofficial and may stop working when Apple changes things. To find lyrics and translations it sends the track title, artist and lyric lines to third-party services. The Dolby Atmos and Lossless settings are off by default: they use a separate player calling Apple's private endpoints, with a higher risk of breakage and account trouble.

## Credits

A modified version of [encore](https://github.com/chris-elric/apple-music-android-tv), based on AMTV by megarohas. MIT License, see `LICENSE` and `NOTICE`.
