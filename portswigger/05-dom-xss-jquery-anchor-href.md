# DOM XSS in jQuery Anchor href Attribute Sink Using location.search Source

**Platform:** PortSwigger Web Security Academy | **Published:** Apr 6, 2026

## Challenge

This lab contains a DOM-based XSS vulnerability in the submit-feedback page. It uses jQuery's `$` selector to find an anchor element and sets its `href` attribute from `location.search`. Solve it by making the "back" link call `alert(document.cookie)`.

## Solution

On the feedback page, appending a value after the return path in the URL changes the anchor's `href` in the page source — confirming the link is user-controllable.

Since `href` accepts a `javascript:` URI, the fix is to set the return path to a `javascript:` payload:

```
javascript:alert(document.cookie)
```

Removing the leading `/` matters here — otherwise the browser treats it as a relative path rather than executing the script.

## Key Takeaways

- Check whether URL input flows directly into an attribute like `href` — `javascript:` URIs are a classic escape route.
- DOM XSS won't appear in view-source; it has to be traced through the client-side JS.
