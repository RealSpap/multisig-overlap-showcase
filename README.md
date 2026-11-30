# multisig-overlap

**The headline finding:** the widest single signer key found sits on 5 independent protocols at once, and one Safe governs the core L1 contracts of 5 Superchain chains. Measured across 428 protocol entries on 25 chains (Ethereum mainnet plus 24 others), each checked directly on-chain.

Redo it in three commands. No key, no account, Python 3 only; an endpoint that does not answer is UNREAD, never a pass.

```bash
git clone https://github.com/RealSpap/multisig-overlap-showcase
```

```bash
python3 multisig-overlap-showcase/scripts/prove.py
```

```bash
python3 multisig-overlap-showcase/scripts/count_modules.py --safes multisig-overlap-showcase/facts/tracked-safes.tsv --out count.json
```

My last replay of `prove.py`, read at 16:36Z on 30 November 2026: 26 OK, 0 DIFFERENCE, 0 UNREAD.

Start here: [the findings](docs/part-1-mainnet.md), [the replayable facts](FACTS.md), [the method and the limits](docs/method.md).

## At a glance

| | Part 1: Mainnet | Part 2: Superchain | Part 3: Other L2s | Total |
|---|---|---|---|---|
| Protocols checked | 214 | 105 | 109 | 428 |
| Multisigs checked | 328 confirmed real Safes | 265 distinct multisig addresses | 185 confirmed real Safes | 778 confirmed multisig addresses |
| Chains covered | Ethereum mainnet | 13 | 11 | 25 |

Full table, counting rule and what the replay proves: [docs/counts.md](docs/counts.md).

## More

[Superchain](docs/part-2-superchain.md), [Arbitrum and other L2s](docs/part-3-arbitrum-and-other-l2.md), [limits](docs/limits.md), [about, access and licence](docs/about.md), [Safes with a module](docs/tracked-safes-modules.md) (list: [facts/tracked-safes.tsv](facts/tracked-safes.tsv)), [same keys, other threshold](docs/same-keys-other-threshold.md), [CONTINUE.md](CONTINUE.md), [free Safe check](https://realspap.github.io/tools/check-your-safe.html).

Structural observations about public key configurations, not allegations about any person or team. Found a signer set that changed? Open an issue with the chain, the address and the block. Findings: [CC BY 4.0](LICENSE). Scripts: MIT ([LICENSE-CODE](LICENSE-CODE)). Cite with [CITATION.cff](CITATION.cff). Dated releases: [feed](https://github.com/RealSpap/multisig-overlap-showcase/releases.atom).
