# Volume+ Changelog

What has shipped, and what is being worked on right now. The **Unreleased**
section is work in progress that is not on the Marketplace yet.

Product page: https://marketplace.elgato.com/product/volume-eb2f8e95-7378-4b9f-9842-d8eefd78cc17

## Unreleased

- New **Num Lock badge** (Windows), for keyboards without lock lights. Turn it on in any widget's Badges row; it sits to the left of the Caps Lock badge. Off by default, so nothing changes unless you want it. Thanks to @JesusPwnsYa for the idea (#6).
- Headset battery: **Audeze Maxwell** support (USB dongle, Windows). Thanks to @JesusPwnsYa for testing it on a real headset (#4). The Maxwell 2 uses the same protocol and is included as a beta.
- German has been reviewed and corrected by a native speaker, thanks to @JesusPwnsYa (#5).

## 1.4.0

- New widget: **Stopwatch**. Press or tap to start and pause. On a dial, turn the knob while it is paused to reset (a dial's long press belongs to the keyboard); on a key, hold to reset. It shows minutes and seconds (hours once it passes an hour), with a bar that fills once per minute, and it keeps counting while you are on another Stream Deck page. Same accent color, background, and badges as the other widgets.
- Volume+ now speaks **Spanish, German, French, Japanese, Korean, and Chinese (Simplified and Traditional)** when Stream Deck is set to one of those languages: widget names, settings, and on-screen words. These are machine-drafted translations and a native speaker has not reviewed them yet. Spot something that reads wrong? Open a Translation issue on this repo.

## 1.3.0

- **macOS support** (macOS 12 or later). Volume, Microphone, Clock, and Timer all work on a Mac, with the Caps Lock and Game Mode badges, and the Timer offers the built-in macOS alert sounds. The headset battery badge is Windows only for now; Mac support for it is next.
- New widget: **Timer**. Turn the dial to set the time, press or tap to start and pause, hold to reset. When it runs out the display flashes and an alarm plays: pick one of the Windows alarm or ringtone sounds, or your own MP3 or WAV file, with its own volume and a Preview button. It keeps counting (and rings) while you are on another Stream Deck page.
- New clock faces: **7-segment**, **14-segment**, and **Dot matrix**, lit-LED displays where the unlit segments stay visible as a faint ghost in your accent color. All three show seconds and an AM/PM indicator, and the 14-segment and dot-matrix faces add a date line spelled out in letters ("FRI SEP 5") that follows your Date setting.
- Groundwork for other languages. Every widget name, setting, and on-screen word now comes from a per-language file, and the Clock writes dates the way your Stream Deck language does. Settings and labels are still English in this release: Spanish and Chinese drafts are in the repo waiting for native speakers to review them, and German, French, Japanese, and Korean are wanted. See [translations](https://github.com/smcneece/volume-plus/tree/main/translations).
- The Timer's dial hints now show "Long touch: Reset" in Stream Deck.
- Fixed a Clock or Timer title containing "&" or "<" (like "Tom & Jerry") leaving the widget blank.

## 1.2.0

- Performance: less background work while the plugin sits idle. The Game Mode badge no longer re-reads every Stream Deck profile file once a second (it reads one only when it actually changes), the clock stopped rebuilding its date formatter on every redraw, and the Volume and Microphone widgets stop repainting once their picture has settled instead of every half second. Opening a widget's settings no longer briefly stutters either. Lighter on CPU and disk, no change to what you see.
- Performance: the headset battery read no longer has any chance of briefly freezing the dial or clock, even in the rare case where a headset stops responding. It always worked, this just removes the last bit of theoretical stutter.
- Groundwork for Corsair wireless headset battery support, the next headset brand after HyperX. Still waiting on volunteers to confirm it on real hardware.
- The settings panel is more compact: Caps Lock and Headset Battery are one checkbox row now instead of two, and the Clock's 24-hour and Seconds toggles share a row too.
- The Clock's Face list is grouped into Digital and Analog now, and the names are shorter since the group already says which kind it is.
- Fixed the big digital clock face clipping a hair on the edge in plain 24-hour mode (no seconds).
- New widgets now start on whatever accent color you last picked on any Volume+ widget, instead of always defaulting to blue. Pick purple for Volume, add a Clock, it starts purple too.

## 1.1.0

- New: **Microphone** widget. The same control as Volume, for your input device. Rotate to set your mic level, press or tap to mute, target any capture device or the system default.
- New: **wireless headset battery badge**. A third status badge showing your headset's charge percent, read straight from the headset's own USB dongle with no vendor software, and nothing is written to your keyboard. Your headset is detected automatically. Confirmed on the SteelSeries Arctis 7 and Arctis Pro. SteelSeries Nova 7 and several HyperX models are built in and waiting on owner confirmation before they turn on.
- New: **flip clock** face, a mechanical split-flap display with its own card and digit colors. Seven clock faces total now.
- New: give the analog **second hand its own color**, separate from the widget accent. Set it to your accent for a one-color look.
- The big digital clock face is larger and no longer clips the time when seconds are on.
- The "digital + date" face now honors the Seconds toggle.
- The clock settings panel hides options that do not apply to the face you picked.
- Status badges are now the same size on every widget.
- The headset badge shows up within about five seconds of powering the headset on, instead of up to forty-five.

## 1.0.0

- First release. Two widgets for a Stream Deck: **Volume** (a full Volume Controller replacement) and **Clock**.
- **Volume**: rotate to adjust any output device by a step size you set, press or tap to mute, target a specific device or the system default. Speaker icon, percentage readout, and a colored bar. Works on a plain key too.
- **Clock**: six faces (big digital, digital with the date, classic analog, minimal analog, analog and digital combined, a day-progress ring). 12 or 24-hour, seconds, date formats, any time zone with the city shown as a caption.
- **Caps Lock** and **Game Mode** badges on both widgets, color-matched to your theme. Game Mode auto-detects a Corsair "Game Mode" action on your profile. Neither badge touches the keyboard.
- One accent color per widget. Transparent or solid clock background.
- Windows 10 or later.
