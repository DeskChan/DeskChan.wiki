### Уведомления

| Имя | Тип аргумента | Краткое описание |
|-|-|-|
| core-events:plugin-load | String | Загружен новый плагин |
| core-events:plugin-unload | String | Выгружен плагин |

### Функции

| Имя | Параметр | Ответ | Краткое описание |
|-|-|-|-|
| [core:register-alternative](#register-alternative) | Map | Нет | Регистрация альтернативы |
| [core:register-alternatives](#register-alternatives) | List | Нет | Регистрация альтернатив |
| [core:unregister-alternative](#unregister-alternative) | Map | Нет | Дерегистрация альтернативы |
| core:change-alternative-priority | Map | Нет | Смена приоритета альтернативы |
| core:query-alternatives-map | Нет | Да | Получение списка альтернатив |
||
| core:add-command | Map | Нет | Регистрация команды |
| core:remove-command | String | Нет | Дерегистрация команды |
| core:add-event | Map | Нет | Регистрация события |
| core:remove-event | String | Нет | Дерегистрация события |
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

## Описание

### <a name="register-alternative"></a>core:register-alternative
#### Данные: Map<String, Object>

    srcTag: String
    dstTag: String
    priority: Integer

Регистрирует новую альтернативу dstTag для тега srcTag с приоритетом priority. Плагин core подписывается на srcTag. При поступлении сообщения оно будет перенаправлено на srcTag (при этом отправитель останется таким как был, а не изменится на core). Если существует несколько альтернатив для srcTag, то будет выбрана та, которая имеет наибольшее числовое значение приоритета.

Плагин core запоминает id плагина, который зарегистрировал альтернативу. При его выгрузке все альтернативы, которые он зарегистрировал, будут удалены.

---
### <a name="register-alternative"></a>core:register-alternatives
#### Данные: List<Map<String, Object>>

Аналогично команде выше, только регистрируется список альтернатив.

---
### <a name="unregister-alternative"></a>core:unregister-alternative
#### Данные: Map<String, Object>

    srcTag: String
    dstTag: String

Удаление альтернативы dstTag для тега srcTag. Альтернатива будет удалена только если данное сообщение отправлено тем же плагином, что и зарегистрировал данную альтернативу.

---
### <a name="change-alternative-priority"></a>core:change-alternative-priority
#### Данные: Map<String, Object>

    srcTag: String
    dstTag: String
    priority: Integer

Изменяет числовое значение приоритета для альтернативы dstTag для тега srcTag. Изменить приоритет альтернативы может любой плагин, а не только тот, который её зарегистрировал.

В нормальных условиях изменять приоритет альтернативы следует только по запросу пользователя.

---
### <a name="query-alternatives-map"></a>core:query-alternatives-map
#### Данные: Нет
#### Ответное сообщение: Map<String, Object>

    seq: Object
    map:  Map<String, Object>
        Ключи: srcTag
        Значения: Map<String, Object>
            tag: String (dstTag)
            priority: Integer
            plugin: String (id плагина)

Служит для запроса списка всех зарегистрированных альтернатив. Полезно для предоставления пользователю возможности настройки приоритетов.

Тег ответного сообщения соответствует идентификатору плагина, пославшего запрос. seq в ответном сообщении равен seq в запросе.

---
### <a name="add-command"></a>core:add-command
#### Данные: Map<String, Object>

    tag: String
    Любые данные

Регистрирует новую команду, которую можно вызвать по tag. Все пересылаемые данные сохранятся и будут переданы всем событиям, на которые будет подписана команда.

---
### <a name="remove-command"></a>core:remove-command
#### Данные: Map<String, Object>

    tag: String

Дерегистрирует команду, которую можно вызвать по tag. Сами связи между событиями и вашей командой стёрты не будут, но события, на которые подписана дерегистрированной команда, не будут получать информацию о ней.

---
### <a name="add-event"></a>core:add-event
#### Данные: Map<String, Object>

    tag: String

Регистрирует новое событие, на которое можно подписаться по tag.

---
### <a name="remove-event"></a>core:remove-event
#### Данные: Map<String, Object>

    tag: String

Дерегистрирует событие, на которое можно подписаться по tag. Сами связи между событиями и вашей командой стёрты не будут, но при попытке получить подписанные на дерегистрированное событие команды произойдёт ошибка.

