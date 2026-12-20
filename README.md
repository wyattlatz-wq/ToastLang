# <img src="android-chrome-192x192.png" width="32" height="32" alt="ToastLang Logo"> ToastLang

**ToastLang** (`.toast`) is a lightweight, brace-based web markup language and live compiler that turns clean, human-readable syntax into responsive HTML webpages—complete with a zero-setup browser playground and a full-featured VS Code extension.

---

## ✨ Features

* **Zero-Setup Browser Playground:** Live split-screen editor (`index.html`) with real-time compilation, syntax error reporting, `localStorage` auto-save, `.toast` file import/export, and one-click standalone `.html` exporting.
* **Official VS Code Extension (`toastlang-syntax`):** Includes full syntax highlighting, auto-closing `{ }` braces, custom `.toast` file icons, and a **live side-by-side preview panel** right inside VS Code.
* **Custom Compiler Pipeline:** Built from scratch in vanilla JavaScript (`sliceCrumbs()` → `parseToast()` → `bakeHTML()`).
* **Responsive Layouts & Themes:** Native `row` Flexbox grids and built-in card themes (`light`, `dark`, `gold`).
* **Rich Text, Lists & Media:** Inline formatting (`**bold**`, `*italic*`, `__underline__`, `~~strike~~`), bulleted and numbered lists, images, HTML5 videos, links, and interactive alert popups.
* **Easily Extensible:** Add new keywords in seconds via the `CUSTOM_TAGS` dictionary.

---

## 🚀 Quick Start

### Option 1: Browser Playground
1. Download or clone this repository.
2. Make sure `index.html` and the icon files (`android-chrome-192x192.png`, `favicon.ico`, etc.) are in the same folder.
3. Open **`index.html`** in any modern web browser (or visit the live [GitHub Pages site](https://wyattlatz-wq.github.io/ToastLang/).
4. Write `.toast` code on the left and watch it bake into live HTML on the right!

### Option 2: VS Code Extension
1. Download **`toastlang-syntax-1.1.1.vsix`** from this repository.
2. In VS Code, open the **Extensions** panel (`Ctrl + Shift + X`) → click **`...`** (top-right) → **Install from VSIX...** and select the `.vsix` file.
3. Open any `.toast` file and click the **Open Preview** icon in the top-right editor bar (or press `Ctrl + Shift + P` → **ToastLang: Open Live Preview**).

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

### Text & Inline Formatting
You can format individual words inside any text string or use standalone tags:

```text
text "Mix **bold**, *italic*, __underline__, and ~~strikethrough~~ in one sentence!"

bold "Standalone bold text"
italic "Standalone italic text"
underline "Standalone underlined text"
strike "Standalone strikethrough text"
```

### Lists (Bulleted & Numbered)

```text
// Bullet list
list {
  li "First item"
  li "Second item"
}

// Numbered list
list "numbered" {
  li "Step one"
  li "Step two"
}
```

### All Built-In Tags

| Keyword | Syntax Example | Output |
| :--- | :--- | :--- |
| `title` | `title "Main Heading"` | `<h2>` Heading |
| `subtitle` | `subtitle "Subheading"` | `<h4>` Subheading |
| `text` | `text "Paragraph copy"` | `<p>` Paragraph |
| `bold` / `italic` | `bold "Strong text"` | `<strong>` / `<em>` |
| `underline` / `strike` | `underline "Underlined"` | `<u>` / `<s>` |
| `badge` | `badge "New"` | Pill-shaped status label |
| `quote` | `quote "Styled quote"` | Styled `<blockquote>` |
| `highlight` | `highlight "Key point"` | Highlighted `<mark>` text |
| `alert` | `alert "Watch out!"` | Red warning callout box |
| `line` | `line` | Horizontal `<hr>` divider |
| `list` / `li` | `list { li "Item" }` | `<ul>` or `<ol>` list |
| `button` | `button "Click Me"` | Styled `<button>` |
| `popup` | `popup "Click Me" "Alert message!"` | Button that triggers a JS alert |
| `image` | `image "https://..."` | Responsive `<img>` |
| `video` | `video "https://..."` | HTML5 `<video>` player |
| `link` | `link "Label" "https://..."` | Clickable `<a>` link |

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
3. **Use it** in the editor: `note "My custom tag!"`

---

## 🧠 How It Works Under the Hood

1. **`sliceCrumbs(input)` (Lexer):** Scans raw `.toast` text, strips whitespace and `//` or `/* */` comments, and breaks characters into `WORD`, `STRING`, and `BRACE` tokens.
2. **`parseToast(crumbs)` (Recursive Parser):** Organizes tokens into a nested Abstract Syntax Tree (AST) supporting infinite nesting.
3. **`bakeHTML(node)` (Compiler):** Walks the AST, safely escapes user HTML, parses inline rich-text formatting, and outputs clean, self-contained HTML.
