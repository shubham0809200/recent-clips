# Recent Clips — an Übersicht desktop widget for macOS

![Recent Clips widget](screenshot.png)

A small panel in the bottom‑right corner of your desktop that keeps the **last 20 things you copied**. **Click any clip to copy it back** to your clipboard ("COPIED" flashes in green), then paste it anywhere. **Click the small × at the start of a clip to remove it** from the list.

- The panel has a fixed height and scrolls to show older clips.
- Your newest clip is at the top; a counter shows how many are saved.
- Clips are saved exactly as copied (line breaks and special characters included), up to 10,000 bytes each.
- Clicking an older clip moves it back to the top.
- Hover a clip to see **×** (remove) on the left and **COPY** on the right. A removed clip stays gone even if it's still on your clipboard, until you copy it again.

## Install

1. Install [Übersicht](https://tracesof.net/uebersicht/) (free, open source), or with Homebrew:
   ```bash
   brew install --cask ubersicht
   ```
2. Download [`recent-clips.widget.zip`](recent-clips.widget.zip), unzip it, and copy the `recent-clips.widget` folder into your widgets folder:
   ```bash
   cp -R recent-clips.widget "$HOME/Library/Application Support/Übersicht/widgets/"
   ```
3. Übersicht picks it up automatically.

If clicking a clip does nothing, open Übersicht's **Preferences** from the **Ü** menu‑bar icon and check its interaction setting.

## Privacy

This widget shows everything you copy on your desktop, **including passwords and one‑time codes**. The last 20 clips are stored in `/tmp/ubersicht_clip_history.b64`, and your latest copy in `/tmp/ubersicht_clip_seen.b64`. Both are unencrypted (base64, easily decoded), and macOS clears them when you restart. Don't use it if others can see your screen or you share your screen often.

Nothing is sent over the network. The widget only uses built‑in macOS command‑line tools such as `pbpaste`, `pbcopy`, `base64` and `grep`.

## Works with

Runs side by side with other Übersicht widgets, for example [Midnight Clock](https://github.com/shubham0809200/midnight-clock). It uses its own folder and its own files in `/tmp`, and sits in the bottom‑right corner.

## License

[MIT](LICENSE)
