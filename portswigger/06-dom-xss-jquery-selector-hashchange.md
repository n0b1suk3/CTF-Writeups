# DOM XSS in jQuery Selector Sink Using a hashchange Event

**Platform:** PortSwigger Web Security Academy | **Published:** May 13, 2026

## Challenge

This lab contains a DOM-based XSS vulnerability on the home page. It uses jQuery's `$()` selector to auto-scroll to a post whose title comes from `location.hash`. Solve it by delivering an exploit that calls `print()` in the victim's browser.

## Solution

Reading the page's index script shows it slices up the URL to extract the post title used in the jQuery selector. Since jQuery's `$()` will interpret certain strings as HTML rather than a plain selector, an HTML-injection payload placed in the hash triggers a JS error and confirms control:

```
https://ID.web-security-academy.net/#<img src=09 onerror='alert(1)'>
```

A plain hash like `#test` doesn't error — it just returns a length-0 response, which was a useful signal that the input reaches the sink at all.

Delivering the exploit to the victim via an iframe that manipulates its own `src` after load:

```html
<iframe src="https://ID.web-security-academy.net/#" onload="this.src+='<img src=x onerror=print()>'"></iframe>
```

triggers `print()` in the victim's browser, solving the lab.

## Key Takeaways

- Never assume user input only reaches a `selector`-style sink safely — jQuery's `$()` can interpret strings as HTML.
- Watch for signals like empty/rejected responses vs. errors to figure out whether input is reaching the vulnerable sink.
