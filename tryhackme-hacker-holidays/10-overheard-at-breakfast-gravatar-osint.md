# HACKER HOLIDAYS: Overheard at Breakfast (Gravatar OSINT)

**Platform:** TryHackMe — Hacker Holidays 2026 | **Status:** Draft — brief but complete

## Challenge

"Two strangers. One conversation. One profile they never meant to reveal." A short OSINT room built around a provided task/scenario file, centered on a guest named Lambo mentioning "G — a social media platform" and an email address (`lambobytelotushotel@gmail.com`).

## Solution

The platform Lambo references turns out to be **Gravatar** — not a traditional social network, but tied to an email-derived public profile. Looking up the Gravatar profile associated with the given email surfaces an encoded string on the profile:

```
VEhNe1MzY3JlVF9QcjBmaWwzX0g0c19iMzNuX0lkZW50MWZpM2R9
```

Running it through CyberChef's base64-decode recipe recovers the flag directly.

## Flag

```
THM{S3creT_Pr0fil3_H4s_b33n_Ident1fi3d}
```

## Key Takeaways

- Gravatar profiles are keyed off an MD5/SHA256 hash of an email address and are public by default — a leaked email address alone can be enough to pull up an OSINT profile.
- Not every "social platform" hint in a CTF scenario is literal — Gravatar is easy to overlook as a target.
