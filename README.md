# <img src="android-chrome-192x192.png" width="32" height="32" align="center" alt="ToastLang Logo"> ToastLang

**ToastLang** (`.toast`) is a lightweight, brace-based web markup language and live compiler that turns clean, human-readable syntax into responsive HTML webpages—complete with a zero-setup browser playground and an official VS Code extension.

### [**Try the Live Playground**](https://wyattlatz-wq.github.io/ToastLang) &nbsp;|&nbsp; [**Read the Official Docs / Wiki**](https://wyattlatz-wq.github.io/ToastLang/docs.html) &nbsp;|&nbsp; [**Download Latest Release**](https://github.com/wyattlatz-wq/ToastLang/releases#release-v2.0.0)

---

## Features

* **Zero-Setup Browser Playground:** Live split-screen editor (`index.html`) with real-time compilation, syntax error reporting, `localStorage` auto-save, `.toast` file import/export, and one-click standalone `.html` website exporting.
* **Official VS Code Extension (`toastlang-syntax`):** Includes full syntax highlighting, auto-closing `{ }` and `( )` pairs, custom `.toast` file icons, and a **live side-by-side preview panel** right inside VS Code.
* **Variables & Reusable Components:** Define dynamic variables with `set` / `$var` and create reusable parameterized UI components with `slice` / `bake`.
* **Modern UI Blocks:** Built-in `nav` bars, `row` Flexbox grids, themed cards (`light`, `dark`, `gold`), collapsible `faq` accordions, `code` blocks, and data `table`s.
* **Rich Text, Lists & Media:** Inline formatting (`**bold**`, `*italic*`, `__underline__`, `~~strike~~`), bulleted and numbered lists, images, HTML5 videos, links, and interactive alert popups.
* **Self-Documenting:** ToastLang's official documentation (`docs.html`) is written and compiled entirely in ToastLang (`docs.toast`).

---

## Quick Start

### Option 1: Browser Playground (No Install)
1. Open the [**Live ToastLang Playground**](https://wyattlatz-wq.github.io/ToastLang) in any browser (or open `index.html` locally).
2. Write `.toast` code on the left and watch it bake into live HTML on the right.
3. Click **Export .html** anytime to download your creation as a standalone webpage.

### Option 2: VS Code Extension
1. Download **`toastlang-syntax-1.2.0.vsix`** from the [**Latest Release**]([https://github.com](https://github.com/wyattlatz-wq/ToastLang/releases#release-v2.0.0)).
2. In VS Code, open **Extensions** (`Ctrl + Shift + X`) → click **`...`** (top-right) → **Install from VSIX...** and select the downloaded `.vsix` file.
3. Open `showcase.toast` (or any `.toast` file) and click the **Open Preview** icon in the top-right editor bar (or press `Ctrl + Shift + P` → **ToastLang: Open Live Preview**).

---

## Quick Syntax Example

```text
// Variables & reusable components
set lang "ToastLang v2.0"

slice featureCard(heading, details) {
  card {
    badge "Component"
    title "\$heading"
    text "\$details"
  }
}

nav "\$lang" {
  link "Docs" "docs.html"
}

row {
  bake featureCard("Variables", "Defined once with 'set' and used anywhere with \$var.")
  bake featureCard("Reusable Slices", "Define custom blocks once and stamp them out with 'bake'.")
}

card "gold" {
  title "Accordions, Tables & Rich Text"
  text "Supports **bold**, *italic*, __underline__, and ~~strikethrough~~ inline!"

  faq "How do FAQs work?" {
    text "They compile to native HTML <details> accordions with zero JavaScript."
  }

  table {
    tr { th "Keyword" th "Output" }
    tr { td "set / \$var" td "Dynamic variables" }
    tr { td "slice / bake" td "Reusable components" }
  }
}
```

**Want the full tag reference and customization guide?** Check out the [**Official ToastLang Docs**](https://wyattlatz-wq.github.io/ToastLang/docs.html) (compiled from `docs.toast`).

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

1. **`sliceCrumbs(input)` (Lexer):** Scans raw `.toast` text, strips whitespace and `//` or `/* */` comments, and breaks characters into `WORD`, `STRING`, `BRACE`, `PAREN`, and `COMMA` tokens.
2. **`parseToast(crumbs)` (Recursive Parser):** Organizes tokens into a nested Abstract Syntax Tree (AST) supporting infinite nesting, variable declarations (`SetVar`), and reusable component definitions (`SliceDef`).
3. **`bakeHTML(node, scope, slices)` (Compiler):** Walks the AST with lexical variable scoping, safely escapes user HTML, parses inline rich-text formatting, and outputs clean, self-contained HTML.
