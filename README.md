# CREATE2 Vanity (txv1)

CREATE2 Vanity (txv1) (the `create2-vanity-txv1` repository) is a static browser tool that turns `key=value` lines (the built-in example has chainId, creator and message) into a SHA-256 hashed JSON envelope with an `evm` object and a `calldata` field that is just the hex of your input text, and sizes it against the 4,096-byte Solana transaction v1 limit (legacy transactions cap at 1,232 bytes).

Open it at https://nirholas.github.io/create2-vanity-txv1/. Everything runs in your browser: no server, no account, no analytics, no key custody.

Despite the name, it computes no CREATE2 address and searches for no salt. The code has no Keccak-256, no init code or init code hash, no salt or deployer handling and no difficulty estimate: `creator=0x0000...` and `chainId=8453` are copied into the JSON as typed. The `calldata` field is `0x` plus the hex of the UTF-8 bytes of the whole input text, key names included, not ABI-encoded data for any contract. For a real CREATE2 vanity-address grinder, see the separate [nirholas/create2-vanity](https://github.com/nirholas/create2-vanity) repository.

## What it does

1. You edit a text box. One `key: value` (or `key=value`) per line. The default is:

   ```
   chainId=8453
   creator=0x0000000000000000000000000000000000000000
   message=first across two execution worlds
   ```
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`evm`), a `createdAt` timestamp, `contentHash` (SHA-256 of your trimmed input text, via Web Crypto), and your lines as an `evm` object, `calldata` (`0x` plus the hex of the trimmed input text's UTF-8 bytes, key names included), and `solanaEnvelope: "first/1"`. Values are copied as typed and not validated.
3. The meter shows the JSON's UTF-8 size (the hex roughly doubles the text), how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `create2-vanity-payload.json`.
5. **Connect wallet** asks an injected EIP-1193 wallet (`window.ethereum`) for accounts and shows the shortened address. If there is none, it falls back to Wallet Standard and labels the button `v1` or `no v1` from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature.

It does not compute a CREATE2 address, hash with Keccak-256, search for or estimate a vanity salt, ABI-encode calldata, deploy a contract, sign, or send anything. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/create2-vanity-txv1
cd create2-vanity-txv1
npm test          # checks concept.json and app.js and the key=value parser
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is CREATE2 Vanity (txv1)?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that records `key=value` notes as a hashed JSON envelope with a hex dump of the text and shows how it sizes against Solana transaction v1.

### Does it compute CREATE2 addresses or search for vanity salts?

No. There is no Keccak-256, no init code and no search loop in the code, so no address is ever derived and there is no difficulty figure. The tagline's idea, modelling CREATE2 addresses and salt search difficulty, is not implemented. The `creator` and `chainId` lines are copied into the `evm` object like any other line.

### What is the calldata in the output?

`0x` followed by the hex of the UTF-8 bytes of your whole trimmed input text, including the key names. It is deterministic, but it is not a function selector plus ABI-encoded arguments, so a contract call cannot use it as is.

### Is this the same project as the create2-vanity repository?

No. They are separate repositories. [nirholas/create2-vanity](https://github.com/nirholas/create2-vanity) is described as a CREATE2 vanity address grinder. This repository is a small Solana transaction v1 sizing prototype that reuses the CREATE2 idea only in its name and example input. Its internal product slug is still `create2-vanity`, which is why the download is named `create2-vanity-payload.json`.

### Is the output deterministic?

The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The `calldata` is too. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

One field per line. Each line is split at its first `:` or `=`, so values can contain further colons or equals signs (a URL such as `endpoint: https://host:8443/x` stays whole). Lines with no separator are left out of the `evm` object (they still end up in the calldata), and a repeated key keeps its last value.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only requests accounts from an EVM wallet, or connects through Wallet Standard and reads which Solana transaction versions it supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/create2-vanity-txv1&type=Date)](https://www.star-history.com/#nirholas/create2-vanity-txv1&Date)

<!-- three.ws:growth -->
## Support the project

If create2-vanity-txv1 saves you time, **[star it on GitHub](https://github.com/nirholas/create2-vanity-txv1)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=create2-vanity-txv1%3A%20Generate%20deterministic%20EVM%20CREATE2%20address%20searches%20and%20compare%20the%20artifact%20envelope%20with%20Solana&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fcreate2-vanity-txv1) · [Share on Bluesky](https://bsky.app/intent/compose?text=create2-vanity-txv1%3A%20Generate%20deterministic%20EVM%20CREATE2%20address%20searches%20and%20compare%20the%20artifact%20envelope%20with%20Solana%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fcreate2-vanity-txv1) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fcreate2-vanity-txv1) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fcreate2-vanity-txv1&t=create2-vanity-txv1%3A%20Generate%20deterministic%20EVM%20CREATE2%20address%20searches%20and%20compare%20the%20artifact%20envelope%20with%20Solana) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fcreate2-vanity-txv1&title=create2-vanity-txv1%3A%20Generate%20deterministic%20EVM%20CREATE2%20address%20searches%20and%20compare%20the%20artifact%20envelope%20with%20Solana)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/create2-vanity-txv1` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/create2-vanity-txv1/issues) or [start a discussion](https://github.com/nirholas/create2-vanity-txv1/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/create2-vanity-txv1)](https://github.com/nirholas/create2-vanity-txv1/graphs/contributors)

<!-- /three.ws:growth -->
