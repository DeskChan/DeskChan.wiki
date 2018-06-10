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


## Описание

### <a name="user-said"></a>DeskChan:user-said
#### Данные: Map<String, Object>

    msgData: String

Пользователь сказал что-либо.

---
### <a name="just-said"></a>DeskChan:just-said
#### Данные: String

    msgData: String

Персонаж сказал что-либо. Для контроля сказанных персонажем реплик рекомендуется подписываться на это событие вместо DeskChan:say, поскольку не все фразы, отправленные через DeskChan:say или DeskChan:request-say, могу оказаться на экране.

---
### <a name="just-said"></a>DeskChan:just-said
#### Данные: String

    msgData: String

Персонаж сказал что-либо. Для контроля сказанных персонажем реплик рекомендуется подписываться на это событие вместо DeskChan:say, поскольку не все фразы, отправленные через DeskChan:say или DeskChan:request-say, могу оказаться на экране.
---
### <a name="request-say"></a>DeskChan:request-say
#### Данные: Map<String, Object>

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
#### Данные: Map<String, Object>

    name: String
    msgTag: String
    msgData: Object (опционально)

Регистрирует пункт меню в контекстном меню программы. При выборе пункта меню будет вызвано действие с тегом msgTag и msgData (null, если не указать).

Действия автоматически удавляются при выгрузке плагина, который их зарегистрировал.

---
### <a name="register-simple-actions"></a>DeskChan:register-simple-actions
#### Данные: List<Map<String, Object>>

    name: String
    actions: List<Map<String, Object>>
       name: String
       msgTag: String
       msgData: Object (опционально)

Регистрирует подменю из пунктов в контекстном меню программы. При выборе одного из пунктов меню будет вызвано соответствующее ему действие с тегом msgTag и msgData (null, если не указать).

Действия автоматически удавляются при выгрузке плагина, который их зарегистрировал.

---
### <a name="request-user-speech"></a>DeskChan:request-user-speech
#### Данные: Нет

Оставляет заявку в очередь на получение реплики пользователя. Теперь следующая фраза, которую произнесёт пользователь через DeskChan:user-said, поступит к вам в качестве ответа минуя обработчики команд и диалогов.

---
### <a name="show-technical"></a>DeskChan:show-technical
#### Данные: Map<String, Object>

    name: String
    text: String

или text: String
Показывает окно сообщения с названием name и текстом text.