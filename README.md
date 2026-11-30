# Shielded Dollar Protocol (SDP)

Protocol documentation for a reserve-backed dollar that lives inside Zcash's shielded pool, and the shielded-native DeFi built on top of it.

The whole documentation is one static page: [`docs/index.html`](docs/index.html). It has no build step and no dependencies; the architecture drawings are inline SVG.

**Status:** specification draft v0.1. Nothing is deployed. Zcash Shielded Assets (ZSAs) are not enabled on Zcash mainnet and no activation date is set. Figures marked "model" are scenario outputs from stated assumptions, not forecasts.

## What is in the page

1. Overview, protocol invariants and roles
2. Problems solved on Zcash
3. Zcash now versus with the protocol at scale
4. Verticals: payments and shielded DeFi
5. Volume scenarios and a capacity chart
6. Architecture: system, mint flow, redemption flow, key custody, capacity path
7. Engineering scope: work packages, design decisions, phases and gates
8. The Zcash engineering landscape: what helps, what is depended on, what is a risk
9. Threat model
10. Regulatory notes (not legal advice)
11. Contribute to the research
12. Sources

## View it locally

Open `docs/index.html` in a browser, or serve the folder:

```sh
python3 -m http.server --directory docs 8000
```

## Publish with GitHub Pages

Settings, Pages, "Deploy from a branch", branch `main`, folder `/docs`. The `.nojekyll` file in `docs/` makes Pages serve the file as is.

## Rename the protocol

"Shielded Dollar Protocol", "SDP" and "zUSD" are working names. To change them everywhere:

```sh
sed -i 's/Shielded Dollar Protocol/NewName Protocol/g; s/\bSDP\b/NP/g; s/\bzUSD\b/nUSD/g' docs/index.html README.md
```

## Contributing

Corrections are welcome, especially to the facts in sections 3 and 8, which change quickly. Open an issue or pull request with a dated primary source.

## License

MIT. See [LICENSE](LICENSE).
