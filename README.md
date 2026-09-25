# clipr-ai-embed

Minimal **public** HTTPS parent page for Clipr AI’s in-app Twitch VOD preview.

Twitch’s embed CSP requires a real HTTPS page origin. The mobile app loads this page in a WebView and passes `parent=mohdali236.github.io` (hostname only) to `player.twitch.tv`.

## Live URL (set this in Clipr)

```text
https://mohdali236.github.io/clipr-ai-embed/twitch.html
```

In Clipr AI mobile (`apps/mobile/.env`):

```bash
EXPO_PUBLIC_TWITCH_EMBED_PAGE=https://mohdali236.github.io/clipr-ai-embed/twitch.html
```

See also `docs/TWITCH_EMBED_SETUP.md` in [mohdali236/clipr-ai](https://github.com/mohdali236/clipr-ai).

## Query params

| Param | Required | Notes |
|-------|----------|--------|
| `video` | yes (or `vod`) | Helix numeric VOD id; leading `v` is stripped |
| `vod` | alternate | Same as `video` |

Example:

`https://mohdali236.github.io/clipr-ai-embed/twitch.html?video=1234567890`

## Hosting

- GitHub Pages from `main` / root (free).
- This repo is intentionally public and contains **no** API secrets, Client IDs, or analytics.
- The embed only iframes the official Twitch player.

## Local check

Open `twitch.html` via any static HTTPS host with hostname matching `parent`, or use the live Pages URL above.
