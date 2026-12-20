# <img src="android-chrome-192x192.png" width="32" height="32" align="center" alt="ToastLang Logo"> ToastLang

**ToastLang** (`.toast`) is a lightweight, brace-based web markup language and live compiler that turns clean, human-readable syntax into responsive HTML webpages—complete with a zero-setup browser playground and an official VS Code extension.

### [**Try the Live Playground**](https://wyattlatz-wq.github.io/ToastLang/) &nbsp;|&nbsp; [**Read the Official Docs / Wiki**](https://wyattlatz-wq.github.io/ToastLang/docs.html) &nbsp;|&nbsp; [**Download v1.0.0 Release**](https://github.com/wyattlatz-wq/ToastLang/releases/tag/v1.0.0)

---

## Features

* **Zero-Setup Browser Playground:** Live split-screen editor (`index.html`) with real-time compilation, syntax error reporting, `localStorage` auto-save, `.toast` file import/export, and one-click standalone `.html` website exporting.
* **Official VS Code Extension (`toastlang-syntax`):** Includes full syntax highlighting, auto-closing `{ }` braces, custom `.toast` file icons, and a **live side-by-side preview panel** right inside VS Code.
* **Custom Compiler Pipeline:** Built from scratch in vanilla JavaScript (`sliceCrumbs()` → `parseToast()` → `bakeHTML()`).
* **Responsive Layouts & Themes:** Native `row` Flexbox grids and built-in card themes (`light`, `dark`, `gold`).
* **Rich Text, Lists & Media:** Inline formatting (`**bold**`, `*italic*`, `__underline__`, `~~strike~~`), bulleted and numbered lists, images, HTML5 videos, links, and interactive alert popups.
* **Self-Documenting:** ToastLang's official documentation (`docs.html`) is written and compiled entirely in ToastLang (`docs.toast`).

---

## Quick Start

### Option 1: Browser Playground (No Install)
1. Open the [**Live ToastLang Playground**](https://github.io) in any browser (or open `index.html` locally).
2. Write `.toast` code on the left and watch it bake into live HTML on the right.
3. Click **Export .html** anytime to download your creation as a standalone webpage.

### Option 2: VS Code Extension
1. Download **`toastlang-syntax-1.1.1.vsix`** from the [**Latest Release**](https://github.com).
2. In VS Code, open **Extensions** (`Ctrl + Shift + X`) → click **`...`** (top-right) → **Install from VSIX...** and select the downloaded `.vsix` file.
3. Open `showcase.toast` (or any `.toast` file) and click the **Open Preview** icon in the top-right editor bar (or press `Ctrl + Shift + P` → **ToastLang: Open Live Preview**).

---

## Quick Syntax Example

```text
// Hero card with gold theme & inline rich text
card "gold" {
  badge "ToastLang v1.0.0"
  title "Welcome to ToastLang"
  text "Supports **bold**, *italic*, __underline__, and ~~strikethrough~~ inline!"
  popup "Click Me" "ToastLang compiled and ran this alert!"
}

// Responsive side-by-side layout
row {
  card {
    subtitle "Lists"
    title "What's Included"
    list {
      li "Live browser playground"
      li "VS Code extension with live preview"
      li "One-click .html export"
    }
  }

  card "dark" {
    subtitle "Dark Theme"
    title "Clean Nesting"
    quote "sliceCrumbs() -> parseToast() -> bakeHTML()"
    link "Read the Full Docs" "https://github.io"
  }
}
```

**Want the full tag reference and customization guide?** Check out the [**Official ToastLang Docs**](https://github.io) (compiled from `docs.toast`).

---

## How to Add Custom Tags

You can invent new ToastLang keywords without modifying the lexer or parser:

1. **Register the tag** in `CUSTOM_TAGS` inside `index.html` (and `extension.js` for VS Code preview):
   ```javascript
   const CUSTOM_TAGS = {
     // ...existing tags
     note: { html: "div", class: "custom-note" }
   };
   ```
2. **Add its CSS** inside `<style id="toast-styles">` so it automatically carries over to exported `.html` files:
   ```css
   .custom-note { background: #e7f5ff; padding: 12px; border-radius: 6px; }
   ```
3. **Use it** in your `.toast` code: `note "My custom tag!"`

---

## Architecture

1. **`sliceCrumbs(input)` (Lexer):** Scans raw `.toast` text, strips whitespace and `//` or `/* */` comments, and breaks characters into `WORD`, `STRING`, and `BRACE` tokens.
2. **`parseToast(crumbs)` (Recursive Parser):** Organizes tokens into a nested Abstract Syntax Tree (AST) supporting infinite nesting.
3. **`bakeHTML(node)` (Compiler):** Walks the AST, safely escapes user HTML, parses inline rich-text formatting, and outputs clean, self-contained HTML.
