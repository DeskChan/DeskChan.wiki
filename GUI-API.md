### Уведомления

| Name<br>Имя | Passed data<br>Передаваемые данные | Description<br>Описание |
|-|-|-|
| [gui-events:character-left-click](#character-left-click) | Map | Клик левой кнопкой мыши по персонажу |
| [gui-events:character-right-click](#character-right-click) | Map | Клик правой кнопкой мыши по персонажу |
| [gui-events:character-middle-click](#character-middle-click) | Map | Клик средней кнопкой мыши по персонажу |
| [gui-events:character-double-click](#character-double-click) | Map | Двойной клик левой кнопкой по персонажу |
| [gui-events:character-mouse-moved](#character-mouse-moved) | Map | Перемещение курсора над персонажем |
| [gui-events:character-start-drag](#character-start-drag) | Map | Перетаскивание персонажа |
| [gui-events:character-stop-drag](#character-stop-drag) | Map | Персонажа больше не перетаскивают |
|||||
| [gui-events:balloon-left-click](#balloon-left-click) | Map | Клик левой кнопкой мыши по сообщению |
| [gui-events:balloon-right-click](#balloon-right-click) | Map | Клик правой кнопкой мыши по сообщению |
| [gui-events:balloon-middle-click](#balloon-middle-click) | Map | Клик средней кнопкой мыши по сообщению |
| [gui-events:balloon-double-click](#balloon-double-click) | Map | Двойной клик левой кнопкой по сообщению |
| [gui-events:balloon-mouse-moved](#balloon-mouse-moved) | Map | Перемещение курсора над сообщением |
| [gui-events:balloon-scroll](#balloon-scroll) | Map | Прокрутка колеса мыши над сообщением |

### Функции

| Name<br>Имя | Argument<br>Аргумент | Answer?<br>Отвечает? | Description<br>Краткое описание |
|-|-|-|-|
| [gui:register-simple-action](#register-simple-action) | Map | — | Добавление пункта в контекстное меню |
| [gui:register-simple-actions](#register-simple-actions) | Map | — | Добавление подменю из пунктов в контекстное меню 
|||||
| [gui:set-image](#set-image) | String | — | Сменить текущий спрайт |
| [gui:change-skin](#change-skin) | String | — | Сменить текущий пакет спрайтов |
| [gui:set-skin-filter](#set-skin-filter) | Map | — | Наложить (сбросить) цветовой фильтр на персонажа |
| [gui:resize-character](#resize-character) | Map | — | Изменить размер персонажа |
| [gui:change-skin-opacity](#change-skin-opacity) | Map | — | Сменить прозрачность персонажа |
| [gui:hide-character](#hide-character) | — | — | Скрывает персонажа |
| [gui:show-character](#show-character) | — | — | Возвращает персонажа из скрытия |
| [gui:is-character-visible](#is-character-visible) | — | Boolean | Узнать, видим ли персонаж |
| [gui:send-character-front](#send-character-front) | — | — | Переносит персонажа поверх всех окон |
| [gui:set-character-position](#set-character-position) | Map | — | Задать позицию персонажа |
|||||
| [gui:resize-balloon](resize-balloon) | Map | — | Изменить размер облачка персонажа |
| [gui:change-balloon-timeout](#change-balloon-timeout) | Double | — | Сменить стандартную задержку сообщения |
| [gui:change-balloon-opacity](#change-balloon-timeout) | Double | — | Сменить стандартную задержку сообщения |
| [gui:change-balloon-position-mode](#change-balloon-position-mode) | String | — | Сменить режим положения облачка |
| [gui:set-user-balloon-path](#set-user-balloon-path) | String | — | Сменить облачко пользователя |
| [gui:set-character-balloon-path](#set-character-balloon-path) | String | — | Сменить облачко персонажа |
| [gui:raise-user-balloon](raise-user-balloon) | — | — | Вызвать облачко пользователя |
|||||
| [gui:set-panel](#set-panel) | Map | — | Задать состояние панели |
| [gui:show-notification](#show-notification) | Map | — | Показать уведомление |
|||||
| [gui:set-interface-style](#set-interface-style) | String | — | Сменить текущий стиль интерфейса |
| [gui:change-layer-mode](#change-layer-mode) | String | — | Сменить режим положения окна |
| [gui:choose-files](#choose-files) | Map | Да | Диалог выбора нескольких файлов |
| [gui:choose-directory](#choose-directory) | Map | Да | Диалог выбора папки |
| [gui:play-sound](#play-sound) | Map | — | Возпроизвести звук |

## Описание

### <a name="character-left-click"></a>gui-events:character-left-click
#### Data: Map<String, Object>

    screenX: Integer
    screenY: Integer
    nodeX: Integer
    nodeY: Integer

Пользователь кликнул левой кнопкой мыши по персонажу.
screenX/screenY - абсолютные координаты мыши во время клика.
nodeX/nodeY - координаты мыши во время клика относительно персонажа.

---
### <a name="character-right-click"></a>gui-events:character-right-click
#### Data: Map<String, Object>

    screenX: Integer
    screenY: Integer
    nodeX: Integer
    nodeY: Integer

Пользователь кликнул правой кнопкой мыши по персонажу.
screenX/screenY - абсолютные координаты мыши во время клика.
nodeX/nodeY - координаты мыши во время клика относительно персонажа.

---
### <a name="character-middle-click"></a>gui-events:character-middle-click
#### Data: Map<String, Object>

    screenX: Integer
    screenY: Integer
    nodeX: Integer
    nodeY: Integer

Пользователь кликнул колесом мыши по персонажу.
screenX/screenY - абсолютные координаты мыши во время клика.
nodeX/nodeY - координаты мыши во время клика относительно персонажа.

---
### <a name="character-double-click"></a>gui-events:character-double-click
#### Data: Map<String, Object>

    screenX: Integer
    screenY: Integer
    nodeX: Integer
    nodeY: Integer

Пользователь два раза кликнул левой кнопкой мыши по персонажу.
screenX/screenY - абсолютные координаты мыши во время клика.
nodeX/nodeY - координаты мыши во время клика относительно персонажа.

---
### <a name="character-mouse-moved"></a>gui-events:character-mouse-moved
#### Data: Map<String, Object>

    screenX: Integer
    screenY: Integer
    nodeX: Integer
    nodeY: Integer

Пользователь провёл мышью над персонажем.
screenX/screenY - абсолютные координаты мыши.
nodeX/nodeY - координаты мыши относительно персонажа.

---
### <a name="character-scroll"></a>gui-events:character-scroll
#### Data: Map<String, Object>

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
### <a name="character-start-drag"></a>gui-events:character-start-drag
#### Data: Map<String, Object>

    screenX: Integer
    screenY: Integer

Пользователь начал перетаскивать персонажа. 

---
### <a name="character-stop-drag"></a>gui-events:character-stop-drag
#### Data: Map<String, Object>

    screenX: Integer
    screenY: Integer

Пользователь закончил перетаскивать персонажа. 

---

### <a name="balloon-left-click"></a>gui-events:balloon-left-click
#### Data: Map<String, Object>

    screenX: Integer
    screenY: Integer
    nodeX: Integer
    nodeY: Integer

Пользователь кликнул левой кнопкой мыши по облачку.
screenX/screenY - абсолютные координаты мыши во время клика.
nodeX/nodeY - координаты мыши во время клика относительно облачка.

---
### <a name="balloon-right-click"></a>gui-events:balloon-right-click
#### Data: Map<String, Object>

    screenX: Integer
    screenY: Integer
    nodeX: Integer
    nodeY: Integer

Пользователь кликнул правой кнопкой мыши по облачку.
screenX/screenY - абсолютные координаты мыши во время клика.
nodeX/nodeY - координаты мыши во время клика относительно облачка.

---
### <a name="balloon-middle-click"></a>gui-events:balloon-middle-click
#### Data: Map<String, Object>

    screenX: Integer
    screenY: Integer
    nodeX: Integer
    nodeY: Integer

Пользователь кликнул колесом мыши по облачку.
screenX/screenY - абсолютные координаты мыши во время клика.
nodeX/nodeY - координаты мыши во время клика относительно облачка.

---
### <a name="balloon-double-click"></a>gui-events:balloon-double-click
#### Data: Map<String, Object>

    screenX: Integer
    screenY: Integer
    nodeX: Integer
    nodeY: Integer

Пользователь два раза кликнул левой кнопкой мыши по облачку.
screenX/screenY - абсолютные координаты мыши во время клика.
nodeX/nodeY - координаты мыши во время клика относительно облачка.

---
### <a name="balloon-mouse-moved"></a>gui-events:balloon-mouse-moved
#### Data: Map<String, Object>

    screenX: Integer
    screenY: Integer
    nodeX: Integer
    nodeY: Integer

Пользователь провёл мышью над облачком.
screenX/screenY - абсолютные координаты мыши.
nodeX/nodeY - координаты мыши относительно облачка.

---
### <a name="balloon-scroll"></a>gui-events:balloon-scroll
#### Data: Map<String, Object>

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
### <a name="register-simple-action"></a>gui:register-simple-action
#### Data: Map<String, Object>

    name: String
    msgTag: String
    msgData: Object (?)

Регистрирует пункт меню в контекстном меню программы. При выборе пункта меню будет вызвано действие с тегом msgTag и msgData (null, если не указать).

Действия автоматически удавляются при выгрузке плагина, который их зарегистрировал.

Рекомендуется не обращаться напрямую к плагину gui, а использовать альтернативу DeskChan:register-simple-action.

---
### <a name="register-simple-actions"></a>gui:register-simple-actions
#### Data: List<Map<String, Object>>

    name: String
    msgTag: String
    msgData: Object (опционально)

Регистрирует подменю из пунктов в контекстном меню программы. При выборе одного из пунктов меню будет вызвано соответствующее ему действие с тегом msgTag и msgData (null, если не указать).

Действия автоматически удавляются при выгрузке плагина, который их зарегистрировал.

Рекомендуется не обращаться напрямую к плагину gui, а использовать альтернативу DeskChan:register-simple-actions.

---
### <a name="set-image"></a>gui:set-image
#### Data: String

    Название картинки

Изменить текущую отображаемую картинку персонажа. Текущее сообщение не будет пропущено.
Если картинка с таким именем не содержится в текущем скине, то будет использовано normal.

---
### <a name="set-interface-style"></a>gui:set-interface-style
#### Data: String

    Путь до файла стиля интерфейса

Изменить интерфейс программы.

---
### <a name="set-character-balloon-path"></a>set-character-balloon-path
#### Data: String

    Путь до файла облачка

Сменить облачко персонажа.

---
### <a name="set-character-user-path"></a>set-character-user-path
#### Data: String

    Путь до файла облачка

Сменить облачко пользователя.

---
### <a name="change-skin"></a>gui:change-skin
#### Data: String

    путь к скину

Меняет текущий скин. Изменение будет сохранено в настройках.

---
### <a name="set-skin-filter"></a>gui:set-skin-filter
#### Data: Map<String, Object>

    red: Float
    green: Float
    blue: Float
    opacity: Float

Накладывает указанный цветовой фильтр на персонажа. Если все переданные значения равны единице, то фильтр сбрасывается.

---
### <a name="change-skin-opacity"></a>gui:change-skin-opacity
#### Data: Map<String, Object>

    absolute: Float
      или
    relative: Float

    save: Boolean (?)

Изменяет непрозрачность персонажа. Чем меньше значение, тем прозрачнее изображение. Значение можно задать абсолютно (absolute) либо относительно текущего уровня (relative).

Дополнительный параметр save позволяет указать, нужно ли сохранить изменение в настройках. По умолчанию все изменения не сохраняются.

---
### <a name="hide-character"></a>gui:hide-character
#### Data: —

Прячет персонажа.

---
### <a name="show-character"></a>gui:show-character
#### Data: —

Возвращает видимость персонажа.

---
### <a name="send-character-front"></a>gui:send-character-front
#### Data: —

Переносит персонажа на передний план поверх всех окон. Режим отображения персонажа при этом не меняется.

---
### <a name="set-character-position"></a>gui:set-character-position
#### Data: Map

    top: Integer (?)
    bottom: Integer (?)
    left: Integer (?)
    right: Integer (?)
    horizontalPercent: Integer (?)
    verticalPercent: Integer (?)

Задать позицию персонажа. Будут применены свойства, указанные самыми последними, если найдены противоречащие.
Проценты указываются относительно размеров экрана, в диапазоне 0:100.

---
### <a name="is-character-visible"></a>is-character-visible
#### Data: —
#### Answer: Boolean

    находится ли персонаж на эхкране

Узнать, находится ли персонаж на эхкране.

---
### <a name="change-balloon-timeout"></a>gui:change-balloon-timeout
#### Data: Map<String, Object>

    value: Double
    save: Boolean (?)

Изменяет задержку на сообщениях на value. Указывается в мс.

Дополнительный параметр save позволяет указать, нужно ли сохранить изменение в настройках. По умолчанию все изменения не сохраняются.

---
### <a name="change-balloon-opacity"></a>gui:change-balloon-opacity
#### Data: Map<String, Object>

    value: Double
    save: Boolean (?)

Изменяет непрозрачность облачка на value. Чем меньше значение, тем прозрачнее изображение. Указывается в числе от 0.0 до 1.0.

Дополнительный параметр save позволяет указать, нужно ли сохранить изменение в настройках. По умолчанию все изменения не сохраняются.

---
### <a name="change-layer-mode"></a>gui:change-layer-mode
#### Data: Map<String, Object>

    value: String
    save: Boolean (?)

Изменяет режим положения окна на value. Возможные значения: "ALWAYS_TOP", "TOP_IF_MESSAGE", "ALWAYS_NORMAL".

Дополнительный параметр save позволяет указать, нужно ли сохранить изменение в настройках. По умолчанию все изменения не сохраняются.

---
### <a name="change-balloon-position-mode"></a>gui:change-balloon-position-mode
#### Data: Map<String, Object>

    value: String
    save: boolean (?)

Изменяет режим положения облачка на value. Возможные значения: "AUTO", "ABSOLUTE", "RELATIVE".

---
### <a name="resize-character"></a>gui:resize-character
#### Data: Map<String, Object>

    scaleFactor: float
      или
    zoom: float
      или
    width: int
      или
    height: int

    save: boolean (?)

Увеличивает или уменьшает размер спрайта в зависимости от заданного параметра, в качестве которого может быть либо абсолютное значение масштаба (scaleFactor), либо его относительное изменение в зависимости от текущего значения (zoom), либо конкретные значения ширины (width) или высоты (height).

Параметры рассматриваются в указанном порядке. Если будет передано несколько аргументов, то будет использован первый совпавший, а остальные будут проигнорированы. Поэтому, например, ширина и высота не могут использоваться одновременно! Программа следит за сохранением пропорций изображения.

Дополнительный параметр save позволяет указать, нужно ли сохранить изменение в настройках. По умолчанию все изменения не сохраняются.

---
### <a name="resize-balloon"></a>gui:resize-balloon
#### Data: Float

    размер, в процентах

Изменить размер облачка в процентах.

---
### <a name="raise-user-balloon"></a>gui:raise-user-balloon
#### Data: -

Вызвать облачко пользователя на экран.

---
### <a name="set-panel></a>gui:set-panel
#### Data: Map<String, Object>

    id:String - идентификатор формочки
    name:String - название формочки, отображаемое в заголовке
    type:String of (WINDOW, TAB, SUBMENU, PANEL)
    action: String of (SET, SHOW, HIDE, UPDATE)
    controls: List<Map<String, Object>>
    onSave: String
    onClose: String

Задаёт текущее состояние панели. Панель - единичное меню из управляющих элементов, которое можно отображать в каком-либо окне. Существуют следующие типы панелей (type):
 - window - Отдельное окно
 - tab - Вкладка в опциях
 - submenu - Подменю плагина, отображаемое во вкладке "Плагины"
 - panel - Панель внутри опций, которую можно открыть только через посыл сообщения или кнопки в опциях

Состояние панели задаётся следующими действиями (action):
 - set - Создаёт панель/перезаписывает существующую панель со всем содержимым. Обязательно указать controls.
 - show - Отобразить панель.
 - hide - Скрыть панель.
 - update - Обновить содержимое полей формы, не меняя саму структуру формы. Обязательно указать controls.
 - controls - список элементов формы

Если указано свойство onSave, внизу формы появится кнопка "Сохранить", при нажатии на которую на указанный тег будет отправлено сообщение со всеми текущими полями формы. Если указано onClose, то при закрытии формы на указанный тег будет отправлено сообщение со всеми текущими полями формы.

---
### <a name="show-notification"></a>gui:show-notification
#### Data: Map<String, Object>

    name: String
    text: String

Показывает окно сообщения с названием name и текстом text.

---
### <a name="choose-files"></a>gui:choose-files
#### Data: Map<String, Object>

    title: String (опционально)
    multiple: boolean (опционально)
    initialDirectory: String (опционально)
    initialFilename: String (опционально)
    saveDialog: boolean (опционально)
    filters: List<Map<String, Object>> (опционально)

#### Ответное сообщение: Map<String, Object>
  
    path: String
      или
    paths: List<String>

Отображает диалоговое окно, позволяющее пользователю выбрать файл(ы). В ответ приходит строка (path) или список строк с путями (paths) до выбранных файлов. Параметр multiple как раз отвечает за то, можно ли выбирать несколько файлов. По умолчанию он равен false.

С помощью title можно изменить заголовок окна, используя initialDirectory — начальную директорию, а с помощью initialFilename — предложить название файла. Для выбора несуществующего файла или файла, разрешённого пользователем к перезаписи, установите saveDialog в true.

Для фильтрации по расширениям есть параметр filters. Он принимает список, из которого пользователь сможет выбрать нужный ему фильтр. Каждый фильтр представляет собой словарь из двух значений:

    description (String) — описание фильтра
    extensions (List<String>) — список расширений в формате *.<расширение>

---
### <a name="choose-directory"></a>gui:choose-directory
#### Data: Map<String, Object>

    title: String (опционально)
    initialDirectory: String (опционально)

#### Ответное сообщение: Map<String, Object>
  
    path: String

Отображает диалоговое окно, позволяющее пользователю выбрать папку. В ответ приходит строка с путём (path) до выбранной директории. С помощью параметра title можно изменить заголовок окна, а используя initialDirectory — начальную директорию.

---
### <a name="play-sound"></a>gui:play-sound
#### Data: Map<String, Object>

    file: String 
    volume: Float (опционально)

Проигрывает звук, находящийся по адресу file, с громкостью volume.