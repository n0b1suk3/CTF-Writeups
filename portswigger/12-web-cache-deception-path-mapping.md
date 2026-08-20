# Exploiting Path Mapping for Web Cache Deception

**Platform:** PortSwigger Web Security Academy | **Published:** Jul 28, 2026

## Challenge

Find the API key for user `carlos`, logging in with `wiener:peter`.

## Solution

The account page (which holds the API key) is the natural target. Testing whether the cache treats common static extensions (`.js`, `.css`, `.exe`, etc.) as cacheable when appended to `/my-account` shows a request comes back with `X-Cache: hit` — confirming a path-mapping discrepancy: the cache is keying purely on the file extension it sees at the end of the path, regardless of what actually precedes it.

Using the exploit server to send a victim to the same crafted path causes their authenticated response — with the API key — to be cached and then readable by the attacker:

```html
<script>document.location="https://LAB-ID.web-security-academy.net/my-account/wcd.js"</script>
```

Submitting the retrieved API key solves the lab.

## Key Takeaways

- Caches that key on file extension alone, rather than the full exact path, are exploitable whenever a dynamic endpoint can be dressed up as a static one.
- Configure caches to key on the full path and mark authenticated/sensitive responses `Cache-Control: private` or `no-store`.
