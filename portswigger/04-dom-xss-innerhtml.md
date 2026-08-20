# DOM XSS in innerHTML Sink Using Source location.search

**Platform:** PortSwigger Web Security Academy | **Published:** Mar 29, 2026

## Challenge

This lab contains a DOM-based XSS vulnerability in the search-blog functionality. It uses an `innerHTML` assignment — driven by data from `location.search` — to change the contents of a `div`. Solve it with an XSS attack that calls `alert`.

## Solution

Checking how a search term is reflected shows it lands inside a `<span>` tag within the DOM. A plain `<script>alert(1)</script>` payload doesn't fire, since script tags inserted via `innerHTML` are not executed by the browser.

Switching to an event-handler-based payload that breaks out of the span works instead:

```html
</span><img src=x onerror=alert(1)><span>'
```

This executes successfully.

## Key Takeaways

- `innerHTML` will not execute injected `<script>` tags — use an element/event-handler payload (e.g. `<img onerror=...>`) instead.
- PortSwigger's XSS cheat sheet is worth working through systematically when the first payload doesn't land.
