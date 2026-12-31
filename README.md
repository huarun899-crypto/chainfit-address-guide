# ChainFit — public address format checker

A zero-dependency, single-file educational prototype. It checks whether a pasted string resembles a common EVM, Bitcoin, Solana, or TRON address format.

## Run

Open `index.html` in a browser. No installation, wallet connection, server, API key, or transaction is needed.

## Privacy and scope

- All checks run in the browser tab; the page has no network requests and does not persist the input.
- Never paste a seed phrase or private key.
- A format match is not address verification. The tool does not verify checksums, ownership, account existence, token support, chain selection, or exchange deposit compatibility.
- EVM address shape is shared across multiple EVM networks, so the tool cannot determine the intended chain.
- No real funds or signing are involved.

## Progress notes

This is an early prototype created on 2026-12-31 to explore one beginner safety problem: confusing address shape with network compatibility. Future iterations should add carefully tested checksum validation and a clearer network/asset confirmation checklist, while remaining offline-first.

## License

MIT. See `LICENSE`.

