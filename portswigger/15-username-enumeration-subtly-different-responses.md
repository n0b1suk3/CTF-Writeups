# Username Enumeration via Subtly Different Responses

**Platform:** PortSwigger Web Security Academy (Burp Suite) | **Published:** Aug 3, 2026

## Challenge

Enumerate a valid username where the login endpoint's responses for valid vs. invalid usernames are nearly identical — no obvious length difference to filter on.

## Solution

A naive Intruder run against the username list (with a fixed test password), sorted by response length, doesn't immediately reveal the valid account — the size difference is too subtle to eyeball.

Blind brute-forcing every username/password combination isn't practical, so instead:

1. Capture the `/login` request in Burp's HTTP history and send it to Intruder.
2. Load the username payload list.
3. In Intruder's **Grep - Extract** settings, add an extraction rule matching the trailing text of the response's error message: `Invalid username or password.` — specifically anchored on the trailing period.
4. Run the attack and inspect the extracted column: every invalid username's response ends with that exact string (dot included), except one — the response for the valid username is missing the trailing dot, a byte-level difference invisible at a glance.

That one result identifies the valid username. Running a standard password brute-force against it turns up a `302` redirect (successful login) and the password:

```
Password: nicole
```

## Key Takeaways

- When response *length* differences aren't reliable, use Burp's Grep-Extract to diff a specific substring across all responses instead — sub-byte inconsistencies (a missing trailing character) can still leak the answer.
- Don't assume "the responses look the same" means there's no oracle; check character-by-character if needed.
