# Exploiting Cache Server Normalization for Web Cache Deception

**Platform:** PortSwigger Web Security Academy | **Published:** Jul 31, 2026

## Challenge

Same goal as the other web cache deception labs — retrieve `carlos`'s API key — but this time the discrepancy lives on the *cache server's* side of the normalization, not the origin's.

## Solution

The usual `/aaa/..%2fmy-account` traversal doesn't work here, ruling out origin-side normalization. Sending `/my-account$$abc` to Intruder (with character encoding turned off) and fuzzing the delimiter position reveals three characters the origin accepts as delimiters; `#` turns out to be the useful one, since `#` is stripped before the cache server evaluates the path but is still passed through in a way that lets a traversal payload behind it work.

Combining that with the `/resources/` static prefix used elsewhere on the site:

```
/my-account#%2f%2e%2e%2fresources
```

Delivered via the exploit server (with an arbitrary cache-buster parameter appended):

```html
<script>document.location="https://LAB-ID.web-security-academy.net/my-account#%2f%2e%2e%2fresources?fg"</script>
```

this passes the origin server as the real account page while the cache server treats it as a request for a static resource — caching `carlos`'s account data, API key included.

## Key Takeaways

- If origin-side normalization tricks fail, check whether the *cache* has its own, different normalization quirks.
- Always add a cache-buster query parameter when testing — otherwise you may be reading your own earlier cached response instead of a fresh one.
