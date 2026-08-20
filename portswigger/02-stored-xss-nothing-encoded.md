# Stored XSS into HTML Context With Nothing Encoded

**Platform:** PortSwigger Web Security Academy | **Published:** Mar 28, 2026

## Challenge

This lab contains a stored cross-site scripting vulnerability in the comment functionality. To solve it, submit a comment that calls the `alert` function when the blog post is viewed.

## Solution

Stored XSS requires finding an input the application persists and later re-renders for other users — the comment field is the obvious candidate here.

Submitting a simple payload in the comment box:

```html
<script>alert(1)</script>
```

and reloading the blog post confirms the payload executes for anyone viewing the page — the comment is stored unsanitized and rendered as raw HTML.

## Key Takeaways

- Always check how user-submitted data is validated and re-rendered, not just what's reflected immediately.
- If `alert()` is blocked by a CSP or filter, `print()` is a useful fallback for confirming JS execution.
