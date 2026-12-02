# Include-html Web Component

A lightweight, customizable Web Component that enables HTML inclusion functionality in vanilla JavaScript — similar to server-side includes but running entirely in the browser.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [API Reference](#api-reference)
  - [Attributes](#attributes)
  - [Events](#events)
  - [CSS Slots](#css-slots)
  - [Static Properties](#static-properties)
- [How It Works](#how-it-works)
  - [Lifecycle Hooks](#lifecycle-hooks)
  - [Content Resolution Priority](#content-resolution-priority)
  - [Caching Mechanism](#caching-mechanism)
  - [Error Handling Flow](#error-handling-flow)
- [Examples](#examples)
  - [Basic Usage](#basic-usage)
  - [Custom Loading State](#custom-loading-state)
  - [Custom Error State](#custom-error-state)
  - [Listening to Events](#listening-to-events)
- [Known Issues & Caveats](#known-issues--caveats)
- [Browser Support](#browser-support)
- [License](#license)

---

## Overview

`include-html.js` defines a custom element `<include-html>` that fetches an external HTML file and injects its contents into the current page. It is a client-side implementation of the classic Server-Side Include (SSI) pattern.

This is useful for:

- Splitting large HTML pages into reusable partials (headers, footers, navbars)
- Prototyping without a build step or server-side templating
- Static sites that need shared components without a framework

---

## Features

- ✅ **Declarative usage** — just write `<include-html src="...">` in your HTML
- ✅ **Shared caching** — fetched HTML is cached across all instances to avoid duplicate network requests
- ✅ **Customizable loading state** — via attribute or slotted content
- ✅ **Customizable error state** — via attribute or slotted content
- ✅ **Custom events** — `include-html-loaded` and `include-html-error` for integration with surrounding logic
- ✅ **Reactive to `src` changes** — re-fetches automatically when the `src` attribute changes
- ✅ **Zero dependencies** — plain vanilla JavaScript

---

## Installation

Include the script in your HTML, ideally before the `<include-html>` elements are used (or anywhere, thanks to `customElements.define` upgrading existing elements):

```html
<script src="include-html.js"></script>
```

Or import it as a module:

```html
<script type="module" src="include-html.js"></script>
```

> **Note:** The file as written uses `class` and `static` fields, so it must be served as a module or included in an environment that supports class static fields (all modern browsers do).

---

## Usage

```html
<include-html src="/partials/header.html"></include-html>

<include-html src="/partials/footer.html">
  <div slot="loading">Loading footer…</div>
  <div slot="error">Oops, the footer failed to load.</div>
</include-html>
```

When the element connects to the DOM, it will:

1. Immediately display the loading content
2. Fetch the file at `src`
3. Replace its inner HTML with the fetched content (or display the error content on failure)

---

## API Reference

### Attributes

| Attribute | Required | Description |
|-----------|----------|-------------|
| `src`     | Yes      | URL of the HTML file to fetch. Changing this attribute triggers a re-fetch. |
| `loading` | No       | HTML string to display while fetching. Overridden by a `[slot="loading"]` child if present. |
| `error`   | No       | HTML string to display if fetching fails. Overridden by a `[slot="error"]` child if present. |

> **Note:** The `observedAttributes` getter in the class is written as `getobservedAttributes` (lowercase `o`) instead of the correct `observedAttributes`. Because of this, `attributeChangedCallback` will **not** fire in browsers, and changing `src` after initial render will **not** trigger a re-fetch. To enable reactive `src` changes, rename it to `static get observedAttributes()`. See [Known Issues](#known-issues--caveats).

### Events

Both events bubble, so you can listen on `document` or any ancestor.

#### `include-html-loaded`

Fired after content is successfully injected.

```js
document.addEventListener('include-html-loaded', (e) => {
  console.log('Loaded:', e.detail.src);
});
```

**`detail`:** `{ src: string }`

#### `include-html-error`

Fired when the fetch fails or the response is not `ok`.

```js
document.addEventListener('include-html-error', (e) => {
  console.error('Failed:', e.detail.error, 'Status:', e.detail.status);
});
```

**`detail`:** `{ error: string, status: number | string }`

> Note: In the `catch` block, `status` is set to `error.stack` (a string), whereas in the `!respond.ok` branch it's the numeric HTTP status. See [Known Issues](#known-issues--caveats).

### CSS Slots

Content resolution checks for slotted children first. Slots are matched by the `slot` attribute:

```html
<include-html src="/partials/header.html">
  <span slot="loading">⏳ Loading…</span>
  <span slot="error">❌ Could not load header</span>
</include-html>
```

> **Important:** These are not real Shadow DOM `<slot>` elements — the component uses `querySelector('[slot="..."]')` and reads `innerHTML`. The slotted content is **removed** from the light DOM once `this.innerHTML` is overwritten by the loading state.

### Static Properties

#### `Includetml.cache`

A `Map<string, string>` shared across all instances, keyed by `src` URL, storing fetched HTML. You can inspect, clear, or pre-populate it:

```js
// Clear the cache
Includetml.cache.clear();

// Pre-populate
Includetml.cache.set('/partials/header.html', '<header>…</header>');
```

> ⚠️ **Bug:** In the cache-read branch, the code calls `Includetml.cache.get('src')` (literal string `"src"`) instead of `Includetml.cache.get(src)`. This means cached content is never actually retrieved — the cache is written to but never read correctly. See [Known Issues](#known-issues--caveats).

---

## How It Works

### Lifecycle Hooks

| Hook | Behavior |
|------|----------|
| `connectedCallback()` | Calls `this.load()` when the element is inserted into the DOM. |
| `attributeChangedCallback(name, oldValue, newValue)` | Intended to call `this.load()` when `src` changes — **but currently inactive** due to the `getobservedAttributes` typo. |

### Content Resolution Priority

For both `loading` and `error` states, `getContent(type)` resolves in this order:

1. **Slotted child** — `this.querySelector('[slot="${type}"]').innerHTML`
2. **Attribute** — `this.getAttribute(type)`
3. **Hardcoded default** — `"Loading..."` for loading, a red error `<div>` for error

### Caching Mechanism

- A **static `Map`** (`Includetml.cache`) is shared by all instances.
- On a cache miss, the component fetches the URL, stores the text under `src`, and injects it.
- On a cache hit (intended behavior), it skips the network request.
- Because the cache is static, navigating between pages that both use the same component library will not persist the cache (it's per-page-load), but multiple `<include-html>` elements on the same page share it.

### Error Handling Flow

```
load()
 ├─ No src? → return silently
 ├─ Show loading content
 ├─ Cache hit? → use cached HTML (intended; currently broken)
 └─ Cache miss?
     ├─ fetch(src)
     ├─ !response.ok?
     │   ├─ dispatch include-html-error (numeric status)
     │   └─ throw → caught below
     ├─ response.text() → store in cache
     ├─ inject HTML
     └─ dispatch include-html-loaded
 catch (error)
     ├─ dispatch include-html-error (error.stack as status)
     ├─ console.error(error)
     └─ inject error content
```

---

## Examples

### Basic Usage

```html
<include-html src="/partials/navbar.html"></include-html>
```

### Custom Loading State

Via attribute:

```html
<include-html
  src="/partials/navbar.html"
  loading="<p>Fetching navbar…</p>">
</include-html>
```

Via slot (takes priority):

```html
<include-html src="/partials/navbar.html">
  <p slot="loading">Fetching navbar…</p>
</include-html>
```

### Custom Error State

```html
<include-html
  src="/partials/navbar.html"
  error="<p style='color:orange'>Navbar unavailable</p>">
</include-html>
```

### Listening to Events

```html
<script>
  document.addEventListener('include-html-loaded', (e) => {
    console.log(`✅ ${e.detail.src} included`);
  });

  document.addEventListener('include-html-error', (e) => {
    console.warn(`⚠️ ${e.detail.error}`, e.detail.status);
  });
</script>
```

### Programmatic Cache Control

```js
// Preload a partial
fetch('/partials/footer.html')
  .then(r => r.text())
  .then(html => Includetml.cache.set('/partials/footer.html', html));
```

---

## Known Issues & Caveats

The source as provided contains several bugs worth fixing before production use:

1. **`getobservedAttributes` typo** — should be `static get observedAttributes()`. Without it, `attributeChangedCallback` never fires, so dynamic `src` changes are ignored.

2. **Cache read bug** — `Includetml.cache.get('src')` uses the literal string `"src"` instead of the variable `src`. Should be `Includetml.cache.get(src)`. As written, the cache is effectively write-only.

3. **Class name typo** — `Includetml` is likely intended to be `IncludeHtml` (or similar). This affects the global reference `Includetml.cache`.

4. **Slotted content is destroyed** — The first `this.innerHTML = this.getContent('loading')` wipes out the slotted children, so subsequent calls to `getContent('error')` cannot find `[slot="error"]`. To fix, capture slot content before overwriting, or use Shadow DOM with real `<slot>` elements.

5. **`include-html-error` fires twice on HTTP errors** — once in the `!respond.ok` branch and again in the `catch` block. Consider re-throwing a tagged error or removing the first dispatch.

6. **Inconsistent `status` in error detail** — numeric HTTP status in one path, `error.stack` string in the other. Standardize the shape.

7. **No timeout or abort support** — Long-hanging requests cannot be cancelled.

8. **XSS consideration** — Injected HTML is trusted; only use `src` values pointing to your own content. Do not point it at user-controlled URLs without sanitization.

---

## Browser Support

Requires:

- Custom Elements v1 (`customElements.define`)
- `fetch`
- Class static fields (`static cache = new Map()`) — supported in all evergreen browsers (Chrome 72+, Firefox 75+, Safari 14.1+)

---

## License

No license specified in the source. Add one (e.g., MIT) before distributing.
