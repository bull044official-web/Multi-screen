# MultiView Studio: 1–1,000 screen browser workspace

This project is an **original standalone HTML/CSS/JavaScript website**, inspired by the functionality of the user-supplied Multi View Browser Android APK. It does **not** copy the APK's proprietary source code.

## Use it

Open `index.html` in a modern browser (Chrome, Edge, Firefox). For public access, upload the file to any static host such as Netlify, Vercel or GitHub Pages. No build step or third-party dependencies.

## Implemented features

- Select **1 to 1,000 screen slots** with stepper, numerical input, slider or presets (4 / 12 / 25 / 100 / 500 / 1,000).
- Responsive grid with 2, 3, 4, 5, 6, 8 or 10 desktop columns.
- Assign one URL to all screens; set a different URL and custom name for each screen.
- Start or pause embedded `iframe` previews on demand; **no more than 12 are live at once**. When the limit is reached, the oldest preview is paused.
- Open each assigned URL in a separate tab; search by screen number, custom name or address.
- Save count/layout/labels/URLs to localStorage; live frames deliberately do not persist across refreshes.
- Works as one local HTML file; no accounts, API keys, server or dependencies.
- Input restrictions to standard HTTP(S) URLs (no `javascript:`, `data:`, URL credentials, etc.).

## Important technical limitations

- **1,000 configurable slots is not 1,000 simultaneous web browsing processes**. Loading 1,000 iframes could exhaust browser memory, network and CPU. This design intentionally limits live embeds to 12.
- Some sites refuse to be embedded through `X-Frame-Options` or Content Security Policy `frame-ancestors`. A user-controlled website cannot bypass those security headers. Use the **Open in new tab** action when blocked.
- No auto-refresh/view-generation or automated interactions are included.
- This is a website, not an Android APK. To publish it as a mobile app later, use a suitable WebView or trusted wrapper with native security considerations.
- Local browser data may be lost if storage is cleared or private mode is used. Never store passwords in screen names/URLs.

## Structure

- `index.html` — complete site with styles and functionality.
- `README.md` — usage information.

## Testing

Verify the count presets, live preview limit, per-screen editing, local persistence, invalid URL handling, search, and desktop/mobile responsiveness in your browser.
