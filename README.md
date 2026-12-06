# Android Help Panel

A simple, offline-friendly web app that gives step-by-step guides for common Android phone problems. Open the panel, tap a topic such as **Factory Reset (Format)**, and follow the guide.

> Course project. Built with plain HTML, CSS and JavaScript. No frameworks, no installation.

**Live demo:** https://urazavci.github.io/android-help-panel/

## Features

- 28 troubleshooting topics in one panel
- Step-by-step guides with checkboxes and a progress bar
- Warnings for risky actions (for example: back up before a factory reset)
- Instant search across all topics
- Turkish / English language switch (one button)
- Light and dark theme
- Mobile-first layout, works on any Android phone browser
- Progress is saved in the browser (localStorage)
- Single file, works offline

## Topics

| Category | Topics |
|---|---|
| System | Factory reset (format), slow phone, frozen screen, system update, phone info |
| Power | Battery drains fast, phone not charging, overheating |
| Storage and data | Storage full, backup and restore, recover deleted photos, transfer files to PC |
| Network | Wi-Fi problems, no signal / SIM issue, hotspot, Bluetooth |
| Apps | App crashes, Play Store errors, notifications not working |
| Security | Forgot screen lock, ads / virus suspicion, Google account |
| Hardware | Camera, sound, touchscreen, auto-rotate |
| Tips | Screenshot and screen recording, language and keyboard |

## How to use

**On a phone**
1. Open the live demo link in Chrome, or download `index.html` and open it with Chrome.
2. Optional: Chrome menu > *Add to Home screen* to use it like an app.

**On a computer**
1. Clone the repository or download the ZIP.
2. Double-click `index.html`.

```bash
git clone https://github.com/urazavci/android-help-panel.git
cd android-help-panel
```

## Project structure

```
android-help-panel/
├── index.html   # the whole app (HTML + CSS + JS)
└── README.md
```

## How it works

All topics live in one JavaScript array (`T`). Each topic has an id, icon, title, short description, optional warning, a list of steps, and an optional note. The panel builds the cards from this array, and the guide view builds the step list. To add a new topic, add one object to the array.

```js
{
  id: "example",
  ic: "📱",
  t: "Topic title",
  d: "Short description.",
  w: "Optional warning.",
  s: ["Step 1", "Step 2"],
  n: "Optional note."
}
```

## Notes

- Menu names differ between brands (Samsung, Xiaomi, Pixel) and Android versions. If a menu is missing, use the search box inside Android Settings.
- The guides are general help, not a replacement for official support.

## Author

Your Name – Computer Programming Program – Vocational English course project – 2026

## License

MIT
