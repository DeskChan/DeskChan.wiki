### Уведомления

| Имя | Тип аргумента | Краткое описание |
|-|-|-|
| [gui-events:character-left-click](#character-left-click) | Map | Клик левой кнопкой мыши по персонажу |
| [gui-events:character-right-click](#character-right-click) | Map | Клик правой кнопкой мыши по персонажу |
| [gui-events:character-middle-click](#character-middle-click) | Map | Клик средней кнопкой мыши по персонажу |
| [gui-events:character-double-click](#character-double-click) | Map | Двойной клик левой кнопкой по персонажу |
| [gui-events:character-mouse-moved](#character-mouse-moved) | Map | Перемещение курсора над персонажем |
| [gui-events:character-scroll](#character-scroll) | Map | Прокрутка колеса мыши над персонажем |
| [gui-events:balloon-left-click](#balloon-left-click) | Map | Клик левой кнопкой мыши по сообщению |
| [gui-events:balloon-right-click](#balloon-right-click) | Map | Клик правой кнопкой мыши по сообщению |
| [gui-events:balloon-middle-click](#balloon-middle-click) | Map | Клик средней кнопкой мыши по сообщению |
| [gui-events:balloon-double-click](#balloon-double-click) | Map | Двойной клик левой кнопкой по сообщению |
| [gui-events:balloon-mouse-moved](#balloon-mouse-moved) | Map | Перемещение курсора над сообщением |
| [gui-events:balloon-scroll](#balloon-scroll) | Map | Прокрутка колеса мыши над сообщением |

### Функции

| Имя | Параметр | Ответ | Краткое описание |
|-|-|-|-|
| [gui:register-simple-actions](#register-simple-actions) | Map | Нет | Добавление пункта в контекстное меню |
| [gui:register-simple-actions](#register-simple-actions) | Map | Нет | Добавление подменю из пунктов в контекстное меню |
| [gui:say](#say) | Map | Нет | Показать сообщение |
| [gui:set-image](#set-image) | String | Нет | Сменить стандартный спрайт |
| [gui:change-skin](#change-skin) | String | Нет | Сменить текущий пакет спрайтов |
| [gui:change-skin-opacity](#change-skin-opacity) | Map | Нет | Сменить прозрачность персонажа |
| [gui:resize-character](#resize-character) | Map | Нет | Сменить размер персонажа |
| [gui:setup-options-tab](#setup-options-tab) | Map | Нет | Создать/Обновить вкладку в опциях |
| [gui:show-notification](#show-notification) | Map | Нет | Показать уведомление |
| [gui:choose-files](#choose-files) | Map | Да | Диалог выбора нескольких файлов |
| [gui:choose-directory](#choose-directory) | Map | Да | Диалог выбора папки |
| [gui:change-balloon-timeout](#change-balloon-timeout) | Double | Нет | Сменить стандартную задержку сообщения |
| [gui:change-balloon-opacity](#change-balloon-timeout) | Double | Нет | Сменить стандартную задержку сообщения |
| [gui:change-layer-mode](#change-layer-mode) | String | Нет | Сменить режим положения окна |
| [gui:change-balloon-position-mode](#change-balloon-position-mode) | String | Нет | Сменить режим положения облачка |

## Описание

### <a name="character-left-click"></a>gui-events:character-left-click
#### Данные: Map<String, Object>

    screenX: Integer
    screenY: Integer
    nodeX: Integer
    nodeY: Integer

Пользователь кликнул левой кнопкой мыши по персонажу.
screenX/screenY - абсолютные координаты мыши во время клика.
nodeX/nodeY - координаты мыши во время клика относительно персонажа.

---
### <a name="character-right-click"></a>gui-events:character-right-click
#### Данные: Map<String, Object>

    screenX: Integer
    screenY: Integer
    nodeX: Integer
    nodeY: Integer

Пользователь кликнул правой кнопкой мыши по персонажу.
screenX/screenY - абсолютные координаты мыши во время клика.
nodeX/nodeY - координаты мыши во время клика относительно персонажа.

---
### <a name="character-middle-click"></a>gui-events:character-middle-click
#### Данные: Map<String, Object>

    screenX: Integer
    screenY: Integer
    nodeX: Integer
    nodeY: Integer

Пользователь кликнул колесом мыши по персонажу.
screenX/screenY - абсолютные координаты мыши во время клика.
nodeX/nodeY - координаты мыши во время клика относительно персонажа.

---
### <a name="character-double-click"></a>gui-events:character-double-click
#### Данные: Map<String, Object>

    screenX: Integer
    screenY: Integer
    nodeX: Integer
    nodeY: Integer

Пользователь два раза кликнул левой кнопкой мыши по персонажу.
screenX/screenY - абсолютные координаты мыши во время клика.
nodeX/nodeY - координаты мыши во время клика относительно персонажа.

---
### <a name="character-mouse-moved"></a>gui-events:character-mouse-moved
#### Данные: Map<String, Object>

    screenX: Integer
    screenY: Integer
    nodeX: Integer
    nodeY: Integer

Пользователь провёл мышью над персонажем.
screenX/screenY - абсолютные координаты мыши.
nodeX/nodeY - координаты мыши относительно персонажа.

---
### <a name="character-scroll"></a>gui-events:character-scroll
#### Данные: Map<String, Object>

    screenX: Integer
    screenY: Integer
    nodeX: Integer
    nodeY: Integer
    delta: Integer

Пользователь прокрутил колесо мыши над персонажем.
screenX/screenY - абсолютные координаты мыши во время прокрутки.
nodeX/nodeY - координаты мыши во время прокрутки относительно персонажа.
Если прокрутка происходила вниз, то delta=1, иначе delta=-1

---

### <a name="balloon-left-click"></a>gui-events:balloon-left-click
#### Данные: Map<String, Object>

    screenX: Integer
    screenY: Integer
    nodeX: Integer
    nodeY: Integer

Пользователь кликнул левой кнопкой мыши по облачку.
screenX/screenY - абсолютные координаты мыши во время клика.
nodeX/nodeY - координаты мыши во время клика относительно облачка.

---
### <a name="balloon-right-click"></a>gui-events:balloon-right-click
#### Данные: Map<String, Object>

    screenX: Integer
    screenY: Integer
    nodeX: Integer
    nodeY: Integer

Пользователь кликнул правой кнопкой мыши по облачку.
screenX/screenY - абсолютные координаты мыши во время клика.
nodeX/nodeY - координаты мыши во время клика относительно облачка.

---
### <a name="balloon-middle-click"></a>gui-events:balloon-middle-click
#### Данные: Map<String, Object>

    screenX: Integer
    screenY: Integer
    nodeX: Integer
    nodeY: Integer

Пользователь кликнул колесом мыши по облачку.
screenX/screenY - абсолютные координаты мыши во время клика.
nodeX/nodeY - координаты мыши во время клика относительно облачка.

---
### <a name="balloon-double-click"></a>gui-events:balloon-double-click
#### Данные: Map<String, Object>

    screenX: Integer
    screenY: Integer
    nodeX: Integer
    nodeY: Integer

Пользователь два раза кликнул левой кнопкой мыши по облачку.
screenX/screenY - абсолютные координаты мыши во время клика.
nodeX/nodeY - координаты мыши во время клика относительно облачка.

---
### <a name="balloon-mouse-moved"></a>gui-events:balloon-mouse-moved
#### Данные: Map<String, Object>

    screenX: Integer
    screenY: Integer
    nodeX: Integer
    nodeY: Integer

Пользователь провёл мышью над облачком.
screenX/screenY - абсолютные координаты мыши.
nodeX/nodeY - координаты мыши относительно облачка.

---
### <a name="balloon-scroll"></a>gui-events:balloon-scroll
#### Данные: Map<String, Object>

    screenX: Integer
    screenY: Integer
    nodeX: Integer
    nodeY: Integer
    delta: Integer

Пользователь прокрутил колесо мыши над персонажем.
screenX/screenY - абсолютные координаты мыши во время прокрутки.
nodeX/nodeY - координаты мыши во время прокрутки относительно облачка.
Если прокрутка происходила вниз, то delta=1, иначе delta=-1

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