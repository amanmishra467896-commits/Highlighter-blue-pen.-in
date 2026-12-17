# Screen Highlighter (Personal Android Floating Overlay)

A lightweight, ad-free Android floating highlighter pen that works **on top of any app** (PDF readers, YouTube, Chrome, Telegram, SSC study apps).

## How It Works (Concept)
- **Draw Mode (`✓`):** The full-screen transparent overlay intercepts finger touches to paint smooth, translucent highlighter strokes.
- **Pass-Through Mode (`✎`):** Adds `FLAG_NOT_TOUCHABLE` so your highlights stay visible while touches pass straight through to scroll and tap the app underneath.
- **Software Clear Layer:** The eraser uses `PorterDuff.Mode.CLEAR` on an offscreen layer so erasing removes ink cleanly without turning black.

## Build the APK Without a PC (Using GitHub Actions on Your Phone)
1. Unzip `ScreenHighlighter.zip` on your phone (or upload the extracted files).
2. Create a free repository on [GitHub](https://github.com) and upload all files (keep the `.github/workflows/build-apk.yml` folder structure intact).
3. Open the **Actions** tab in your GitHub repo and wait ~2 minutes for **Build Android APK** to finish (you can also tap **Run workflow**).
4. Open the finished run and download **ScreenHighlighter-debug-apk** (`.zip`), extract `app-debug.apk`, and install it.

## Poco M6 5G (HyperOS / MIUI) Setup
1. Open the app and tap **Grant Display Over Other Apps**.
2. Go to **Settings → Apps → Manage apps → Screen Highlighter → Other permissions** and enable **Display pop-up windows while running in the background**.
3. Set **Battery saver** to **No restrictions** so HyperOS does not close the floating bubble.
