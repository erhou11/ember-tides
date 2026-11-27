# Ember Tides

A small interactive particle piece: a field of embers drifts above a dark sea. Drag to draw a warm
current through it, click to drop a flare, press `R` for a new tide. The seed lives in the URL hash,
so the same seed always gives the same tide and the same palette.

One self-contained HTML document — no build step, no dependencies, no network calls, no accounts.
Published to mainnet with [ABX FS](https://docs.fs.abx.io/docs/using-abxfs/quickstart), which stores
the directory onchain and serves it from a content gateway.

## Files

- `site/index.html` — the whole piece (inline CSS + JS, vanilla canvas 2D).

## Run locally

```bash
python3 -m http.server 8000 --directory site
# open http://localhost:8000
```

Any static server works; the file also opens directly from disk.

## Reproduce the deployment

Requires Node 22.13+ and a sponsored ABX creator account (`abxfs auth login`).

```bash
npm install -g @artblocks/abxfs-cli
abxfs upload ./site --chain base-sepolia --name "Ember Tides" --embedded   # rehearsal
abxfs upload ./site --chain base --name "Ember Tides" --embedded           # mainnet
```

`abxfs upload` prints the root CID and the gateway URL, and `abxfs info --project-id <id> --org <org> --chain base`
prints them again later.

## License

MIT (see `LICENSE`). No third-party assets: every pixel is drawn at runtime by code in `index.html`.
