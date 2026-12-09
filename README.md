# Kahoot client (private gate)

A password gate in front of [the X-Network Kahoot client](https://clients.x-network.lol/kahoot),
with the same gate design and the same password as `blooket-play`.

## How it works

1. GitHub Pages serves `index.html` and `gate.js`.
2. `gate.js` checks the password against a salted PBKDF2-SHA256 verifier (600,000
   iterations). Only the salt and the hash are in this repository.
3. After the password matches, a short warning step must be acknowledged.
4. The page then loads `https://clients.x-network.lol/kahoot` in an iframe. That
   origin sends no `X-Frame-Options` and no `frame-ancestors` rule, so it can be
   framed as-is; no proxy is needed for the page itself.
5. A successful unlock lasts for the tab's session.

## Limits

This is a client-side gate, not real access control. The files, the client URL
and the client itself are public. The gate stops casual visitors only. The
client may also call `x-network.lol` directly, so on a network that blocks that
host it can load but fail to start.

This project is not affiliated with Kahoot or X-Network.
