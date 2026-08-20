# HACKER HOLIDAYS: Overheard at Breakfast (Reward Race Condition)

**Platform:** TryHackMe — Hacker Holidays 2026 | **Published:** Aug 8, 2026

## Challenge

"Ponzi set his towel down for one 24-hour reward claim. He came back to find the sunbed had been 'claimed' three times over while he wasn't looking." Create a guest account, work out what stands between you and "Whale Vault" status, and retrieve the flag.

## Solution

An Nmap scan shows a Node.js/Express app on port 3000. Directory brute-forcing finds `/dashboard` and `/vault`, both `401`-gated.

After creating a guest account and exploring the reward mechanism, the dashboard's JS (`/js/dashboard.js`) shows a user can claim a reward of 50 "Ponzi" points once, then must wait 24 hours before claiming again — a rate limit enforced with a `canClaim` flag.

Rather than waiting, the goal is to win a race: send many concurrent requests to the `/claim` endpoint before the server has a chance to flip `canClaim` to `false` after the first one lands. Using Burp's Turbo Intruder extension with a custom script:

```python
def queueRequests(target, wordlists):
    engine = RequestEngine(endpoint=target.endpoint,
                            concurrentConnections=5,
                            requestsPerConnection=100,
                            pipeline=False)
    for i in range(30):
        engine.queue(target.req)

def handleResponse(req, interesting):
    if req.status != 404:
        table.add(req)
```

Running the attack lands 5 concurrent `200` responses instead of the intended 1 — the server's claim check-then-update wasn't atomic, so multiple requests all read `canClaim: true` before any of them wrote back `false`.

With enough points accumulated from the race, the dashboard unlocks Whale Vault status and reveals the flag.

## Flag

```
THM{t0w3l_0n_th3_sunb3d_d0ubl3_sp3nt}
```

## Key Takeaways

- Any "claim once" or balance-changing action is worth testing for race conditions with concurrent requests (Burp's Turbo Intruder is purpose-built for this).
- A check-then-act pattern (read `canClaim`, then set it to `false`) is inherently racy unless the update is atomic at the database/application level.
