### Уведомления

| Имя | Тип аргумента | Краткое описание |
|-|-|-|
| [core-events:plugin-load](#plugin-load) | String | Загружен новый плагин |
| [core-events:plugin-unload](#plugin-unload) | String | Выгружен плагин |
| [core-events:loading-complete](#loading-complete) | Нет | Все плагины загружены в программу |
| [core:update-links](#update-links) | List | Изменился список команд, подписанных на событие |

### Функции

| Имя | Параметр | Ответ | Краткое описание |
|-|-|-|-|
| [core:register-alternative](#register-alternative) | Map | Нет | Регистрация альтернативы |
| [core:register-alternatives](#register-alternatives) | List | Нет | Регистрация альтернатив |
| [core:unregister-alternative](#unregister-alternative) | Map | Нет | Дерегистрация альтернативы |
| [core:change-alternative-priority](#change-alternative-priority) | Map | Нет | Смена приоритета альтернативы |
| [core:query-alternatives-map](#query-alternatives-map) | Нет | Да | Получение списка альтернатив |
||
| [core:add-command](#add-command) | Map | Нет | Регистрация команды |
| [core:remove-command](#remove-command) | String | Нет | Дерегистрация команды |
| [core:add-event](#add-event) | Map | Нет | Регистрация события |
| [core:remove-event](#remove-event) | String | Нет | Дерегистрация события |
| [core:set-event-link](#set-event-link) | Map | Нет | Указание связи событие-команда |
| [core:remove-event-link](#remove-event-link) | Map | Нет | Удаление связи событие-команда |
| [core:get-commands-match](#get-commands-match) | Map | Да | Получение списка подписанных на событий команд |
||
| [core:create-pipe](#create-pipe) | String | Нет | Создание конвейера |
| [core:append-pipe-stage](#append-pipe-stage) | Map | Нет | Присоединение к конвейеру снизу |
| [core:prepend-pipe-stage](#prepend-pipe-stage) | Map | Нет | Присоединение к конвейеру сверху |
| [core:remove-pipe-stage](#remove-pipe-stage) | Map | Нет | Отсоединение от конвейера |
| [core:destroy-pipe](#destroy-pipe) | String | Нет | Удаление конвейера |
||
| [core-utils:notify-after-delay](#notify-after-delay) | Map | Да | Таймер |
| [core-utils:distribute-resources](#distribute-resources) | String | Нет | Распределить ресурсы из списка ресурсов |
| [core:get-plugin-data-dir](#get-plugin-data-dir) | Нет | Да | Получение каталога данных плагина |
| [core:quit](#quit) | Integer | Нет | Безусловное завершение работы |

## Описание

### <a name="plugin-load"></a>core-events:plugin-load
#### Данные: String

    id плагина

Посылается ядром каждый раз, когда загружается новый плагин.

Это не обычное сообщение. При подписке на него подписчику сразу же будут присланы сообщения на каждый уже загруженный плагин. Таким образом вы можете узнать начальный список плагинов.

---
### <a name="plugin-unload"></a>core-events:plugin-unload
#### Данные: String

    id плагина

Посылается ядром каждый раз, когда выгружается какой-нибудь плагин.

---
### <a name="loading-complete"></a>core-events:loading-complete
#### Данные: Нет

Посылается ядром единожды, когда произведена начальная загрузка программы.

---
### <a name="update-links"></a>core:update-links
#### Данные: List<Map>

    tag: String
    rule: String
    msgData: Object

Посылается каждый раз, когда обновляется список подписанных на событие команд. Отправляется не напрямую, а с добавлением тега, например для события speech:get список подписанных команд будет отправлен на core:update-links:speech:get.

---
### <a name="register-alternative"></a>core:register-alternative
#### Данные: Map<String, Object>

    srcTag: String
    dstTag: String
    priority: Integer

Регистрирует новую альтернативу dstTag для тега srcTag с приоритетом priority. Плагин core подписывается на srcTag. При поступлении сообщения оно будет перенаправлено на srcTag (при этом отправитель останется таким как был, а не изменится на core). Если существует несколько альтернатив для srcTag, то будет выбрана та, которая имеет наибольшее числовое значение приоритета.

Плагин core запоминает id плагина, который зарегистрировал альтернативу. При его выгрузке все альтернативы, которые он зарегистрировал, будут удалены.

---
### <a name="register-alternatives"></a>core:register-alternatives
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

---
### <a name="set-event-link"></a>core:set-event-link
#### Данные: Map<String, Object>

    eventName: String
    commandName: String
    rule: String (опционально)
    msgData: Object (опционально)
    isDefault: Boolean (опционально)

Подписывает команду commandName на событие eventName. Если rule не указано, то команда будет вызвана безусловно. Если указано msgData, то msgData будет передано в команду при вызове. Если не указано isDefault, то подписка будет подпиской по умолчанию, то есть неудаляемой.

---
### <a name="remove-event-link"></a>core:remove-set-event-link
#### Данные: Map<String, Object>

    eventName: String
    commandName: String

Удаляет подписку команды commandName на событие eventName.

---
### <a name="get-commands-match"></a>core:get-commands-match
#### Данные: Map<String, Object>

    eventName: String

#### Ответное сообщение: Map<String, Object>

    commands: Map<String, Object>
        Ключи: названия команд
        Значения: Map<String, Object>
            rule: String (опционально)
            msgData: Object (опционально)

Запрашивает список подписанных на событие eventName команд. В качестве ответа получает список команды-параметры. Если для команды не указано rule, подразумевается, что команду нужно вызвать безусловно, иначе там лежат правила, по которым вы сами должны определить, вызывать ли команду или нет. Если для команды указано поле msgData, то значение этого поля нужно отправить команде вместе с вызовом. Все команды вы должны вызвать вручную.

---
### <a name="create-pipe"></a>core:create-pipe
#### Данные: String

    Имя пайпа

Создаёт пайп (конвейер) с указанным именем. После этого ядро подписывается на указанный тег и реализует некоторую логику.

---
### <a name="append-pipe-stage"></a>core:append-pipe-stage
#### Данные: Map<String, Object>

    pipe: String
    tag: String

Добавляет тег tag в конец конвейера pipe. Теперь вы обязаны слушать тег tag и пересылать данные каждого сообщения с тегом pipe. При этом данные всегда имеют тип Map<String, Object> и вы можете менять любые его ключи кроме seq и pipeReplyTo.

---
### <a name="prepend-pipe-stage"></a>core:prepend-pipe-stage
#### Данные: Map<String, Object>

    pipe: String
    tag: String
        
Добавляет тег tag в начало конвейера pipe. Требования те же, что и для core:append-pipe-stage.

---
### <a name="remove-pipe-stage"></a>core:remove-pipe-stage
#### Данные: Map<String, Object>

    pipe: String
    tag: String

Удаляет тег tag из конвейера pipe. Теперь вы не обязаны слушать тег tag. Также теги автоматически удаляются из конвейера при выгрузке плагина, который их добавил. Удалить тег из конвейера может только тот плагин, который его туда добавил.

---
### <a name="destroy-pipe"></a>core:destroy-pipe
#### Данные: String

    Имя пайпа

Уничтожает указанный пайп. Пайп должен быть создан тем же плагином, что и уничтожает его. При выгрузке плагина все созданные им пайпы уничтожаются автоматически.

---
### <a name="notify-after-delay"></a>core-utils:notify-after-delay
#### Данные: Map<String, Object>

    delay: int или long (опционален)
    
#### Ответное сообщение: Map<String, Object>

    seq: Object

Вместо использования стандартных Java-таймеров или таймеров, предоставляемых различными тулкитами, рекомендуется
пользоваться этим сообщением, которое использует самый эффективный способ, доступный в текущей среде.

Спустя delay миллисекунд после отправки сообщения будет вызвана callback-функция, передаваемая третьим параметром
метода sendMessage. Ей будет передан тот же seq, что и при вызове.

Если указать seq тайматута, который уже идёт, то он будет перезапущен с новым временем. Если время не указано или отрицительное (по умолчанию delay равен -1), то таймаут будет отменён.

---
### <a name="distribute-resources"></a>core-utils:distribute-resources
#### Данные: String

    Путь до файла-инструкции

Распределяет ресурсы согласно файлу-инструкции. Подробнее в статье "Пакеты ресурсов".

---
### <a name="get-plugin-data-dir"></a>core:get-plugin-data-dir
#### Данные: Нет
#### Ответное сообщение: Map<String, Object>

    path: String

Позволяет плагину получить путь к каталогу, который ему рекомендуется использовать для сохранения своих настроек.

Тег ответного сообщения соответствует идентификатору плагина, пославшего запрос. seq в ответном сообщении равен seq в запросе.

---
### <a name="quit"></a>core:quit
#### Данные: Integer

    время задержки в мс

Инициирует завершение приложения. Все плагины будут выгружены. Отменить завершение приложения штатными средствами нельзя. Если указано время задержки, то выход произойдёт через некоторое время, иначе если данные=null, то выход произойдёт сразу.
