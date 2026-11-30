# Counts and how to replay them

## The full table

| | Part 1: Mainnet | Part 2: Superchain | Part 3: Other L2s | Total |
|---|---|---|---|---|
| Protocols checked | 214 | 105 | 109 (across 11 chains) | 428 (sum of the three Parts; a protocol present in several Parts counts once per Part) |
| Multisigs checked | 395 candidate addresses tested, 328 confirmed real Safes | 265 distinct multisig addresses across 255 deployments (311 Gnosis Safe readings plus 11 custom-multisig readings) | 185 confirmed real Safes | 778 confirmed multisig addresses (328 + 265 + 185, summed per Part) |
| Chains covered | Ethereum mainnet | 13 | 11 | 25 |

`scripts/prove.py` fails if the protocol and multisig counts, the headline and the badges disagree. Each update is a dated release: [how to be notified](about.md#get-notified).

## Replay in full

Three commands: `git clone https://github.com/RealSpap/multisig-overlap-showcase`, then `python3 scripts/prove.py` from inside the clone, then `python3 scripts/count_modules.py --safes facts/tracked-safes.tsv --out count.json` to recount the Safes with a module.

My last replay of `prove.py`, read at 16:36Z on 30 November 2026: 26 OK, 0 DIFFERENCE, 0 UNREAD.

No key, no account, public RPC endpoints, Python 3 only. It checks that the At a glance table of the [README](../README.md), the headline sentence and the protocol badges agree, then re-reads the Safes listed in [FACTS.md](../FACTS.md) (network and chain ID, a named block, owners and threshold now and at that block). Every line says OK, DIFFERENCE or UNREAD; an endpoint that does not answer is UNREAD, never a pass. It proves that the published facts match the chain when you run it. It does not prove who holds a key.
