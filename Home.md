# Farmstead NeoEssentials

Каноническая документация — сайт с поиском и таблицами, собранными из исходников:

**[shtanko-michael.github.io/NeoEssentials](https://shtanko-michael.github.io/NeoEssentials/)**

Эта вкладка Wiki — только оглавление. Таблицы команд, прав и конфигов сюда не копируются, чтобы не разъехаться с кодом.

В справочнике сейчас: **274** команд, **377** узлов прав, **763** ключей конфига в 12 файлах, **9** языков. На сайте клавиша `/` открывает поиск.

## Начало

- **[Обзор](https://shtanko-michael.github.io/NeoEssentials/)** — что это за форк и чем справочник отличается от апстрима ZeroG.
- **[Быстрый старт](https://shtanko-michael.github.io/NeoEssentials/quickstart/)** — установка, первые настройки и выдача прав.

## Последние изменения

- **[Защита платных зон](https://shtanko-michael.github.io/NeoEssentials/systems/teleportation/)** — если в RegionGuard у региона стоит `teleport-escape deny`, NeoEssentials не создаёт там `/sethome`, не выполняет TPA с посадкой в зоне и не даёт `/back` вернуться в неё. Настройка флага доступна только OP или с `regionguard.admin.flag.teleport-escape`.
- **[Команды без учёта регистра](https://shtanko-michael.github.io/NeoEssentials/systems/utility/)** — корневые команды NeoEssentials и их алиасы можно вводить как /HOME, /Home или /home; аргументы и подкоманды не меняются.
- **[Русская справка RegionGuard](https://shtanko-michael.github.io/NeoEssentials/systems/utility/)** — в /help каждая из 17 веток /rg показывает своё русское описание, включая claim, list и flag clear.
- **[Личные сообщения и TAB](https://shtanko-michael.github.io/NeoEssentials/quickstart/)** — /me — алиас личного сообщения; ники в базовых командах подсказываются по Tab.
- **[Сохранение /fly и /god](https://shtanko-michael.github.io/NeoEssentials/systems/utility/)** — включённые состояния сохраняются по UUID и возвращаются после входа при сохранённом праве.

## Справочник

- **[Все команды](https://shtanko-michael.github.io/NeoEssentials/commands/)** — синтаксис, алиасы и узел права, который мод проверяет на самом деле.
- **[Права](https://shtanko-michael.github.io/NeoEssentials/permissions/)** — каждый узел из реестра; при requireExplicitGrant defaultValue сам не грант.
- **[Конфигурация](https://shtanko-michael.github.io/NeoEssentials/config/)** — каждый ключ из JSON-файлов, которые мод кладёт на сервер.
- **[Локализация](https://shtanko-michael.github.io/NeoEssentials/localization/)** — покрытие встроенных языков и как задать язык сервера.

## Системы

- **[Экономика](https://shtanko-michael.github.io/NeoEssentials/systems/economy/)** — Балансы, переводы, /baltop, магазины на сундуках и NPC, Vault API.
- **[Телепортация](https://shtanko-michael.github.io/NeoEssentials/systems/teleportation/)** — Дома, варпы, /tpa, /back, случайная телепортация и точка спавна.
- **[Модерация](https://shtanko-michael.github.io/NeoEssentials/systems/moderation/)** — Баны, временные баны, IP-баны, кики, муты, тюрьма, ваниш и заморозка.
- **[Чат и сообщения](https://shtanko-michael.github.io/NeoEssentials/systems/chat/)** — Форматирование, приватные сообщения, почта, упоминания, градиенты и анимации.
- **[Каналы чата](https://shtanko-michael.github.io/NeoEssentials/systems/chat-channels/)** — Настройка каналов, права на них и ретрансляция в Discord.
- **[Discord-интеграция](https://shtanko-michael.github.io/NeoEssentials/systems/moderation-discord/)** — Мосты SDLink / Mc2Discord / DCIntegration, вебхуки без мода-моста, синхронизация ролей в группы прав.
- **[Аукцион](https://shtanko-michael.github.io/NeoEssentials/systems/auction/)** — Игроки выставляют предметы из руки, покупают через GUI и забирают непроданное из /ah expired.
- **[Киты](https://shtanko-michael.github.io/NeoEssentials/systems/kits/)** — Наборы предметов, кулдауны, лимиты использований и выдача другим игрокам.
- **[Предметы](https://shtanko-michael.github.io/NeoEssentials/systems/items/)** — Починка, зачарование, powertool, переименование, сжатие стеков и книги.
- **[Служебные команды](https://shtanko-michael.github.io/NeoEssentials/systems/utility/)** — Личное время и погода, эффекты, спавн мобов, /fly, /god, /heal и прочий повседневный инструментарий.
- **[АФК](https://shtanko-michael.github.io/NeoEssentials/systems/afk/)** — Автоматический АФК, кик по бездействию, индикатор в таблисте.
- **[Голограммы](https://shtanko-michael.github.io/NeoEssentials/systems/holograms/)** — Парящие анимированные тексты, вращение, покачивание, клик для торговли и плейсхолдеры.
- **[Скорборд](https://shtanko-michael.github.io/NeoEssentials/systems/scoreboard/)** — Боковая панель из конфига: условия показа, анимация строк, переопределения по группам и игрокам.
- **[Лидерборды](https://shtanko-michael.github.io/NeoEssentials/systems/leaderboard/)** — Рейтинговые доски по ванильной статистике, экономике и собственным очкам, с GUI и голограммами.
- **[Таблист](https://shtanko-michael.github.io/NeoEssentials/systems/tablist/)** — Анимированные шапка и подвал, hex-цвета, градиенты, сортировка по группам.
- **[Ящики](https://shtanko-michael.github.io/NeoEssentials/systems/crates/)** — Ящики с взвешенными наградами, ключи, физические блоки и анимация открытия.
- **[Votifier](https://shtanko-michael.github.io/NeoEssentials/systems/votifier/)** — Приём голосов с мониторингов по протоколам V1 (RSA) и V2 (NuVotifier).
- **[Система прав](https://shtanko-michael.github.io/NeoEssentials/systems/permissions/)** — Группы, префиксы, wildcard, LuckPerms/FTB. Поставка: явная выдача, registry-default не грант.
- **[Веб-панель](https://shtanko-michael.github.io/NeoEssentials/systems/dashboard/)** — Установка, вход, привязка аккаунта через Discord и внешний режим размещения.
- **[Подключение панели](https://shtanko-michael.github.io/NeoEssentials/systems/dashboard-connectivity/)** — Внутренний и внешний режимы, webDashboard.mode и разбор проблем со связью.
- **[Локализация](https://shtanko-michael.github.io/NeoEssentials/systems/localization/)** — Выбор языка сервера, свои переводы и переопределение отдельных строк.
- **[Хранилище](https://shtanko-michael.github.io/NeoEssentials/systems/storage/)** — Подключаемые бэкенды JSON, YAML, SQLite и MySQL для всех данных мода.
- **[Разделённые конфиги](https://shtanko-michael.github.io/NeoEssentials/systems/split-configs/)** — Разбиение config.json на файлы по системам, проверка, ремонт и миграция.
- **[Логирование](https://shtanko-michael.github.io/NeoEssentials/systems/logging/)** — Пер-подсистемные переключатели normal/debug, категории и logs/debug.log.
- **[API и плейсхолдеры](https://shtanko-michael.github.io/NeoEssentials/systems/api/)** — PlaceholderAPI, Vault, LeaderboardAPI и REST-эндпоинты для сторонних модов.

## Помощь

- **[Известные проблемы](https://shtanko-michael.github.io/NeoEssentials/troubleshooting/)** — симптом, причина и что с этим делать — по всем системам.

---

Форк для [Farmstead Minecraft](https://farmsteadminecraft.online). Не путать с апстримом [ZeroG NeoEssentials](https://github.com/ZeroG-Network-PTY-LTD/NeoEssentials).
