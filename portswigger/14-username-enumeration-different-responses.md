# Username Enumeration via Different Responses

**Platform:** PortSwigger Web Security Academy (Burp Suite) | **Published:** Aug 2, 2026

## Challenge

The lab has a predictable username and password; the login endpoint responds differently for valid vs. invalid usernames.

## Solution

Capture a login request and send it to Intruder. Running a username-only attack (constant password) turns up two candidate usernames with unusual response sizes/lengths — worth investigating further.

Running a password wordlist against just those two candidates narrows it down fast (only ~200 combinations to test instead of the full cross-product), and one combination returns successfully:

```
adserver : mom
```

## Key Takeaways

- Response length/content differences between valid and invalid usernames are often enough to enumerate accounts even without an explicit "user not found" message.
- Narrowing the password attack to only the plausible usernames dramatically cuts the search space.
