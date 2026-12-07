# QuoteVerify Studio

A live web app built on the QuoteVerify Intelligent Contract deployed on GenLayer StudioNet. Every record the app shows is read directly from the blockchain — a quotation check is only stored after independent GenLayer validators rendered the cited page and reproduced the exact same verdict and excerpt under the strict equivalence principle.

**Live app:** https://adryanryan03-create.github.io/quoteverify-studio/

## The contract

### QuoteVerify — consensus-verified quotation checks
`verify_quote(url, quote)` renders the cited page, checks whether the claimed quotation appears on it verbatim, copies out the matching sentence exactly as written, and names the page's subject. The record is stored on-chain only when every validator reproduces the same verdict and excerpt. A paraphrase or a quote that is simply not on the page is stored as `NOT_FOUND` — never as a match — and a page that renders differently between fetches fails consensus instead of being recorded.

- Contract: `0xae3b8C4B8874070Ee8072c762f71BDc0EdfBDca4`
- Explorer: https://explorer-studio.genlayer.com/address/0xae3b8C4B8874070Ee8072c762f71BDc0EdfBDca4
- Source: https://github.com/adryanryan03-create/quoteverify-genlayer

Seeded records shown by the app: Neil Armstrong's "one small step" line on Wikiquote is **VERIFIED** with the exact sentence from the page, while the FDR "fear itself" line on a very long page is honestly **NOT_FOUND** because it sits beyond the contract's render window — the contract records the negative instead of guessing.

## v2 — QuoteAttest (two-source attestations)

The app now also reads a second contract, **QuoteAttest**, which
answers the steward feedback on QuoteVerify v1: a quotation must
appear verbatim on **two independent pages**, the contract proves
it on-chain with a deterministic containment check (the normalized
quotation must appear inside the normalized excerpt copied from each
page), and a page that runs past the render window is recorded as
**INCOMPLETE** — never as proof the quote is absent. An attestation
that passes both sources opens a 48-hour challenge window; a
challenge that fails stays in the public challenge log, and only an
attestation that survives dispute can be finalized.

- Contract: `0x31C8BBdFC75464a1E57197917FbfE6D79ABba400`
- Explorer: https://explorer-studio.genlayer.com/address/0x31C8BBdFC75464a1E57197917FbfE6D79ABba400
- Source: https://github.com/adryanryan03-create/quoteattest-genlayer

Seeded attestations shown by the app: four honest **INCOMPLETE**
records on long English Wikipedia/Wikiquote pages (the quoted lines
sit beyond the 6,000-char render window), and one **ATTESTED /
PENDING** record — "I have a dream" on Simple Wikipedia, with a
**FAILED** challenge already in its public log. See
[TESTING.md](https://github.com/adryanryan03-create/quoteattest-genlayer/blob/main/TESTING.md)
for the transactions and read-back verification.

## How the app works

`index.html` is a dependency-light static page. It uses the official `genlayer-js` client (loaded from a CDN) configured for StudioNet and calls the contract's read methods (`get_quote_count` / `get_quote`, with string ids) directly from the visitor's browser. There is no backend and no cached or simulated data.

Writes (checking a new quotation) are done in GenLayer Studio with the deployed contract; the app links there with step-by-step instructions.

## Why it matters

Misattributed and fabricated quotes circulate constantly, and a bare link is not proof: the cited page may not contain the words at all. QuoteVerify Studio shows the GenLayer answer to that problem — a checkable, citable on-chain verdict on whether a quotation really appears on the page cited for it, backed by validator consensus over the page's actual content.
