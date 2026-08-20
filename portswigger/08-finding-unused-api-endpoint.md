# Finding and Exploiting an Unused API Endpoint

**Platform:** PortSwigger Web Security Academy | **Published:** Apr 22, 2026

## Challenge

Exploit a hidden API endpoint to buy a "Lightweight l33t Leather Jacket" you can't otherwise afford. Log in with `wiener:peter`.

## Solution

The goal is to find a way to tamper with the jacket's price, so the price-related API request `/api/product/1/price` is the natural target.

Sending it through Repeater with different HTTP methods reveals only `GET` and `PATCH` are allowed — `PATCH` implies a way to modify the resource. Doing this unauthenticated returns `401 Unauthorized`, so logging in as `wiener:peter` first and recapturing the request is necessary.

From there, the API's own error messages guide the exploit:

1. Missing `Content-Type: application/json` header → add it, with an empty JSON body `{}` (an empty body without stating the content type causes a different error, since the server expects to find JSON once that header is set).
2. Server then complains about a missing `price` field → add `"price": 0` to the JSON body.

With the price patched to zero, placing the order completes the lab.

## Key Takeaways

- API error messages often reveal exactly what's missing from a request — read them carefully instead of guessing.
- Systematically try every HTTP method against an endpoint; `PATCH`/`PUT`/`DELETE` are frequently left unrestricted even when `POST` isn't.
