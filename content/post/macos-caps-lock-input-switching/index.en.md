---
title: "Switching Keyboard Layouts with Caps Lock on macOS"
description: "Use Caps Lock to switch keyboard layouts and its LED to show
  when Russian is active"
date: 2026-12-05T14:12:39+03:00
tags: [macOS]
image: caps-lock-cover.jpg
---

Obviously, if English isn't your first language, you end up switching keyboard
layouts a lot. On just about every system except macOS, that usually means using
a keyboard shortcut. I think Caps Lock is the easiest key to reach. On Linux,
all you need is a setting like `grp:caps_toggle`. Macs have a dedicated Globe
key (🌐/Fn). Good idea, but I still have to stretch my pinky to reach it. It
sometimes misses presses, too, because of delays in how special keys are
handled. Caps Lock also has an LED that can show you which layout is active.
That's what Linux does by default when you set Caps Lock to switch layouts.

Of course, Apple has already decided for you, so there's no easy fix. Time to
dig out the duct tape. First up, let's get Caps Lock to switch layouts.

macOS has a built-in setting to switch layouts with Caps Lock. There's a catch,
though. It handles special keys in a weird way, so if you start typing right
after pressing Caps Lock, the layout just doesn't switch. Maybe the system
thinks it was an accidental tap or is waiting for a key combination. As usual,
macOS thinks it knows better than you. I tried getting rid of the delay with
`hidutil property --set '{"CapsLockDelayOverride":0}'`. No luck.

So I went the long way around and remapped Caps Lock to F18 (or another function
key). I started out with
[Karabiner-Elements](https://karabiner-elements.pqrs.org/), but `hidutil` itself
turned out to be a cleaner way to do it, with no extra software. macOS then
sees a regular keypress, and the weird delay goes away.

## Remap Caps Lock to F18

Here's the command.

```bash
hidutil property --set '{
  "UserKeyMapping": [{
    "HIDKeyboardModifierMappingSrc": 0x700000039,
    "HIDKeyboardModifierMappingDst": 0x70000006D
  }]
}'
```

Unfortunately, the remap only lasts until you reboot, so let's have `launchd`
apply it.

Create the agent file at `~/Library/LaunchAgents/com.local.caps-to-f18.plist`.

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

Now load the agent into the current session.

```sh
plutil -lint "$HOME/Library/LaunchAgents/com.local.caps-to-f18.plist"
launchctl bootstrap "gui/$(id -u)" "$HOME/Library/LaunchAgents/com.local.caps-to-f18.plist"
```

## Set F18 to switch layouts

Now let's tell macOS to use F18 to switch layouts.

1. In **System Settings → Keyboard → Text Input → Edit**, turn off the built-in
   Caps Lock layout switch if it was enabled.
2. In **System Settings → Keyboard → Keyboard Shortcuts → Input Sources**,
   enable **Select next source in Input menu**. Click the shortcut on the
   right and press Caps Lock. It should register as F18.

![F18 assigned to switch keyboard layouts](macos-input-sources-f18.png)

## Use the LED to show the active layout

Install and launch [Hammerspoon](https://www.hammerspoon.org/) with Lua support
by following the [setup instructions](https://www.hammerspoon.org/go/#setup).
Add this snippet to `~/.hammerspoon/init.lua` and choose **Reload Config** from
the Hammerspoon menu. The script turns on the LED when the input source ID
contains `russian`. The light goes off for the English layout. On startup, the
script sets the LED to match the current layout.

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

![Hammerspoon log showing the Caps Lock LED state](hammerspoon-console.png)
