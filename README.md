# MYT Whitepaper

## Files
- PDF (latest, December 2026): [docs/MYT_Whitepaper_v1.5.pdf](docs/MYT_Whitepaper_v1.5.pdf)
- PDF (v1.4): [docs/MYT_Whitepaper_v1.4.pdf](docs/MYT_Whitepaper_v1.4.pdf)
- PDF (v1.3): [docs/MYT_Whitepaper_v1.3.pdf](docs/MYT_Whitepaper_v1.3.pdf)
- PDF (v1.2): [docs/MYT_Whitepaper_v1.2.pdf](docs/MYT_Whitepaper_v1.2.pdf)
- PDF (v1.0): [docs/MYT-Whitepaper-v1.0.pdf](docs/MYT-Whitepaper-v1.0.pdf)
- Markdown summary: [docs/whitepaper.md](docs/whitepaper.md)
- Editable source (v1.5): [docs/source/whitepaper-v1.5.html](docs/source/whitepaper-v1.5.html)

## Building the PDF

The PDF is rendered from its HTML source with headless Chromium:

```sh
npm install --no-save playwright
npx playwright install chromium
node docs/source/build_pdf.cjs v1.5
```

## MYT Machine implementation status

MYT Machine phases 4A–4F (payments, machine identity, address binding,
invoices/billing, reputation and selective disclosure of reputation claims) are
released; 4F shipped as stable in
[v0.6.0](https://github.com/MYT-Core/MYT-Machine/releases/tag/v0.6.0). The 4F
verifier learns the selected threshold and public context while the exact count
stays private. Independently controlled payers and service quality require
separate evidence. 4F was reviewed by the MYT maintainers; no independent
third-party audit has been performed.

Sections 12–14 of whitepaper v1.5 describe the implemented scope and the
remaining roadmap, including balance-range and counterparty-blind proofs.

Current MYT Core release: [v1.1.1-mainnet](https://github.com/MYT-Core/MYT/releases/tag/v1.1.1-mainnet) (security and maintenance update on top of v1.1.0-mainnet: upstream Monero security fixes up to v0.18.5.4, RandomX v1.2.3, mainnet checkpoints; no consensus changes).
