### Уведомления


| Name<br>Имя | Passed data<br>Передаваемые данные | Description<br>Описание |
|-|-|-|
| [DeskChan:user-said](#user-said) | Map | Пользователь сказал что-либо |
| [DeskChan:just-said](#ust-said) | Map | — | Персонаж сказал что-либо |
| [DeskChan:voice-recognition](#voice-recognition) | Map | — | Пользователь сказал что-либо средствами распознавания речи |


### Функции

| Name<br>Имя | Argument<br>Аргумент | Answer?<br>Отвечает? | Description<br>Краткое описание |
|-|-|-|-|
| [DeskChan:say](#say) | Map | — | Запрос на произнесение определённого текста |
| [DeskChan:request-say](#say) | Map | — | Запрос на произнесение фразы с определённым контекстом с учётом характера |
| [DeskChan:register-simple-action](#register-simple-action) | Map | — | Создание пункта в контекстном меню |
| [DeskChan:register-simple-actions](#register-simple-actions) | List | — | Создание подменю из пунктов в контекстном меню |
| [DeskChan:request-user-speech](#request-user-speech) | — | Да | Запрос следующей реплики пользователя |
| [DeskChan:show-technical](#show-technical) | String / Map | — | Показать текст в всплывающем окне |
| [DeskChan:notify](#notify) | Map | — | Вызвать всплывающее уведомление |
| [DeskChan:commands-list](#commands-list) | — | — | Показать информацию о вариантах ввода |

## Описание

### <a name="user-said"></a>DeskChan:user-said
#### Data: Map<String, Object>

    msgData: String

Пользователь сказал что-либо.

---
### <a name="just-said"></a>DeskChan:just-said
#### Data: Map

    msgData: String

Персонаж сказал что-либо. Для контроля сказанных персонажем реплик рекомендуется подписываться на это событие вместо DeskChan:say, поскольку не все фразы, отправленные через DeskChan:say или DeskChan:request-say, могу оказаться на экране.

---
### <a name="voice-recognition"></a>DeskChan:voice-recognition
#### Data: String

    msgData: String

Пользователь сказал что-либо cредствами распознавания речи. Сделано отдельным событием, чтобы пользователь имел возможность исправить ошибки распознавания речи перед отправкой запроса.

---
### <a name="request-say"></a>DeskChan:request-say
#### Data: Map<String, Object>

    purpose: String
    priority: Integer

#### Либо: purpose:String

#### Ответное сообщение: Map<String, Object>

text: String
priority: Integer
characterImage: String

Подбирает подходящую под указанное назначение (purpose) и под текущий характер фразу. Далее, если сообщение отправлено без обратной функции, то фраза отправляется в DeskChan:say, иначе возвращается в ответ.

---
### <a name="register-simple-action"></a>DeskChan:register-simple-action
#### Data: Map<String, Object>

    name: String
    msgTag: String
    msgData: Object (?)

ВНИМАНИЕ: Рекомендуется подписываться на событие gui:menu-action, вместо использования этого сообщения.

Регистрирует пункт меню в контекстном меню программы. Пользователь не имеет возможности удалить этот пункт меню. При выборе пункта меню будет вызвано действие с тегом msgTag и msgData (null, если не указать).

Действия автоматически удаляются при выгрузке плагина, который их зарегистрировал.

---
### <a name="register-simple-actions"></a>DeskChan:register-simple-actions
#### Data: List<Map<String, Object>>

    name: String
    actions: List<Map<String, Object>>
       name: String
       msgTag: String
       msgData: Object (?)

Регистрирует подменю из пунктов в контекстном меню программы. Пользователь не имеет возможности удалить это подменю. При выборе одного из пунктов меню будет вызвано соответствующее ему действие с тегом msgTag и msgData (null, если не указать).

Действия автоматически удавляются при выгрузке плагина, который их зарегистрировал.

---
### <a name="request-user-speech"></a>DeskChan:request-user-speech
#### Data: —

Оставляет заявку в очередь на получение реплики пользователя. Теперь следующая фраза, которую произнесёт пользователь через DeskChan:user-said, поступит к вам в качестве ответа минуя обработчики команд и диалогов.

---
### <a name="show-technical"></a>DeskChan:show-technical
#### Data: 

    Map<String, Object>
      name: String (?)
      text: String
    или 
    text: String

Показывает окно сообщения с названием name и текстом text.

---
### <a name="notify"></a>DeskChan:notify
#### Data: Map<String, Object>

    message: String
    speech: String (?)
    speech-purpose: String (?)

Показывает уведомлению пользователю с текстом message. Дополнительно персонаж произнесёт указанную в speech фразу, если она предоставлена. Дополнительно персонаж произнесёт фразу с указанным назначением в speech-purpose, если оно предоставлено.

---
### <a name="commands-list"></a>DeskChan:commands-list
#### Data: —

Предоставляет пользователю подсказку по вводу. Это может быть список команд или вариантов, или же информация в свободной форме.