---
title: "Удобное переключение раскладки на macOS через Caps Lock"
description: "Как назначить смену раскладки на Caps Lock и использовать
  его светодиод для русской раскладки"
date: 2026-12-05T14:12:39+03:00
tags: [macOS]
image: caps-lock-cover.jpg
---

Очевидно, что если твой родной язык не английский, приходится часто переключать
раскладку. На всех системах, кроме macOS, обычно используют какое-то сочетание
клавиш. На мой взгляд, самая удобная клавиша — Caps Lock. На Linux для этого
достаточно выставить в настройках опцию вида `grp:caps_toggle`. На маках сделали
отдельную клавишу Globe (🌐/Fn). Идея хорошая, но это всё равно хуже — туда
сложно дотянуться мизинцем. Она ещё и иногда не срабатывает из-за задержек при
обработке спецклавиш. А ещё на капслоке есть светодиод — можно использовать
его как индикатор раскладки (что по умолчанию и делается на линуксе при выборе
Caps Lock как кнопки переключения раскладки).

Естественно, в Apple всё решили за вас, поэтому простого решения не будет. Идем
в кладовку за костылями. Итак, шаг первый — научимся использовать Caps Lock
как кнопку переключения языка.

В macOS есть штатная настройка для смены раскладки по Caps Lock. Но тут есть
подвох — они странно обрабатывают спецклавиши, поэтому, если начать писать сразу
после нажатия Caps Lock, язык просто не переключается. Может быть, система
думает, что нажатие случайно, или ждёт сочетания клавиш. Как обычно, macOS
считает себя умнее пользователя. Я попробовал убрать эту задержку командой
`hidutil property --set '{"CapsLockDelayOverride":0}'`, но это
ничего не дало. Увы.

Поэтому пришлось пойти более сложным путём: переназначение Caps Lock на F18 (или
другую функциональную клавишу). Изначально я использовал для этого
[Karabiner-Elements](https://karabiner-elements.pqrs.org/), но нашлось более
элегантное решение без дополнительного софта: тот же самый `hidutil`. После
этого macOS обрабатывает клавишу Caps Lock как обычную клавишу, и странных
задержек там не возникает.

## Переназначаем Caps Lock на F18

Вот, собственно, команда:

```bash
hidutil property --set '{
  "UserKeyMapping": [{
    "HIDKeyboardModifierMappingSrc": 0x700000039,
    "HIDKeyboardModifierMappingDst": 0x70000006D
  }]
}'
```

К сожалению, работает только до перезагрузки, поэтому пропишем её в `launchd`:

Создадим файл агента как `~/Library/LaunchAgents/com.local.caps-to-f18.plist`.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.local.caps-to-f18</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/hidutil</string>
        <string>property</string>
        <string>--set</string>
        <string>{"UserKeyMapping":[{"HIDKeyboardModifierMappingSrc":0x700000039,"HIDKeyboardModifierMappingDst":0x70000006D}]}</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
</dict>
</plist>
```

Теперь надо загрузить агент в текущую сессию.

```sh
plutil -lint "$HOME/Library/LaunchAgents/com.local.caps-to-f18.plist"
launchctl bootstrap "gui/$(id -u)" "$HOME/Library/LaunchAgents/com.local.caps-to-f18.plist"
```

## Назначаем F18 на смену раскладки

Теперь настроим систему на использование F18 как переключателя раскладки.

1. В **Системные настройки → Клавиатура → Ввод текста → Изменить** нужно
   отключить штатное переключение по Caps Lock, если оно было включено.
2. В **Системные настройки → Клавиатура → Сочетания клавиш → Источники ввода**
   включить **«Выбрать следующий источник ввода в меню ввода»**, кликнуть по
   выбору клавиши справа, нажать Caps Lock — должен записаться F18.

![Переключение раскладки по F18 в macOS](macos-input-sources-f18.png)

## Используем светодиод как индикатор раскладки

Установим и запустим [Hammerspoon](https://www.hammerspoon.org/) с поддержкой
Lua по [инструкции](https://www.hammerspoon.org/go/#setup). Добавим этот
фрагмент в `~/.hammerspoon/init.lua` и выберем **Reload Config** в меню
Hammerspoon.
Скрипт включает лампочку, когда в идентификаторе источника ввода есть
`russian`. Для английской раскладки лампочка гаснет. При запуске скрипт
сразу выставляет состояние для текущей раскладки.

```lua
local function updateCapsLED()
    local source = hs.keycodes.currentSourceID() or ""
    local russian = source:lower():find("russian", 1, true) ~= nil

    local ok = hs.hid.led.set("caps", russian)

    print(string.format(
        "[caps-led] source=%s layout=%s led=%s ok=%s",
        source,
        hs.keycodes.currentLayout() or "?",
        russian and "ON" or "OFF",
        tostring(ok)
    ))
end

capsLEDWatcher = hs.distributednotifications.new(
    updateCapsLED,
    "com.apple.Carbon.TISNotifySelectedKeyboardInputSourceChanged"
)
capsLEDWatcher:start()

updateCapsLED()
```

![Состояние LED в консоли Hammerspoon](hammerspoon-console.png)
