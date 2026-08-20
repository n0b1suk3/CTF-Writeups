# Reflected XSS into HTML Context With Nothing Encoded

**Platform:** PortSwigger Web Security Academy | **Published:** Mar 28, 2026

## Challenge

This lab contains a simple reflected cross-site scripting vulnerability in the search functionality. To solve it, perform a cross-site scripting attack that calls the `alert` function.

## Solution

The search field reflects user input directly back into the page with no encoding, so any input becomes a source for extracting session cookies or other sensitive data.

Submitting a basic payload in the search box:

```html
<script>alert(1)</script>
```

triggers the alert box immediately, confirming the reflected XSS.

## Key Takeaways

- Input must be properly sanitized/encoded before being rendered back to the page.
- A trivial reflected XSS like this can become a serious vulnerability once chained with other issues (session theft, CSRF, phishing).
