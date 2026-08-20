# Exploiting Path Delimiters for Web Cache Deception

**Platform:** PortSwigger Web Security Academy | **Published:** Jul 29, 2026

## Background

Web cache deception exploits a disagreement between the cache server and the origin server over how a URL should be handled. A delimiter character (like `;`) can cause the cache to treat a dynamic, sensitive URL as if it were a static, cacheable one — while the origin server truncates the same URL and serves the real, sensitive response anyway. The cache then stores that sensitive response under a "static-looking" key that anyone can request.

## Challenge

Find the API key for user `carlos`. Log in with `wiener:peter`.

## Solution

Testing delimiter characters against `/my-account` shows `;` is accepted by both the cache and the origin server without breaking the request.

Requesting `/my-account;sss.js` (an arbitrary "static-looking" suffix after the delimiter) returns the account page — and it gets cached, since the cache server keys purely on the extension-looking suffix.

Delivering this to the victim via the exploit server:

```html
<script>document.location="https://LAB-ID.web-security-academy.net/my-account;sss.js"</script>
```

causes `carlos`'s account page — including his API key — to be cached under that URL, which is then retrievable by the attacker.

## Key Takeaways

- A single delimiter character can be enough to desync how the cache and origin interpret a path.
- Test every "static-looking" file extension suffix against sensitive, authenticated endpoints.
