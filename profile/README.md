# Vanite

<a href="https://vanite.org/"><img align="right" width="32%" src="https://vanite.org/assets/work-field.webp" alt="Visit the Vanite website"></a>

Vanite public testnet v3 lets you mine blocks and check each candidate address for a pattern you choose, such as an address ending in `cafe`.

- **Find your own address.** Choose a prefix and keep mining. When you find a match, your wallet combines the match receipt with your secret to recover the spending key.
- **Search for a friend.** Your friend creates a fresh request for one address and shares the public file. You return a match receipt, and they recover the spending key with the secret they kept.
- **Fill a bounty.** A buyer locks test VNTE for a matching prefix or suffix. The finder signs one claim. The chain verifies the work and pays the finder when the claim succeeds before the deadline.

Desktop and Reference Miner v0.8.0 can earn pool shares while searching for a personal address, a friend’s split-key request or a bounty on **Pool + search (TLS)** port `3444`. Bounty finders can enable auto-claim. Desktop supports multiple wallet addresses and private-key import and export. Use the public RPC to get started, or start Desktop’s bundled full node for local validation and solo mining once synced. [Desktop and Reference Miner downloads](https://github.com/Vanite-VNTE/vanite-tools/releases/tag/v0.8.0) · [Pool setup and payouts](https://github.com/Vanite-VNTE/vanite-docs/blob/main/POOL.md)

[Vanite website](https://vanite.org/) · [Public testnet guide](https://github.com/Vanite-VNTE/vanite-docs/blob/main/TESTNET.md) · [Node v0.3.0](https://github.com/Vanite-VNTE/vanite-node/releases/tag/v0.3.0) · [Block explorer](https://explorer.vanite.org/)
