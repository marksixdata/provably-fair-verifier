# Provably Fair Verifier

Verify any CrashFun crash round yourself. The game uses a SHA-256 hash chain of 1,000,000 links: each round reveals the next link, and anyone can hash it forward to check it matches the previously published commitment. The crash point is derived from HMAC-SHA256 with a 52-bit integer: crash = max(1.00, (10000 - edge_bp) / 100 / (1 - X)), capped at 10000x.

## How to verify

1. Take the revealed hash of a finished round.
2. SHA-256 it once — the result must equal the previous round's hash (chain integrity).
3. Compute HMAC-SHA256(key = round salt, message = revealed hash), take the first 52 bits as X in [0,1), apply the formula with edge_bp = 100 (99% RTP demo mode).

Live demo with per-round verification: https://crashfun.com
