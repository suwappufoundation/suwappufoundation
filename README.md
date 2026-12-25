# Suwappu Foundation

A new way to swap — Suwappu is cross-chain DEX infrastructure for humans and AI agents, letting you swap across 40+ chains from Telegram and the web terminal, or 18 through the agent API. See [suwappu.bot](https://suwappu.bot) and [suwappu.bot/docs](https://suwappu.bot/docs).

## Overview

This repository contains the Suwappu Foundation landing page: a retro terminal-style single-page site that presents an overview of the product in a typewriter animation.

### Features

- **Terminal aesthetic** — Retro green-on-black CRT look with ASCII art
- **Typewriter animation** — Content types out character-by-character
- **Interactive choices** — Users can press `J` to join or `S` to stay
- **Accessible** — Keyboard navigation, screen reader support, respects `prefers-reduced-motion`
- **Mobile-friendly** — Responsive layout with touch-friendly controls
- **Zero dependencies** — Single HTML file, no build step required

## View Locally

Simply open `index.html` in any modern browser:

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Windows
start index.html
```

Or use a local server:

```bash
# Python 3
python -m http.server 8000

# Node.js (npx)
npx serve .

# Then visit http://localhost:8000
```

## Deploy

### GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Under **Source**, select the branch (e.g., `main`) and folder (`/ (root)`)
4. Click **Save** — your site will be live at `https://<username>.github.io/suwappufoundation/`

### Other Static Hosts

Upload `index.html` to any static hosting provider:

- **Vercel** — `vercel deploy`
- **Netlify** — Drag & drop the folder or connect the repo
- **Cloudflare Pages** — Connect the repo and deploy
- **IPFS** — Pin the file for decentralized hosting

## Customization

### Change the Whitepaper Text

Edit the text inside `<pre id="output">` in `index.html`. The script types out whatever it finds there, and visitors without JavaScript see the same text at once.

Keep product claims in step with the product repository: chain and router counts come from `showcase/src/data/stats.generated.json` (use `agentApiChains`, not `platformChains`, for the API, MCP and SDK), and maturity from `docs/product-status.md`.

### Adjust Typing Speed

Modify the `speeds` object in the script:

```javascript
const speeds = {
    slow: { base: 60, variance: 40 },
    normal: { base: 15, variance: 20 },
    fast: { base: 2, variance: 5 }
};
```

- `base` — Minimum delay in milliseconds
- `variance` — Random additional delay

### Update Branding / Colors

All styles are in the `<style>` block. Key CSS variables to look for:

| Element | Property | Default |
|---------|----------|---------|
| Page background | `background-color` | `#000` |
| Terminal background | `background-color` | `#0a0a0a` |
| Text / Accent | `color`, `border-color` | `#00ff41` |
| Glow effect | `box-shadow` | `rgba(0, 255, 65, ...)` |

### Change the CTA Link

The links under "Launch Suwappu" are plain HTML in `<nav id="launch">`. The one shown after pressing `J` is in the `handleChoice` function:

```javascript
link.href = 'https://suwappu.bot';
```

### Add Meta / Social Images

Add an `og:image` and `twitter:image` meta tag in the `<head>`, and set `twitter:card` back to `summary_large_image`:

```html
<meta property="og:image" content="https://yourdomain.com/og-image.png">
<meta name="twitter:image" content="https://yourdomain.com/twitter-image.png">
```

## Accessibility Notes

- Users who prefer reduced motion see the full content instantly (no typing animation)
- All interactive elements are keyboard-accessible
- The reply to your choice is announced to screen readers through a `role="status"` region
- Browser shortcuts such as Ctrl+S are left alone
- After choosing with a button, keyboard focus moves to the reply
- Visual controls (Skip, Speed, Restart) complement keyboard shortcuts

## License

MIT
