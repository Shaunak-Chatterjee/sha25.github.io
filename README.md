# SC:// Portfolio

Personal portfolio for **Shaunak Chattopadhyay** -- Senior Product Security & AppSec Engineer.

**Live:** [sha25.github.io](https://sha25.github.io)

## Stack

- Single `index.html` -- zero dependencies, zero build step
- Inline CSS + JS, Google Fonts via CDN
- GitHub Pages deployment

## Security

- Content-Security-Policy via meta tag
- No `innerHTML`, `eval`, or `document.write`
- No cookies, localStorage, or external JS
- All external links use `rel="noopener noreferrer"`
- `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`