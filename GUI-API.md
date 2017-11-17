### Уведомления

| Имя | Тип аргумента | Краткое описание |
|-|-|-|
| [gui-events:character-left-click](#character-left-click) | Map | Клик левой кнопкой мыши по персонажу |
| [gui-events:character-right-click](#character-right-click) | Map | Клик правой кнопкой мыши по персонажу |
| [gui-events:character-middle-click](#character-middle-click) | Map | Клик средней кнопкой мыши по персонажу |
| [gui-events:character-double-click](#character-double-click) | Map | Двойной клик левой кнопкой по персонажу |
| [gui-events:character-mouse-moved](#character-mouse-moved) | Map | Перемещение курсора над персонажем |
| [gui-events:character-scroll](#character-scroll) | Map | Прокрутка колеса мыши над персонажем |
|||||
| [gui-events:balloon-left-click](#balloon-left-click) | Map | Клик левой кнопкой мыши по сообщению |
| [gui-events:balloon-right-click](#balloon-right-click) | Map | Клик правой кнопкой мыши по сообщению |
| [gui-events:balloon-middle-click](#balloon-middle-click) | Map | Клик средней кнопкой мыши по сообщению |
| [gui-events:balloon-double-click](#balloon-double-click) | Map | Двойной клик левой кнопкой по сообщению |
| [gui-events:balloon-mouse-moved](#balloon-mouse-moved) | Map | Перемещение курсора над сообщением |
| [gui-events:balloon-scroll](#balloon-scroll) | Map | Прокрутка колеса мыши над сообщением |

### Функции

| Имя | Параметр | Ответ | Краткое описание |
|-|-|-|-|
| [gui:register-simple-action](#register-simple-action) | Map | Нет | Добавление пункта в контекстное меню |
| [gui:register-simple-actions](#register-simple-actions) | Map | Нет | Добавление подменю из пунктов в контекстное меню |
| [gui:say](#say) | Map | Нет | Показать сообщение |
| [gui:say](#say2) | String | Нет | Показать сообщение |
|||||
| [gui:set-image](#set-image) | String | Нет | Сменить стандартный спрайт |
| [gui:change-skin](#change-skin) | String | Нет | Сменить текущий пакет спрайтов |
| [gui:set-skin-filter](#set-skin-filter) | Map | Нет | Наложить (сбросить) цветовой фильтр на персонажа |
| [gui:resize-character](#resize-character) | Map | Нет | Сменить размер персонажа |
| [gui:change-skin-opacity](#change-skin-opacity) | Map | Нет | Сменить прозрачность персонажа |
| [gui:hide-character](#hide-character) | Нет | Нет | Скрывает персонажа |
| [gui:show-character](#show-character) | Нет | Нет | Возвращает персонажа из скрытия |
| [gui:send-character-front](#send-character-front) | Нет | Нет | Переносит персонажа поверх всех окон |
|||||
| [gui:change-balloon-timeout](#change-balloon-timeout) | Double | Нет | Сменить стандартную задержку сообщения |
| [gui:change-balloon-opacity](#change-balloon-timeout) | Double | Нет | Сменить стандартную задержку сообщения |
| [gui:change-balloon-position-mode](#change-balloon-position-mode) | String | Нет | Сменить режим положения облачка |
|||||
| [gui:setup-options-tab](#setup-options-tab) | Map | Нет | Создать/Перерисовать вкладку в опциях |
| [gui:update-options-tab](#update-options-tab) | Map | Нет | Обновить поля во вкладке опций |
| [gui:setup-options-submenu](#setup-options-submen) | Map | Нет | Создать/Перерисовать подменю вкладки "Плагины" |
| [gui:update-options-submen](#update-options-submen) | Map | Нет | Обновить поля подменю вкладки "Плагины" |
| [gui:show-custom-window](#show-custom-window) | Map | Нет | Создать окно с настраиваевым содержимым |
| [gui:show-custom-submenu](#show-custom-submenu) | String | Нет | Открыть ранее заданное окно настроек |
| [gui:show-custom-submenu](#show-custom-submenu2) | Map | Нет | Открыть ранее заданное окно настроек |
| [gui:show-notification](#show-notification) | Map | Нет | Показать уведомление |
|||||
| [gui:change-layer-mode](#change-layer-mode) | String | Нет | Сменить режим положения окна |
| [gui:choose-files](#choose-files) | Map | Да | Диалог выбора нескольких файлов |
| [gui:choose-directory](#choose-directory) | Map | Да | Диалог выбора папки |
| [gui:play-sound](#play-sound) | Map | Нет | Возпроизвести звук |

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
### <a name="register-simple-action"></a>gui:register-simple-action
#### Данные: Map<String, Object>

    name: String
    msgTag: String
    msgData: Object (опционально)

Регистрирует пункт меню в контекстном меню программы. При выборе пункта меню будет вызвано действие с тегом msgTag и msgData (null, если не указать).

Действия автоматически удавляются при выгрузке плагина, который их зарегистрировал.

Рекомендуется не обращаться напрямую к плагину gui, а использовать альтернативу DeskChan:register-simple-action.

---
### <a name="register-simple-actions"></a>gui:register-simple-actions
#### Данные: List<Map<String, Object>>

    name: String
    msgTag: String
    msgData: Object (опционально)

Регистрирует подменю из пунктов в контекстном меню программы. При выборе одного из пунктов меню будет вызвано соответствующее ему действие с тегом msgTag и msgData (null, если не указать).

Действия автоматически удавляются при выгрузке плагина, который их зарегистрировал.

Рекомендуется не обращаться напрямую к плагину gui, а использовать альтернативу DeskChan:register-simple-actions.

---
### <a name="say"></a>gui:say
#### Данные: Map<String, Object>

    text: String
    skippable: Boolean (опционально)
    characterImage: String (опционально)
    timeout: Integer (опционально)
    priority: Integer (опционально)
    partible: Boolean (опционально)

Вывести сообщение с текстом text. При этом на время показа сообщения может быть изменена картинка персонажа на указанную в characterImage (из скина, если текущий скин не содержит данного изображения, будет использовано normal).

Сообщение будет закрыто по клику пользователя или по timeout (указывается в миллисекундах, нулевое значение отключает автоматическое закрытие сообщения, при отсутствии значения будет использоваться значение по умолчанию, которое можно настраивать пользователь).

Для сообщения можно задать приоритет. По умолчанию он равен 1000. Каждое сообщение висит как минимум половину своего таймаута. Если посылается запрос на отображение сообщения, когда уже висит "облачко" с другим, то программа руководствуется следующими правилами:

 - если приоритет нового сообщения больше, чем предыдущего, то через половину таймаута старого новое отображается сразу поверх старого;
 - если приоритет равен или ниже, то сообщение будет отображено после полного таймаута предыдущего и всех остальных более приоритетных сообщений в очереди;
 - если приоритет равен нулю или меньше, то сообщение считается неважным и не будет запланировано к отображению вообще.

Если указано skippable=false, то сообщение останется в очереди, когда его перекрывает сообщение с более высоким приоритетом. Во всех остальных случаях сообщение будет сразу удалено из очереди, если его перекроет сообщение с более высоким приоритетом.

Если указано partible=false, то сообщение показывается так, как есть. Иначе программа может при необходимости поделить его на части и отдекорировать другим образом.

Рекомендуется вместо прямого обращения к плагину gui использовать альтернативу DeskChan:say.

---
### <a name="say2"></a>gui:say
#### Данные: String

    текст сообщения

Смотреть gui:say выше. Все остальные аргументы по умолчанию.

Рекомендуется вместо прямого обращения к плагину gui использовать альтернативу DeskChan:say.

---
### <a name="set-image"></a>gui:set-image
#### Данные: String

    Название картинки

Изменить текущую картинку персонажа. Используется, если никакое сообщение не отображается, либо текущее сообщение не переопределяет картинку.

Если картинка с таким именем не содержится в текущем скине, то будет использовано normal.

---
### <a name="change-skin"></a>gui:change-skin
#### Данные: String или Path

    путь к скину

Меняет текущий скин. Изменение будет сохранено в настройках.

---
### <a name="set-skin-filter"></a>gui:set-skin-filter
#### Данные: Map<String, Object>

    red: Float
    green: Float
    blue: Float
    opacity: Float

Накладывает указанный цветовой фильтр на персонажа. Если все переданные значения равны единице, то фильтр сбрасывается.

---
### <a name="change-skin-opacity"></a>gui:change-skin-opacity
#### Данные: Map<String, Object>

    absolute: float
      или
    relative: float

    save: boolean (опционально)

Изменяет непрозрачность персонажа. Чем меньше значение, тем прозрачнее изображение. Значение можно задать абсолютно (absolute) либо относительно текущего уровня (relative).

Дополнительный параметр save позволяет указать, нужно ли сохранить изменение в настройках. По умолчанию все изменения не сохраняются.

---
### <a name="hide-character"></a>gui:hide-character
#### Данные: Нет

Прячет персонажа.

---
### <a name="show-character"></a>gui:show-character
#### Данные: Нет

Возвращает видимость персонажа.

---
### <a name="send-character-front"></a>gui:send-character-front
#### Данные: Нет

Переносит персонажа на передний план поверх всех окон. Режим отображения персонажа при этом не меняется.

---
### <a name="change-balloon-timeout"></a>gui:change-balloon-timeout
#### Данные: Map<String, Object>

    value: Double
    save: boolean (опционально)

Изменяет задержку на сообщениях на value. Указывается в мс.

Дополнительный параметр save позволяет указать, нужно ли сохранить изменение в настройках. По умолчанию все изменения не сохраняются.

---
### <a name="change-balloon-opacity"></a>gui:change-balloon-opacity
#### Данные: Map<String, Object>

    value: Double
    save: boolean (опционально)

Изменяет непрозрачность облачка на value. Чем меньше значение, тем прозрачнее изображение. Указывается в числе от 0.0 до 1.0.

Дополнительный параметр save позволяет указать, нужно ли сохранить изменение в настройках. По умолчанию все изменения не сохраняются.

---
### <a name="change-layer-mode"></a>gui:change-layer-mode
#### Данные: Map<String, Object>

    value: String
    save: boolean (опционально)

Изменяет режим положения окна на value. Возможные значения: "ALWAYS_TOP", "TOP_IF_MESSAGE", "ALWAYS_NORMAL".

Дополнительный параметр save позволяет указать, нужно ли сохранить изменение в настройках. По умолчанию все изменения не сохраняются.

---
### <a name="change-balloon-position-mode"></a>gui:change-balloon-position-mode
#### Данные: Map<String, Object>

    value: String
    save: boolean (опционально)

Изменяет режим положения облачка на value. Возможные значения: "AUTO", "ABSOLUTE", "RELATIVE".

---
### <a name="resize-character"></a>gui:resize-character
#### Данные: Map<String, Object>

    scaleFactor: float
      или
    zoom: float
      или
    width: int
      или
    height: int

    save: boolean (опционально)

Увеличивает или уменьшает размер спрайта в зависимости от заданного параметра, в качестве которого может быть либо абсолютное значение масштаба (scaleFactor), либо его относительное изменение в зависимости от текущего значения (zoom), либо конкретные значения ширины (width) или высоты (height).

Параметры рассматриваются в указанном порядке. Если будет передано несколько аргументов, то будет использован первый совпавший, а остальные будут проигнорированы. Поэтому, например, ширина и высота не могут использоваться одновременно! Программа следит за сохранением пропорций изображения.

Дополнительный параметр save позволяет указать, нужно ли сохранить изменение в настройках. По умолчанию все изменения не сохраняются.

---
### <a name="setup-options-tab"></a>gui:setup-options-tab
#### Данные: Map<String, Object>

    name: String
    msgTag: String (опционально)
    controls: List<Map<String, Object>>

Создаёт или перерисовывает уже существующую вкладку настроек для плагина, отправившего это сообщение (автоматически удаляется при его выгрузке). В качестве содержимого вкладки выступают элементы, перечисленные в controls.

Если указан параметр msgTag, то на вкладку будет добавлена кнопка "Сохранить", которая при нажатии отправляет сообщение с указанным тегом и со значениями элементов управления. 

Полная справка по элементам в статье "Элементы управления".

---
### <a name="setup-options-submenu"></a>gui:setup-options-submenu
#### Данные: Map<String, Object>

    name: String
    msgTag: String (опционально)
    onClose: String (опционально)
    controls: List<Map<String, Object>>

Аналогично предыдущему. Если передан тег onClose, вам придёт уведомление о том, что окно закрыто.

---
### <a name="update-options-tab"></a>gui:update-options-tab
#### Данные: Map<String, Object>

    name: String
    msgTag: String (опционально)
    controls: List<Map<String, Object>>
        id: String
        value: Object
        disabled: Boolean

Обновляет поля уже созданной вкладки в опциях только для указанных в массиве элементов. Остальные поля не претерпевают никаких изменений.

Полная справка по элементам в статье "Элементы управления".

---
### <a name="update-options-submenu"></a>gui:update-options-submenu
#### Данные: Map<String, Object>

    name: String
    msgTag: String (опционально)
    controls: List<Map<String, Object>>
        id: String
        value: Object
        disabled: Boolean

Аналогично предыдущему

---
### <a name="show-custom-window"></a>gui:show-custom-window
#### Данные: Map<String, Object>

    name: String (опционально)
    msgTag: String (опционально)
    controls: List<Map<String, Object>>

Создаёт и отображает обычное отдельное окно с указанными в controls элементами.

Если указан параметр msgTag, то на вкладку будет добавлена кнопка "Сохранить", которая при нажатии отправляет сообщение с указанным тегом и со значениями элементов управления.

Полная справка по элементам в статье "Элементы управления".

---
### <a name="show-custom-submenu"></a>gui:show-custom-submenu
#### Данные: String

Открывает заранее созданное окно настроек плагина под указанным именем.

---
### <a name="show-custom-submenu2"></a>gui:show-custom-submenu
#### Данные: Map<String, Object>

    owner: String
    menu: String

Открывает заранее созданное окно настроек плагина owner под именем menu. Для случаев, когда запрос на открытие окна отправляется вне вашего плагина (например через кнопку из GUI).

---
### <a name="show-notification"></a>gui:show-notification
#### Данные: Map<String, Object>

    name: String
    text: String

Показывает окно сообщения с названием name и текстом text.

---
### <a name="choose-files"></a>gui:choose-files
#### Данные: Map<String, Object>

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
#### Данные: Map<String, Object>

    title: String (опционально)
    initialDirectory: String (опционально)

#### Ответное сообщение: Map<String, Object>
  
    path: String

Отображает диалоговое окно, позволяющее пользователю выбрать папку. В ответ приходит строка с путём (path) до выбранной директории. С помощью параметра title можно изменить заголовок окна, а используя initialDirectory — начальную директорию.

---
### <a name="play-sound"></a>gui:play-sound
#### Данные: Map<String, Object>

    file: String 
    volume: Float (опционально)

Проигрывает звук, находящийся по адресу file, с громкостью volume.