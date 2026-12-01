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

## How the app works

`index.html` is a dependency-light static page. It uses the official `genlayer-js` client (loaded from a CDN) configured for StudioNet and calls the contract's read methods (`get_quote_count` / `get_quote`, with string ids) directly from the visitor's browser. There is no backend and no cached or simulated data.

Writes (checking a new quotation) are done in GenLayer Studio with the deployed contract; the app links there with step-by-step instructions.

## Why it matters

Misattributed and fabricated quotes circulate constantly, and a bare link is not proof: the cited page may not contain the words at all. QuoteVerify Studio shows the GenLayer answer to that problem — a checkable, citable on-chain verdict on whether a quotation really appears on the page cited for it, backed by validator consensus over the page's actual content.
