# <img src="android-chrome-192x192.png" width="32" height="32" align="center" alt="ToastLang Logo"> ToastLang

**ToastLang** (`.toast`) is a lightweight, brace-based web markup language and live browser compiler that turns clean, human-readable syntax into responsive HTML webpages.

---

## ✨ Features

* **Zero-Setup Browser Playground:** Live split-screen editor with real-time compilation and syntax error reporting.
* **Custom Compiler Pipeline:** Built from scratch in vanilla JavaScript (`sliceCrumbs()` → `parseToast()` → `bakeHTML()`).
* **Responsive Layouts & Themes:** Native `row` Flexbox grids and built-in card themes (`light`, `dark`, `gold`).
* **Rich Media & Interactivity:** First-class support for images, HTML5 videos, external links, and interactive alert popups.
* **Comments & File Management:** Supports `//` and `/* ... */` comments, automatic browser `localStorage` saving, `.toast` file import/export, and one-click standalone `.html` website exporting.
* **Easily Extensible:** Add new keywords in seconds via the `CUSTOM_TAGS` dictionary.

---

## 🚀 Quick Start

1. Download or clone this repository.
2. Make sure `toastlang.html` and the icon files (`android-chrome-192x192.png`, `favicon.ico`, etc.) are in the same folder.
3. Double-click **`toastlang.html`** to open the playground in any modern web browser.
4. Write your `.toast` code on the left and watch it bake into live HTML on the right!

---

## 📖 Syntax Guide

### Layouts & Cards
Use curly braces `{ }` to nest elements inside containers.

```text
// Side-by-side layout
row {
  card {
    title "Standard Card"
    text "Clean white card layout."
  }

  card "dark" {
    title "Dark Mode Card"
    text "Pass 'dark' or 'gold' after card to change themes."
  }
}
```

### Text & UI Elements

| Keyword | Syntax Example | Output |
| :--- | :--- | :--- |
| `title` | `title "Main Heading"` | `<h2>` Heading |
| `subtitle` | `subtitle "Subheading"` | `<h4>` Subheading |
| `text` | `text "Paragraph copy"` | `<p>` Paragraph |
| `badge` | `badge "New"` | Pill-shaped status label |
| `quote` | `quote "Styled quote"` | Styled `<blockquote>` |
| `highlight` | `highlight "Key point"` | Highlighted `<mark>` text |
| `alert` | `alert "Watch out!"` | Red warning callout box |
| `line` | `line` | Horizontal `<hr>` divider |
| `button` | `button "Click Me"` | Styled `<button>` |
| `popup` | `popup "Click Me" "Alert message!"` | Button that triggers a JS alert |

### Media & Links

```text
image "https://picsum.photos"
video "https://mozilla.net"
link "Visit Example" "https://example.com"
```

### Comments

```text
// Single-line comment

/* 
  Multi-line
  block comment
*/
```

---

## 🛠️ How to Add Custom Tags

You can invent new ToastLang keywords without modifying the lexer or parser:

1. **Register the tag** in `CUSTOM_TAGS` inside `toastlang.html`:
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
3. **Use it** in the editor: `note "My custom tag!"`

---

## 🧠 How It Works Under the Hood

1. **`sliceCrumbs(input)` (Lexer):** Scans raw `.toast` text, strips whitespace and comments, and breaks characters into `WORD`, `STRING`, and `BRACE` tokens.
2. **`parseToast(crumbs)` (Recursive Parser):** Organizes tokens into a nested Abstract Syntax Tree (AST) supporting infinite nesting.
3. **`bakeHTML(node)` (Compiler):** Walks the AST, escapes user text safely, and outputs clean, self-contained HTML.
