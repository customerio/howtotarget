---
client: Orange
version:
platform: iOS
status: Working
languages:
  - CSS
contributor: HowToDisappear-Dev
---

```css
@supports (-webkit-overflow-scrolling: touch) and (-webkit-text-size-adjust: none) {
  .your-class-name {
    /* Replace this comment with your styles */
  }
}
```

Orange's iOS Mail app uses a WKWebView that recognises `-webkit-text-size-adjust: none`, while Apple Mail iOS does not — this is the key differentiator.

**Note:** GMX iOS and web.de iOS also use WKWebView and match the same `@supports` condition. If you need to target Orange iOS exclusively, add `:not(:has(> div ~ table))` to an ancestor selector. GMX and web.de inject a `<div>` before the main `<table>` as direct children of `<body>`, creating the `body > div ~ table` structure — Orange iOS does not.

```css
@supports (-webkit-overflow-scrolling: touch) and (-webkit-text-size-adjust: none) {
  :root body:not(:has(> div ~ table)) .your-class-name {
    /* Replace this comment with your styles */
  }
}
```
