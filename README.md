# 🎨 Complexity CSS Themes

> Ready-to-paste custom CSS themes for the [Complexity](https://www.cplx.app) browser extension — supercharges [Perplexity AI](https://perplexity.ai).

## Themes

| Theme | Mode | Vibe |
|---|---|---|
| **Void Purple** | Dark | Pure black + violet–pink gradient |
| **Mono Paper** | Light | Warm off-white + serif editorial |
| **Deep Ocean** | Dark | Midnight navy + sky-blue |
| **Forest Hacker** | Dark | Terminal green + JetBrains Mono |
| **Clay Warm** | Light | Parchment + amber + Lora serif |
| **Slate Pro** | Dark | Navy-slate, Linear/Notion-inspired |

## Usage

1. Open `complexity-css-themes.html` in your browser
2. Click **Copy CSS** on any theme card
3. Go to **perplexity.ai** → click the Complexity extension icon
4. Navigate to **Settings → Custom CSS**
5. Paste, save, and reload the page

## Whiteout Fix

These snippets avoid the common whiteout bug caused by `[class*="bg-white"]`.  
That Tailwind wildcard selector matches Perplexity's entire content wrapper.

**Safe selectors used instead:**
- `html, body` — always sets `background-color` **and** `color` together
- `:root { --color-background }` — overrides Perplexity's own CSS variables
- `main, [role="main"]` — scoped by semantic role, not fragile utility class
- `.fixed` — reliably targets the sidebar only

## Files

```
complexity-css-themes.html   ← Open in browser, click Copy CSS
README.md
```

## Credits

Built with Perplexity AI Assistant.  
Complexity extension by [pnd280](https://github.com/pnd280/complexity).
