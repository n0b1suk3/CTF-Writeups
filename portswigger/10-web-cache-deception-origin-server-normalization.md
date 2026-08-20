# Exploiting Origin Server Normalization for Web Cache Deception

**Platform:** PortSwigger Web Security Academy | **Published:** Jul 31, 2026

## Challenge

Find the API key for user `carlos` by exploiting a web cache deception bug rooted in how the origin server normalizes paths, using `wiener:peter` to log in.

## Solution

Requesting `/aaa/..%2fmy-account` returns the same response as `/my-account` — the origin server is decoding `%2f` and resolving the `..` segment, normalizing the path back to the real account page before it ever reaches the cache logic.

Checking the page's static assets shows they're all served from `/resources/`, which gives a plausible "static" prefix to hide the traversal behind:

```
/resources/..%2f/my-account
```

Delivering this via the exploit server:

```html
<script>document.location="https://LAB-ID.web-security-academy.net/resources/..%2fmy-account"</script>
```

causes the cache to store `carlos`'s account response under a URL that looks like a static resource request, exposing his API key.

## Key Takeaways

- Origin servers that silently normalize `../` and encoded characters can be tricked into serving a sensitive page under a path the cache thinks is static.
- Always check the site's static-resource prefix (`/resources/`, `/static/`, `/assets/`, etc.) as a disguise for the real path.
