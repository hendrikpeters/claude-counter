# Claude Counter (60-min cache)

Shows right inside claude.ai:

- **Token count** of the current chat, with a bar against the context window
- **Cache timer**: how long the chat stays in the prompt cache ("cached for 59:12")
- **Red warning** when the cache has expired and your next message has to re-read the whole chat
- **Usage bars** for the session (5 hours), the week and Fable below the message box

**Cache warm:** the timer shows how long the next message stays cheap.

![Cache timer](images/cache-timer.png)

**Cache expired:** the red badge warns before you send an expensive message.

![Cache expired](images/cache-expired.png)

## Install

**Recommended: Firefox or Chrome / Edge.** Safari works too, via a free helper app.

### Firefox (recommended)

One click, updates install automatically.

1. Click **[Install for Firefox](https://github.com/hendrikpeters/claude-counter/releases/latest/download/claude-counter.xpi)**.
2. Confirm **Continue to installation** and **Add**.
3. Reload claude.ai.

### Chrome / Edge (recommended)

Takes about 3 minutes. You only need Chrome itself, no extra add-ons.

**1. Download and unzip**

1. Click **[claude-counter-chrome.zip](https://github.com/hendrikpeters/claude-counter/releases/latest/download/claude-counter-chrome.zip)** to download it.
2. Open your **Downloads** folder.
   - **Windows:** right-click the zip > **Extract All…** > **Extract**.
   - **Mac:** double-click the zip.
3. You now have a folder called **claude-counter**. Move it somewhere you'll keep it, e.g. **Documents**. Don't delete or move it later, Chrome loads the extension from there.

**2. Load it into Chrome**

1. Click into Chrome's address bar, type `chrome://extensions` and press Enter.
   (Or: the **⋮** menu top right > **Extensions** > **Manage Extensions**.)
2. Top right of that page: turn on the **Developer mode** switch.
3. Three new buttons appear top left. Click **Load unpacked**.
4. In the window that opens, go to the **claude-counter** folder from step 1, click it once and click **Select folder** (Mac: **Select**).
   Pick the folder that directly contains `manifest.json`, not a folder around it.
5. The card **Claude Counter (60-min cache)** now shows in the list. Done.
6. Reload claude.ai.

Optional: click the puzzle icon 🧩 next to the address bar and the pin next to Claude Counter to keep its icon visible (click it for settings).

**Edge:** same steps, but type `edge://extensions`. The **Developer mode** switch is in the left sidebar, **Load unpacked** at the top.

**Updating:** download the new zip, replace the contents of your **claude-counter** folder with the new files, then on `chrome://extensions` click the round arrow ⟳ on the Claude Counter card.

<details>
<summary>Prefer automatic updates? Use the userscript instead</summary>

1. Install the [Violentmonkey](https://chromewebstore.google.com/detail/violentmonkey/jinjaccalgkegednnccohejagnlnfdag) extension.
2. On `chrome://extensions`, open Violentmonkey's **Details** and turn on **Allow user scripts**.
3. Click **[Install the script](https://raw.githubusercontent.com/hendrikpeters/claude-counter/main/userscript/claude-counter.user.js)** and confirm **Install**.
4. Reload claude.ai.

</details>

### Safari (Mac)

Safari can't load extensions from a file, so it runs the script through the free, open-source [Userscripts](https://github.com/quoid/userscripts) app. Updates install automatically.

1. Install the [Userscripts](https://apps.apple.com/app/userscripts/id1463298887) app from the Mac App Store.
2. Safari > Settings > Extensions: enable **Userscripts** and allow it on claude.ai.
3. Open **[the script](https://raw.githubusercontent.com/hendrikpeters/claude-counter/main/userscript/claude-counter.user.js)**, click the Userscripts icon in the toolbar and choose **Install**.
4. Reload claude.ai.

If you already have another Claude Counter installed, disable it first, or you'll see two counters.

## What's different in this fork

Fork of [swap407/claude-counter](https://github.com/swap407/claude-counter), which builds on [she-llac/claude-counter](https://github.com/she-llac/claude-counter). Changes:

| Change | Why |
|---|---|
| Cache timer 60 min instead of 5 min | Measured on 2026-12-12: cache still warm after 55 min, expired after 65 min (claude.ai chat, paid plan) |
| Red "Cache expired" badge in the title bar | So nobody sends an expensive message into a cold chat without noticing |
| Context window: unknown models default to 1M | Opus 5.5, Fable 5.x and Sonnet 5.5 have 1M in chat; only older models are listed as smaller |
| Fallback anchor for the title bar | claude.ai renamed the title element; without it the timer didn't show |

## Usage

- **Settings:** right-click the usage bars or the token count.
- **Context bar scale:** leave it on **Auto**.
- **Hover** over the token count, the timer or the red badge for details.

## What the display means

- **cached for mm:ss:** while the timer runs, your next message is cheap. Every reply from Claude resets it to 60:00.
- **⚠ Cache expired:** your next message re-reads the whole chat plus the system prompt at full price. This is a one-time cost; after that the chat is cached again. If you're switching topics, start a new chat instead, it skips the old history. Don't ask the old chat for a summary first: that message pays the full re-read too.
- The token count is an estimate and excludes the system prompt, which adds a large fixed amount to every request.

## Troubleshooting

If nothing shows up: open the console (`F12`), run `dispatchEvent(new Event('cc:debug'))` and open an issue with the output.

## License

MIT, see [LICENSE](LICENSE). Original code by she-llac and swap407.
