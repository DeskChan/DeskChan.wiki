### Уведомления

| Name<br>Имя | Passed data<br>Передаваемые данные | Description<br>Краткое описание |
|-|-|-|
| [core-events:plugin-load](#plugin-load) | String | Загружен новый плагин |
| [core-events:plugin-unload](#plugin-unload) | String | Выгружен плагин |
| [core-events:loading-complete](#loading-complete) | - | Все плагины загружены в программу |
| [core-events:log](#log) | Map | Плагин отправил данные для вывода в лог |
| [core-events:error](#error) | Map | Плагин отправил данные о возникшей внутри него ошибке |
| [core:update-links](#update-links) | List | Изменился список команд, подписанных на событие |

### Функции

| Name<br>Имя | Argument type<br>Тип аргумента | Returns answer?<br>Возвращает ответ? | Description<br>Краткое описание |
|-|-|-|-|
| [core:register-alternative](#register-alternative) | Map | Х | Регистрация альтернативы |
| [core:register-alternatives](#register-alternatives) | List | Х | Регистрация альтернатив |
| [core:unregister-alternative](#unregister-alternative) | Map | Х | Дерегистрация альтернативы |
| [core:change-alternative-priority](#change-alternative-priority) | Map | Х | Смена приоритета альтернативы |
| [core:query-alternatives-map](#query-alternatives-map) | - | ✓ | Получение списка альтернатив |
||
| [core:add-command](#add-command) | Map | Х | Регистрация команды |
| [core:remove-command](#remove-command) | String | Х | Дерегистрация команды |
| [core:add-event](#add-event) | Map | Х | Регистрация события |
| [core:remove-event](#remove-event) | String | Х | Дерегистрация события |
| [core:set-event-link](#set-event-link) | Map | Х | Указание связи событие-команда |
| [core:remove-event-link](#remove-event-link) | Map | Х | Удаление связи событие-команда |
| [core:get-commands-match](#get-commands-match) | Map | ✓ | Получение списка подписанных на событий команд |
||
| [core:set-language](#set-language) | String | Х | Сменить язык |
| [core:save-all-properties](#save-all-properties) | - | Х | Запросить плагины сохранить все их опции |
| [core-utils:notify-after-delay](#notify-after-delay) | Map | ✓ | Таймер |
| [core-utils:distribute-resources](#distribute-resources) | String | Х | Распределить ресурсы из списка ресурсов |
| [core:quit](#quit) | Integer | Х | Безусловное завершение работы |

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
### <a name="log"></a>core-events:log
#### Данные: Map
    
    level: String (?)
    message: String

Плагин отправил сообщения для вывода в консоль. Сообщение может быть сопровождено уровнем логгирования.

---
### <a name="error"></a>core-events:error
#### Данные: Map
    
    class: String
    message: String
    stacktrace: List<String>

Плагин отправил возникшую в нём ошибку.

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

Тег ответного сообщения соответствует идентификатору плагина, пославшего запрос.

---
### <a name="add-command"></a>core:add-command
#### Данные: Map<String, Object>

    tag: String
    info: String (?)
    msgInfo: String or Map of (String -> String) (?)

Регистрирует новую команду, которую можно вызвать по tag.

info - информация о том, что делает команда.
msgInfo - информация о данных, которые требует команда. Если это String, то будет указано, что команда принимает всего один параметр, в случае Map указываются название и информация о каждом аргументе, которые требует команда.

Информация, указанная при регистрации команды - справочная. Вы можете скрыть определённые возможности или не указывать ничего, это не ограничит вас в возможностях.

---
### <a name="remove-command"></a>core:remove-command
#### Данные: Map<String, Object>

    tag: String

Дерегистрирует команду, которую можно вызвать по tag. Сами связи между событиями и вашей командой стёрты не будут, но события, на которые подписана дерегистрированной команда, не будут получать информацию о ней.

---
### <a name="add-event"></a>core:add-event
#### Данные: Map<String, Object>

    tag: String
    info: String  (?)
    ruleInfo: String  (?)

Регистрирует новое событие, которое будет отсылаться от имени tag.

info - информация о том, когда вызывается событие.
msgInfo - информация о данных, которые требуются событию. В случае отсутствия будет указано, что событие вызывает всех подписантов безусловно.

Информация, указанная при регистрации события - справочная. Вы можете скрыть определённые возможности или не указывать ничего, это не ограничит вас в возможностях.

В дальнейшем информация о подписантах будет отправляться на тэг "core:update-links:"+tag.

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
    rule: String (?)
    msgData: Object (?)
    isDefault: Boolean (?)

Подписывает команду commandName на событие eventName. Если rule не указано, то команда будет вызвана безусловно. Если указано msgData, то msgData будет передано в команду при вызове. Если не указано isDefault, то подписка будет подпиской по умолчанию, то есть неудаляемой (её можно будет лишь скрыть, но при перезагрузке связок она появится снова).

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
            tag: String
            rule: String (?)
            msgData: Object (?)

Запрашивает список подписанных на событие eventName команд. В качестве ответа получает список команды-параметры. Если для команды не указано rule, подразумевается, что команду нужно вызвать безусловно, иначе там лежат правила, по которым вы сами должны определить, вызывать ли команду или нет. Если для команды указано поле msgData, то значение этого поля нужно отправить команде вместе с вызовом. Все команды вы должны вызвать вручную.

---
### <a name="set-language"></a>core:set-language
#### Данные: String

    Ключ языка (2 буквы в нижнем регистре)

Выставляет язык программу и сохраняет выбор.

---
### <a name="notify-after-delay"></a>core-utils:notify-after-delay
#### Данные: Map<String, Object>

    delay: Long
    cancel: Integer (?)
    

ВНИМАНИЕ: Пользуйтесь PluginProxy.setTimer вместо этого события.

Вместо использования стандартных Java-таймеров или таймеров, предоставляемых различными тулкитами, для таймеров в DeskChan используется это сообщение, которое использует самый эффективный способ, доступный в текущей среде.

После вызова этой функции вам вернётся идентификатор таймера. Вы можете им воспользоваться, чтобы отменить таймер.

Спустя delay миллисекунд после отправки сообщения будет вызвана callback-функция, передаваемая третьим параметром
метода sendMessage.

Если указать id таймера в качестве cancel, таймер будет отменён.

---
### <a name="distribute-resources"></a>core-utils:distribute-resources
#### Данные: String

    Путь до файла-инструкции

Распределяет ресурсы согласно файлу-инструкции. Подробнее в статье "Пакеты ресурсов".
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

Инициирует завершение приложения. Все плагины будут выгружены. Отменить завершение приложения штатными средствами нельзя. Если указано время задержки, то выход произойдёт через некоторое время, иначе если данные=null, то выход после времени, указанного в свойствах плагина под ключом quitDelay
