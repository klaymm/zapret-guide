# Zapret2 для Windows - Discord и YouTube

В этом гайде описано, как настроить сборку Flowseal для Discord и YouTube на Windows 10 и 11 x64.

**Проверено 1 декабря 2026 года по сборке `2.0.0-rc2`.**

> [!IMPORTANT]
> Скачайте `zapret-discord-youtube-2.0.0-rc2.zip` или `zapret-discord-youtube-2.0.0-rc2.rar` из раздела Assets [релиза Flowseal 2.0.0-rc2](https://github.com/Flowseal/zapret-discord-youtube/releases/tag/2.0.0-rc2). Это предварительный релиз, по которому проверен гайд. [Предупреждение о поддельных сборках](https://github.com/Flowseal/zapret-discord-youtube/issues/1130)

<a name="yandex-browser"></a>

> [!IMPORTANT]
> **Яндекс Браузер и первый тест обхода.** Сначала откройте проблемную страницу в Firefox или Chrome с включённым DoH. Затем проверьте ту же страницу в Яндекс Браузере на той же сети. В #6083 V3nilla и Dronatar описали, как результаты проверки доступа и DNS различались между браузерами. Если результаты отличаются, сравните выбранных DNS-провайдеров. [Первичный отчёт #6083](https://github.com/Flowseal/zapret-discord-youtube/issues/6083) · [Обсуждение DNS #17186](https://github.com/Flowseal/zapret-discord-youtube/discussions/17186)
>
> **Как включить DoH в Яндекс Браузере.** Меню --> "Настройки" --> "Безопасность" --> "Защита соединения" --> "Использовать безопасный DNS-сервер". Можно сразу открыть `browser://protect`. Выберите поставщика из списка и откройте проблемную страницу заново. [Справка Яндекса](https://browser.yandex.ru/help/ru/security/dnscrypt)

## Разделы

- [Быстрый старт](#быстрый-старт) - скачать, распаковать и подобрать стратегию.
- [Установка и настройки сети](docs/SETUP.md) - глобальная очистка, DNS, прокси, сброс сети и управление службой.
- [Решение проблем](docs/TROUBLESHOOTING.md) - ошибки запуска, YouTube, Discord, SoundCloud, Modrinth, RuTracker и WinDivert.
- [Игры и Steam](docs/GAMES.md) - Game Filter, IPSet, пользовательские списки и поиск доменов.
- [Telegram и hosts](docs/TELEGRAM.md) - обновление официального блока для Discord и Telegram Web, прокси для Telegram Desktop.
- [Антивирус и VirusTotal](docs/VIRUSTOTAL.md) - проверка происхождения архива, SHA-256 и детектов.
- [Полезные ссылки](docs/LINKS.md) - справка, инструменты и обсуждения с решениями.

## Быстрый старт

- [ ] **Подготовьте старую установку.** Если на ПК уже был zapret, GoodbyeDPI или другой обход, сначала пройдите [глобальную очистку](docs/SETUP.md#глобальная-очистка). Там же описано, как сохранить свои списки перед обновлением.
- [ ] **Скачайте и распакуйте сборку Flowseal.** На странице релиза в `Assets` выберите готовый ZIP или RAR с именем `zapret-discord-youtube-...`. В свойствах ZIP нажмите "Разблокировать", если этот пункт есть, затем "Извлечь всё". Для RAR используйте архиватор с поддержкой RAR. Распакуйте сборку в постоянную папку, например `C:\zapret2`. Откройте папку, где лежат `service.bat`, `general.bat` и каталоги `bin`, `lua`, `lists` и `utils`. Проверьте, что в `bin` есть `winws2.exe`. Пункты меню сверены по сборке `2.0.0-rc2`. [Релизы Flowseal](https://github.com/Flowseal/zapret-discord-youtube/releases) · [Файлы проверенной сборки](https://github.com/Flowseal/zapret-discord-youtube/releases/expanded_assets/2.0.0-rc2) · [Как сверить SHA-256 архива](docs/VIRUSTOTAL.md#антивирус-и-virustotal)
- [ ] **Проведите диагностику.** Дважды нажмите `service.bat` и подтвердите запрос Windows. Введите соответсвующий номер для запуска диагностики. (Run Diagnostics)
- [ ] **Проверьте сеть и DNS.** Настройте [безопасный DNS](docs/SETUP.md#безопасный-dns). Для первой проверки используйте Chrome или Firefox. Если настраиваете Discord или Telegram Web, сразу добавьте [весь официальный блок hosts](docs/TELEGRAM.md#hosts-для-discord-и-telegram). Если раньше пользовались VPN или прокси, пройдите [проверку настроек сети](docs/SETUP.md#настройки-сети).
- [ ] **Подберите стратегию.** Откройте `service.bat` и подтвердите запрос Windows на права администратора. Можно начать с `general.bat`. Если хотите подобрать стратегию с помощью теста, сделайте это до установки службы. Если служба `zapret` уже установлена, запишите текущую стратегию и временно удалите службу через `2. Remove Services`. Затем выберите `12. Run Tests` --> `1. Standard tests (HTTP/ping)` --> `1. All configs` или `2. Selected configs` и запишите название из `Best config`. [Как читать результаты теста](docs/TROUBLESHOOTING.md#как-читать-результаты-теста)
- [ ] **При желании проверьте стратегию вручную.** Запустите выбранный BAT. Проверьте запуск и перемотку видео на YouTube или подключение к голосовому каналу Discord. [Остановите ручной запуск](docs/SETUP.md#как-выключить-и-включить-zapret) перед установкой службы.
- [ ] **Установите службу.** Выберите `1. Install Service` и введите номер выбранной стратегии. Если служба уже установлена и вы хотите сменить стратегию, используйте `1. Reinstall Service`. [Меню service.bat](https://github.com/Flowseal/zapret-discord-youtube/blob/2.0.0-rc2/service.bat#L60-L115)
- [ ] **Проверьте запуск службы.** Откройте `3. Check Status`. В меню должны быть название выбранной стратегии и строки `"zapret" service is RUNNING` и `Bypass (winws2.exe) is RUNNING`. Теперь окно `service.bat` можно закрыть. Windows будет запускать службу автоматически. [Код установки службы](https://github.com/Flowseal/zapret-discord-youtube/blob/2.0.0-rc2/service.bat#L316-L331)
- [ ] **Проверьте YouTube и Discord.** При запущенной службе откройте видео на YouTube и перемотайте его. В Discord проверьте вход в приложение и подключение к голосовому каналу. Если что-то не работает, откройте раздел [YouTube](docs/TROUBLESHOOTING.md#youtube) или [Discord](docs/TROUBLESHOOTING.md#discord). После смены стратегии повторите то же действие.
