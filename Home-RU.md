# Oxygen

_Актуально для Oxygen 0.11_

Oxygen это набор модификаций для клиента и сервера, добавляющий множество расширений для многопользовательской игры, 
а так же инструменты для создания экономики и различных активностей, вдохновлённый функционалом MMORPG игор. Ключевой особенностью является использование полноценных графических интерфейсов. Проект содержит встроенную систему привилегий для настройки разрешений для игроков. 

Проект состоит из отдельных модификаций (модулей), использующих общее API. На данный момент доступны модули:

- [Daily Rewards](https://github.com/AustereTony-MCMods/Oxygen-Daily-Rewards/wiki/Home-RU)

- Exchange

- Friends List

- Groups

- Interaction

- [Mail](https://github.com/AustereTony-MCMods/Oxygen-Mail/wiki/Home-RU)

- Menu

- [Merchants](https://github.com/AustereTony-MCMods/Oxygen-Merchants/wiki/Home-RU)

- Player Interaction

- Players List

- [Shop](https://github.com/AustereTony-MCMods/Oxygen-Shop/wiki/Home-RU)

- [Store](https://github.com/AustereTony-MCMods/Oxygen-Store/wiki/Home-RU)

- [Teleportation](https://github.com/AustereTony-MCMods/Oxygen-Teleportation/wiki/Home-RU)

- [Trade](https://github.com/AustereTony-MCMods/Oxygen-Trade/wiki/Home-RU)

**Аддоны:**

- Currency Providers

[Oxygen Core](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Core-RU) содержит API проекта и требуется для всех модулей.

Все данные Oxygen хранятся в отдельной директории и не могут повредить данные игроков или сервера.

### Конфигурация

Информация: [ссылка](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Configuration-RU)

### Экономика

Для реализации экономики проект содержит собственную систему виртуальной валюты, позволяющую использовать несколько цифровых валют одновременно. По умолчанию Oxygen добавляет три виртуальные валюты: coins [index 0], shards [1] и vouchers [2]. Валюта coins является базовой и используется во всех модулях. Дополнительная валюта может быть использована только в некоторых модулях. 

Существует возможность подключения новой валюты или замены существующей из других модификаций с помощью Currency Providers. 

На данный момент доступна поддержка валют:

- Grand Econony (EnderPay, Forge Essentials, Sponge, Vault)

- FSMM

- FTB Money

- Legend of Zelda Mod

Графические интерфейсы содержат виджеты валют: иконка, тултип с названием. Эти свойства могут быть изменены через 
файлы настроек соответствующей валюты.

Информация: [ссылка](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Economy-RU)

### Привилегии

Система привилегий позволяет задавать игрокам роли с определённым набором привилегий и форматированием чата. Роли имеют приоритет, который используется для разрешения конфликтов привилегий а так же форматирования чата. Каждый игрок 
может иметь до 5 ролей. Роли отображаются при наведении курсора на ник игрока в любом меню.

Доступна функция переключения активного форматирования чата при наличии у игрока нескольких ролей. Можно активировать в конфигах.

Просмотр информации по своим привилегиям и управление ими (для операторов) доступно через специальное меню.

Настройка параметров так же возможна глобально через конфигурационные файлы или привилегии по умолчанию.

Информация: [ссылка](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Privilege-System-RU)

### Пресеты

Пресеты это система дополнительных настроек с автоматической синхронизацией при подключении клиента.

Существующие пресеты:

- [Категории Предметов](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Item-Categories-RU)

## Навигация

**[Чёрные Списки Предметов](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Item-Blacklists-RU)**