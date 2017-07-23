### Уведомления

| Имя | Тип аргумента | Содержание аргумента | Краткое описание |
|-|-|-|-|
| core-events:plugin-load | String | id: String  | Загружен новый плагин |
| core-events:plugin-unload | String | id: String  | Выгружен плагин |

### Функции

| Имя | Тип аргумента | Содержание аргумента | Возвращает ответ | Краткое описание |
|-|-|-|-|-|
| <span style="color:blue">core:register-alternative</span> | Map | srcTag: String<br>dstTag: String<br>priority: Integer | Нет | Регистрация альтернативы |
| core:add-command | Map | tag: String<br>Любые данные | Нет | Регистрация команды |
| core:add-event | Map | tag: String<br>Любые данные | Нет | Регистрация события |
| core:remove-event | Map | tag: String | Нет | Дерегистрация события |
| core:remove-command | Map | tag: String | Нет | Дерегистрация команды |
