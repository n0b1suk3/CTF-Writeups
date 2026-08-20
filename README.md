# CTF-Writeups

Security write-ups by [Aditya Chhimpa (n0b1suk3)](https://github.com/n0b1suk3) — PortSwigger Web Security Academy labs and TryHackMe's Hacker Holidays 2026 event, consolidated in one place from what was previously scattered across Medium.

## PortSwigger Web Security Academy

Cross-site scripting:
- [Reflected XSS into HTML context with nothing encoded](portswigger/01-reflected-xss-nothing-encoded.md)
- [Stored XSS into HTML context with nothing encoded](portswigger/02-stored-xss-nothing-encoded.md)
- [DOM XSS in document.write() sink](portswigger/03-dom-xss-document-write.md)
- [DOM XSS in innerHTML sink](portswigger/04-dom-xss-innerhtml.md)
- [DOM XSS in jQuery anchor href attribute sink](portswigger/05-dom-xss-jquery-anchor-href.md)
- [DOM XSS in jQuery selector sink via hashchange](portswigger/06-dom-xss-jquery-selector-hashchange.md)

API testing:
- [Exploiting an API endpoint using documentation](portswigger/07-exploiting-api-endpoint-using-documentation.md)
- [Finding and exploiting an unused API endpoint](portswigger/08-finding-unused-api-endpoint.md)

Web cache deception:
- [Path delimiters](portswigger/09-web-cache-deception-path-delimiters.md)
- [Origin server normalization](portswigger/10-web-cache-deception-origin-server-normalization.md)
- [Cache server normalization](portswigger/11-web-cache-deception-cache-server-normalization.md)
- [Path mapping](portswigger/12-web-cache-deception-path-mapping.md)
- [Exact-match cache rules (+ CSRF chaining)](portswigger/13-web-cache-deception-exact-match-cache-rules.md)

Authentication:
- [Username enumeration via different responses](portswigger/14-username-enumeration-different-responses.md)
- [Username enumeration via subtly different responses](portswigger/15-username-enumeration-subtly-different-responses.md)
- [Username enumeration via response timing (draft)](portswigger/16-username-enumeration-response-timing.md)

Other:
- [File path traversal, simple case (draft)](portswigger/17-path-traversal-simple-case.md)

## TryHackMe — Hacker Holidays 2026

- [Packed Light](tryhackme-hacker-holidays/01-packed-light.md) — pcap analysis, XOR-encrypted keylogger exfil
- [Complimentary](tryhackme-hacker-holidays/02-complimentary.md) — leaked AWS creds, over-permissioned DynamoDB scan
- [Room 404](tryhackme-hacker-holidays/03-room-404.md) — exposed `.git/`, git-dumper
- [The Concierge Knows Too Much](tryhackme-hacker-holidays/04-the-concierge-knows-too-much.md) — AI chatbot prompt injection
- [Infinity Pool (draft, user flag only)](tryhackme-hacker-holidays/05-infinity-pool.md) — OS command injection via ping utility
- [Beach Bar](tryhackme-hacker-holidays/06-beach-bar.md) — leaked creds, unsafe YAML deserialization, `ps aux` credential leak
- [The Hollow Shell](tryhackme-hacker-holidays/07-the-hollow-shell.md) — Zip Slip to RCE via a file-watching worker
- [CryptoCabana](tryhackme-hacker-holidays/08-cryptocabana.md) — leaked Azure SAS token, Key Vault secret-version recovery
- [Overheard at Breakfast — reward race condition](tryhackme-hacker-holidays/09-overheard-at-breakfast-reward-race-condition.md)
- [Overheard at Breakfast — Gravatar OSINT](tryhackme-hacker-holidays/10-overheard-at-breakfast-gravatar-osint.md)
- [Do Not Disturb](tryhackme-hacker-holidays/11-do-not-disturb.md) — NoSQL injection login bypass, SSTI, Node Inspector + raw-disk privesc

## Other

- [Starting in Cybersecurity](starting-in-cybersecurity.md) — intro post

---

Drafts are marked as such and left unpolished on purpose — they're included for completeness rather than presented as finished solves.
