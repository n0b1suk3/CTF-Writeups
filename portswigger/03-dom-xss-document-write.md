# DOM XSS in document.write() Sink Using Source location.search

**Platform:** PortSwigger Web Security Academy | **Published:** Mar 29, 2026

## Challenge

This lab contains a DOM-based XSS vulnerability in the search query tracking functionality. It calls `document.write()` with data taken directly from `location.search`, which is controllable via the URL. Solve it with a cross-site scripting attack that calls `alert`.

## Solution

Entering a test string in the search box and inspecting the page shows the query is reflected inside an `<img>` tag written via `document.write()`. Since it's not being encoded, breaking out of the tag with a classic image-error payload works:

```html
"><img src=x onerror=alert(1)>
```

This confirms DOM-based XSS.

## Key Takeaways

- Always check *how* user input is used in the page's JavaScript, not just what's visible in the rendered HTML — DOM XSS won't show up in view-source.
- PortSwigger's XSS cheat sheet and Burp's DOM Invader extension are both useful for quickly finding the right payload for a given sink.
