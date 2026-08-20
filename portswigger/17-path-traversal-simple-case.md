# File Path Traversal, Simple Case

**Platform:** PortSwigger Web Security Academy | **Status:** Draft — brief notes only

## Challenge

The simplest form of a file path traversal lab: identify a parameter used to fetch a file on the server, and use `../` sequences to read an arbitrary file instead.

## Progress so far

The approach: find a parameter that maps to a file being fetched server-side, check the page's source for how that parameter is used, then inject a path traversal payload (`../../../etc/passwd`-style) into it.

*These are outline notes only — the specific endpoint, exact payload, and confirmation of a successful read weren't recorded before the notes stopped.*

## Key Takeaways (so far)

- Any endpoint that takes a filename/path as a parameter is worth testing with `../` sequences, encoded and unencoded.
- Check the source/JS for how the parameter is passed to the backend before guessing blindly.
