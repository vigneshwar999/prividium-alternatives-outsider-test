# Method

## Question
For each alternative to ZKsync Prividium, what can a stranger with a browser reach?

## Steps (19 December 2026)
1. **Prividium:** open chainlist.org/chain/51888 (Memento). Open the listed RPC in a browser. Check the RPC host and the main domain on dnschecker.org (type A).
2. **Canton:** open cantonscan.com. Read the 24h stats, the latest transfers, and open one event.
3. **Rayls:** open explorer.rayls.com. Read the latest blocks and transactions, then open the TokenOne vault contract (0x1811630B90e6966573e809270a5e9316A25DE6fe).
4. **Besu + Paladin, Avalanche Evergreen:** these are permissioned networks run by their members. There is no shared public endpoint to test, so they are compared from docs only.

## Rules
- No wallet connected, nothing signed.
- Observed facts are kept apart from documented claims; documented claims link to their source in SOURCES.md.
- Price, burn and APY figures are not used.

## Limits
- One day, one browser, one region for the browser test (DNSChecker covers many regions).
- The Memento listing is marked deprecated, so a dead RPC does not prove intent.
- Cantonscan is a third-party explorer by Proof Group; its numbers are its own.
