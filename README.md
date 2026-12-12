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

### Firefox: one click

1. Click **[Install for Firefox](https://github.com/hendrikpeters/claude-counter/releases/latest/download/claude-counter.xpi)**.
2. Confirm **Continue to installation** and **Add**.
3. Reload claude.ai.

Signed by Mozilla, updates install automatically.

### Chrome / Edge

**Option A: with automatic updates (recommended)**

1. Install the [Violentmonkey](https://chromewebstore.google.com/detail/violentmonkey/jinjaccalgkegednnccohejagnlnfdag) extension.
2. In `chrome://extensions` (or `edge://extensions`), open Violentmonkey's **Details** and turn on **Allow user scripts**.
3. Click **[Install the script](https://raw.githubusercontent.com/hendrikpeters/claude-counter/main/userscript/claude-counter.user.js)** and confirm **Install**.
4. Reload claude.ai.

**Option B: as a regular extension, no extra add-on**

1. Download **[claude-counter-chrome.zip](https://github.com/hendrikpeters/claude-counter/releases/latest/download/claude-counter-chrome.zip)** and unzip it to a folder you'll keep (e.g. Documents).
2. Open `chrome://extensions` (or `edge://extensions`) and turn on **Developer mode** (top right).
3. Click **Load unpacked** and select the `claude-counter` folder.
4. Reload claude.ai.

Option B does not update itself. For a new version, repeat steps 1 and 3 (replace the folder, then click the reload icon on the extension card). Don't delete or move the folder, or the extension stops working.

### Safari (Mac)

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
