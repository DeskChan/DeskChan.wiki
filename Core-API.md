### Уведомления

| Имя | Тип аргумента | Содержание аргумента | Краткое описание |
|-|-|-|-|
| core-events:plugin-load | String | id: String  | Загружен новый плагин |
| core-events:plugin-unload | String | id: String  | Выгружен плагин |

### Функции

| Имя | Тип аргумента | Содержание аргумента | Ответ | Краткое описание |
|-|-|-|-|-|
| core:register-alternative | Map | srcTag: String<br>dstTag: String<br>priority: Integer | Нет | Регистрация альтернативы |
| core:add-command | Map | tag: String<br>Любые данные | Нет | Регистрация команды |
| core:add-event | Map | tag: String<br>Любые данные | Нет | Регистрация события |
| core:remove-event | Map | tag: String | Нет | Дерегистрация события |
| core:set-event-link | Map | eventName: String<br>commandName: String<br>rule: String<br>msgTag: Object | Нет | Указание связи событие-команда |
| core:remove-command | Map | eventName: String<br>commandName: String | Нет | Удаление связи событие-команда |