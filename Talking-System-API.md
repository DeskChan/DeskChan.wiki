### Уведомления

| Имя | Тип аргумента | Краткое описание |
|-|-|-|
| [talk:remove-quote](#remove-quote) | List | Проверка на использование фразы |
| [talk:reject-quote](#reject-quote) | List | Проверка на использование фразы на данный момент |
| [talk:emotion-changed](#emotion-changed) | Map | Изменилась текущая эмоция персонажа |

### Функции

| Имя | Параметр | Ответ | Краткое описание |
|-|-|-|-|
| [talk:request](#request) | Map | Да | Запрос на произнесение фразы |
| [talk:request](#request2) | String | Да | Запрос на произнесение фразы |
| [talk:make-character-influence](#make-character-influence) | Map | Нет | Влияние на характер персонажа |
| [talk:make-emotion-influence](#make-emotion-influence) | Map | Нет | Влияние на эмоциональное состояние персонажа |
| [talk:create-quotes-base](#create-quotes-base) | Map | Нет | Дерегистрация альтернативы |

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
### <a name="emotion-changed"></a>talk:emotion-changed
#### Данные: Map<String, Object>

    emotion: String

Уведомляет о том, что у персонажа сменилась текущая эмоция.

---
### <a name="request"></a>talk:request
#### Данные: Map<String, Object>

    purpose: String
    priority: Integer

#### Ответное сообщение: Map<String, Object>

    text: String
    priority: Integer
    characterImage: String

Подбирает подходящую под указанное назначение (purpose) фразу. Далее, если сообщение отправлено без обратной функции, то фраза отправляется в DeskChan:say, иначе возвращается в обратную функцию.

---
### <a name="request2"></a>talk:request
#### Данные: String

    назначение фразы

#### Ответное сообщение: Map<String, Object>

    text: String
    priority: Integer
    characterImage: String

Подбирает подходящую под указанное назначение (purpose). Далее, если сообщение отправлено без обратной функции, то фраза отправляется в DeskChan:say, иначе возвращается в обратную функцию.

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