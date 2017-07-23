### Уведомления

| Имя | Тип аргумента | Краткое описание |
|-|-|-|
| core-events:plugin-load | String | Загружен новый плагин |
| core-events:plugin-unload | String | Выгружен плагин |

### Функции

| Имя | Параметр | Ответ | Краткое описание |
|-|-|-|-|
| core:register-alternative | Map | Нет | Регистрация альтернативы |
| core:register-alternatives | List | Нет | Регистрация альтернатив |
| core:unregister-alternative | Map | Нет | Дерегистрация альтернативы |
| core:change-alternative-priority | Map | Нет | Смена приоритета альтернативы |
| core:query-alternatives-map | Нет | Да | Получение списка альтернатив |
||
| core:add-command | Map | Нет | Регистрация команды |
| core:add-event | Map | Нет | Регистрация события |
| core:remove-event | Map | Нет | Дерегистрация события |
| core:set-event-link | Map | Нет | Указание связи событие-команда |
| core:remove-event-link | Map | Нет | Удаление связи событие-команда |
| core:get-commands-match | Map | Да | Получение списка подписанных на событий команд |
||
| core:create-pipe | String | Нет | Создание конвейера |
| core:append-pipe-stage | Map | Нет | Присоединение к конвейеру снизу |
| core:prepend-pipe-stage | Map | Нет | Присоединение к конвейеру сверху |
| core:remove-pipe-stage | Map | Нет | Отсоединение от конвейера |
| core:destroy-pipe | String | Нет | Удаление конвейера |
||
| core-utils:notify-after-delay | Map | Да | Таймер |
| core-utils:distribute-resources | String | Да | Распределить ресурсы из списка ресурсов |
| core:get-plugin-data-dir | Нет | Да | Получение каталога данных плагина |
| core:quit | Нет | Нет | Безусловное завершение работы |
