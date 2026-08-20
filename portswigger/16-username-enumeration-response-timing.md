# Username Enumeration via Response Timing

**Platform:** PortSwigger Web Security Academy (Burp Suite) | **Status:** Draft — not fully completed

## Challenge

Enumerate a valid username using response *timing* rather than response content, for a login endpoint where valid and invalid usernames otherwise look identical.

## Progress so far

Capturing the login request and running a username-only Intruder attack quickly triggers IP-based rate limiting ("too many attempts"). Testing shows the application honors the `X-Forwarded-For` header, which allows spoofing a different source IP on each request to route around the block.

Re-running the timing attack with a spoofed `X-Forwarded-For` header on every request (and a known-valid username included in the list as a timing baseline) is the next step, comparing response times to spot the account whose backend does extra work (e.g. a real password hash comparison) versus the fast-fail path for usernames that don't exist.

*This writeup is unfinished — the timing analysis and final valid username/password were not recorded before the notes stopped. Included here for completeness of the note-taking, not as a finished solve.*

## Key Takeaways (so far)

- Rate limiting keyed on a spoofable header like `X-Forwarded-For` is not real protection — always test whether IP-based blocks can be routed around this way.
- Response-timing enumeration relies on the backend doing measurably different work for valid vs. invalid usernames (e.g. hashing a real password vs. short-circuiting).
