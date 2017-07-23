### Уведомления

| Имя | Тип аргумента | Краткое описание |
|-|-|-|
| [talk:remove-quote](#remove-quote) | List | Проверка на использование фразы |
| [talk:reject-quote](#reject-quote) | List | Проверка на использование фразы на данный момент |

### Функции

| Имя | Параметр | Ответ | Краткое описание |
|-|-|-|-|
| [talk:request](#request) | Map | Нет | Запрос на произнесение фразы |
| [talk:make-character-influence](#make-character-influence) | Map | Нет | Влияние на характер персонажа |
| [talk:make-emotion-influence](#make-emotion-influence) | Map | Нет | Влияние на эмоциональное состояние персонажа |
| [talk:create-quotes-base](#create-quotes-base) | Map | Нет | Дерегистрация альтернативы |
| [talk:add-reciever](#change-alternative-priority) | Map | Нет | Смена приоритета альтернативы |

## Описание

### <a name="remove-quote"></a>talk:remove-quote
#### Данные: List<Map<String, Object>>

    seq: Object
    Фразы со всеми их полями

#### Ответное сообщение: List<Map<String, Object>>

    seq: Object
    Фразы со всеми их полями

При необходимости перепроверки находящихся в системе фраз на возможность использования отправляет список фраз на проверку. Если вы считаете, что какие-то фразы необходимо исключить, то вы должны составить List из этих фраз и отправить их обратно, добавив к сообщению seq из полученных данных.

---
### <a name="reject-quote"></a>talk:reject-quote
#### Данные: List<Map<String, Object>>

    seq: Object
    Фразы со всеми их полями

#### Ответное сообщение: List<Map<String, Object>>

    seq: Object
    Фразы со всеми их полями

Посылается на проверку список фраз перед каждой обработки запроса на высказывание фразы. Если вы считаете, что какие-то фразы необходимо исключить, то вы должны составить List из этих фраз и отправить их обратно, добавив к сообщению seq из полученных данных.

Отличается от remove-quote тем, что remove-quote присылается только при поступлении новых фраз в систему. reject-quote же посылается каждый раз, когда требуется сделать выбор из находящихся в системе фраз на то, какую сказать следующей.

ВНИМАНИЕ: Запрос на посыл фразы в системе характера не будет обработан, пока все плагины, подписанные на это сообщение, не ответят. Соответственно, если вы не ответите, то сломаете всю систему.

---
### <a name="request"></a>talk:request
#### Данные: Map<String, Object>

    purpose: String
    priority: Integer

Подбирает подходящую под указанное назначение (purpose) фразу и отправляет её на все подписанные теги.

---
### <a name="make-character-influence"></a>talk:make-character-influence
#### Данные: Map<String, Object>

    multiplier: String
    feature: String

Воздействует на черту характера под названием feature с интенсивностью multiplier.

---
### <a name="make-emotion-influence"></a>talk:make-emotion-influence
#### Данные: Map<String, Object>

    multiplier: String
    emotion: String

Повышает эмоцию под названием emotion с интенсивностью multiplier.

---
### <a name="create-quotes-base"></a>talk:create-quotes-base
#### Данные: Map<String, Object>

    url: String
    filename: String

Обращается к JSON файлу фраз по указанной в url ссылке и сохраняет его в качестве списка фраз в формате xml под названием *filename*.quotes.

---
### <a name="add-reciever"></a>talk:add-reciever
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

Подписывает команду commandName на событие eventName. Если rule не указано, то команда будет вызвана безусловно. Если указано msgData, то msgData будет передано в команду при вызове.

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

    seq: Object (рекомендуется Integer)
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
#### Данные: Нет

Инициирует завершение приложения. Все плагины будут выгружены. Отменить завершение приложения штатными средствами нельзя.
