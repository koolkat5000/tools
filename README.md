# Tools

Small static helpers hosted on GitHub Pages: https://koolkat5000.github.io/tools/

## bank-callback.html

Redirect target for Enable Banking applications used by the Balance app.
After the bank approves access, Enable Banking sends the browser here with `?code=…&state=…`; the page offers a link (and tries once automatically) to open `balance://bank/callback?…`, which hands the result back to Balance. If the browser blocks the custom scheme, the same link can be copied into **Settings → Bank sync → Code or link after bank login**.

No data is collected, logged or stored by this page; the query string stays in the browser and is only put into the `balance://` link.
