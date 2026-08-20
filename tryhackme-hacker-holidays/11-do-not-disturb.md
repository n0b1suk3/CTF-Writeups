# HACKER HOLIDAYS: Do Not Disturb

**Platform:** TryHackMe — Hacker Holidays 2026 | **Published:** Aug 8, 2026

## Challenge

"Sign's on the door. Room's active. You have access you were never given, and so does he." An unauthorized-access room combining a NoSQL injection login bypass, session hijacking, SSTI, and a raw-disk privilege escalation.

## Solution

An Nmap scan shows a Node.js/Express app on port 80. Since Node/Express strongly suggests a MongoDB backend, the login form is a natural target for NoSQL injection. Capturing the login POST and switching its body to JSON:

```json
{"username": {"$ne": null}, "password": {"$ne": null}}
```

(with `Content-Type: application/json` set) bypasses authentication entirely — `$ne: null` matches any document — and returns a staff session:

```json
{"ok": true, "role": "staff"}
```

A parallel `ffuf` directory scan finds a `staff/` path that's normally `403`, but the session cookie from the bypassed login (added manually via DevTools) unlocks it. The staff page uses EJS templates, and probing for Server-Side Template Injection by changing `<%= guest %>` to `<%= 7*7 %>` returns `49` in the rendered response — confirming SSTI.

Chaining that into a reverse shell payload and catching it with `nc -lvnp 4444` returns a shell as the `poolside` user:

```
poolside@tryhackme:/home/poolside$ cat user.txt
THM{w4rm_s3ss10n_h1j4ck3d}
```

**Privilege escalation:** enumerating running processes shows a Node.js Inspector debugger listening locally on port 9229 — a debugging interface accidentally left open. Attaching to it:

```
$ node inspect 127.0.0.1:9229
debug> repl
> process.getgid()
995
```

The inspected process belongs to a different, more privileged service account than the current shell — checking its groups shows membership in `disk`, which grants raw access to block devices like `/dev/nvme0n1p1`. From inside the debugger's REPL, Node's `child_process` module can spawn `debugfs` against the raw device directly — bypassing the normal filesystem permission checks that block a non-root user from reading `/root/root.txt`, since `debugfs` reads the filesystem straight off the block device rather than going through the kernel's file permission layer.

```
child_process.execFileSync('debugfs', ['-R', 'cat /root/root.txt', '/dev/nvme0n1p1'])
```

## Flags

```
THM{w4rm_s3ss10n_h1j4ck3d}
THM{r4w_d1sk_4cc3ss_w4s_t00_much}
```

## Key Takeaways

- Any Node/Express + MongoDB login form should be tested with a JSON body and MongoDB operators (`$ne`, `$gt`, etc.) — a classic and still-common NoSQL injection bypass.
- Leaving the Node.js Inspector (`--inspect`) reachable, even on localhost, is a privilege escalation path if any other local user can reach that port — it hands over full code execution in the context of whatever process is being debugged.
- Group membership in `disk` (or similar raw-device groups) is effectively root-equivalent for file *reads*, since tools like `debugfs` bypass normal file permission checks by reading the filesystem structure directly off the block device.
