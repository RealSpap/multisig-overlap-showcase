# Public facts

Generated from facts/public-facts.json with python3 scripts/prove.py --write-facts-md. Each fact has six fields: the claim, the network with its chain id, a named block, the replay command, an expiry date and whether it was read.

A fact is a statement about addresses on one network at one block. It stays true only until one of its owners or its threshold changes. After its expiry date it is not vouched for until it is read again. The full owner lists are in facts/public-facts.json.

## curve-emergency-dao-ethereum

- Claim: Curve Finance Emergency DAO Safe (the address listed in Part 1) on Ethereum mainnet: threshold 5 of 9 owners.
- Address: `0x467947ee34af926cf1dcac093870f613c96b1e0c` on Ethereum mainnet (chain id 1)
- Block: number 26529293 on Ethereum mainnet (chain id 1), hash `0x40690d363c6e45adef778e412428bbfaef3f50f77d9a4608fc9cda895b34d98a`, 2026-11-30T16:28:59Z
- Read: yes, read at 16:31Z on 30 November 2026, 2 public RPC endpoints, identical answers, read 2026-11-30T16:31:21Z
- Expires: 2026-12-14
- Replay: `python3 scripts/prove.py --fact curve-emergency-dao-ethereum`
- Same read with cast on Ethereum mainnet (chain id 1): `cast call 0x467947ee34af926cf1dcac093870f613c96b1e0c "getThreshold()(uint256)" --rpc-url https://ethereum-rpc.publicnode.com --block 26529293 ; cast call 0x467947ee34af926cf1dcac093870f613c96b1e0c "getOwners()(address[])" --rpc-url https://ethereum-rpc.publicnode.com --block 26529293`

## curve-emergency-dao-same-address-ethereum

- Claim: Curve Finance Emergency DAO Safe at the address it has on the other chains on Ethereum mainnet: threshold 5 of 9 owners.
- Address: `0x6d447e544d01a59cb0774763bf15526574cfffed` on Ethereum mainnet (chain id 1)
- Block: number 26529293 on Ethereum mainnet (chain id 1), hash `0x40690d363c6e45adef778e412428bbfaef3f50f77d9a4608fc9cda895b34d98a`, 2026-11-30T16:28:59Z
- Read: yes, read at 16:31Z on 30 November 2026, 2 public RPC endpoints, identical answers, read 2026-11-30T16:31:21Z
- Expires: 2026-12-14
- Replay: `python3 scripts/prove.py --fact curve-emergency-dao-same-address-ethereum`
- Same read with cast on Ethereum mainnet (chain id 1): `cast call 0x6d447e544d01a59cb0774763bf15526574cfffed "getThreshold()(uint256)" --rpc-url https://ethereum-rpc.publicnode.com --block 26529293 ; cast call 0x6d447e544d01a59cb0774763bf15526574cfffed "getOwners()(address[])" --rpc-url https://ethereum-rpc.publicnode.com --block 26529293`

## convex-multisig-ethereum

- Claim: Convex Finance multisig on Ethereum mainnet: threshold 3 of 5 owners.
- Address: `0xa3c5a1e09150b75ff251c1a7815a07182c3de2fb` on Ethereum mainnet (chain id 1)
- Block: number 26529293 on Ethereum mainnet (chain id 1), hash `0x40690d363c6e45adef778e412428bbfaef3f50f77d9a4608fc9cda895b34d98a`, 2026-11-30T16:28:59Z
- Read: yes, read at 16:31Z on 30 November 2026, 2 public RPC endpoints, identical answers, read 2026-11-30T16:31:21Z
- Expires: 2026-12-14
- Replay: `python3 scripts/prove.py --fact convex-multisig-ethereum`
- Same read with cast on Ethereum mainnet (chain id 1): `cast call 0xa3c5a1e09150b75ff251c1a7815a07182c3de2fb "getThreshold()(uint256)" --rpc-url https://ethereum-rpc.publicnode.com --block 26529293 ; cast call 0xa3c5a1e09150b75ff251c1a7815a07182c3de2fb "getOwners()(address[])" --rpc-url https://ethereum-rpc.publicnode.com --block 26529293`

## resupply-main-multisig-ethereum

- Claim: Resupply main multisig on Ethereum mainnet: threshold 3 of 5 owners.
- Address: `0xfe11a5009f2121622271e7dd0fd470264e076af6` on Ethereum mainnet (chain id 1)
- Block: number 26529293 on Ethereum mainnet (chain id 1), hash `0x40690d363c6e45adef778e412428bbfaef3f50f77d9a4608fc9cda895b34d98a`, 2026-11-30T16:28:59Z
- Read: yes, read at 16:31Z on 30 November 2026, 2 public RPC endpoints, identical answers, read 2026-11-30T16:31:21Z
- Expires: 2026-12-14
- Replay: `python3 scripts/prove.py --fact resupply-main-multisig-ethereum`
- Same read with cast on Ethereum mainnet (chain id 1): `cast call 0xfe11a5009f2121622271e7dd0fd470264e076af6 "getThreshold()(uint256)" --rpc-url https://ethereum-rpc.publicnode.com --block 26529293 ; cast call 0xfe11a5009f2121622271e7dd0fd470264e076af6 "getOwners()(address[])" --rpc-url https://ethereum-rpc.publicnode.com --block 26529293`

## stakedao-treasury-ethereum

- Claim: StakeDAO treasury Safe on Ethereum on Ethereum mainnet: threshold 3 of 5 owners.
- Address: `0xf930ebbd05ef8b25b1797b9b2109ddc9b0d43063` on Ethereum mainnet (chain id 1)
- Block: number 26529293 on Ethereum mainnet (chain id 1), hash `0x40690d363c6e45adef778e412428bbfaef3f50f77d9a4608fc9cda895b34d98a`, 2026-11-30T16:28:59Z
- Read: yes, read at 16:31Z on 30 November 2026, 2 public RPC endpoints, identical answers, read 2026-11-30T16:31:21Z
- Expires: 2026-12-14
- Replay: `python3 scripts/prove.py --fact stakedao-treasury-ethereum`
- Same read with cast on Ethereum mainnet (chain id 1): `cast call 0xf930ebbd05ef8b25b1797b9b2109ddc9b0d43063 "getThreshold()(uint256)" --rpc-url https://ethereum-rpc.publicnode.com --block 26529293 ; cast call 0xf930ebbd05ef8b25b1797b9b2109ddc9b0d43063 "getOwners()(address[])" --rpc-url https://ethereum-rpc.publicnode.com --block 26529293`

## curve-emergency-dao-optimism

- Claim: Curve Finance Emergency DAO Safe on Optimism: threshold 5 of 9 owners.
- Address: `0x6d447e544d01a59cb0774763bf15526574cfffed` on Optimism (chain id 10)
- Block: number 160228739 on Optimism (chain id 10), hash `0x4efa035ace1433fd22ca88ac30455147eea83f09617af144e2f26e189111df84`, 2026-11-30T16:30:55Z
- Read: yes, read at 16:31Z on 30 November 2026, 2 public RPC endpoints, identical answers, read 2026-11-30T16:31:21Z
- Expires: 2026-12-14
- Replay: `python3 scripts/prove.py --fact curve-emergency-dao-optimism`
- Same read with cast on Optimism (chain id 10): `cast call 0x6d447e544d01a59cb0774763bf15526574cfffed "getThreshold()(uint256)" --rpc-url https://mainnet.optimism.io --block 160228739 ; cast call 0x6d447e544d01a59cb0774763bf15526574cfffed "getOwners()(address[])" --rpc-url https://mainnet.optimism.io --block 160228739`

## sablier-comptroller-admin-optimism

- Claim: Sablier Comptroller admin Safe (a single signer can act) on Optimism: threshold 1 of 4 owners.
- Address: `0x58290bbdb51a4c6b022a81e9cded24be19ca57fd` on Optimism (chain id 10)
- Block: number 160228739 on Optimism (chain id 10), hash `0x4efa035ace1433fd22ca88ac30455147eea83f09617af144e2f26e189111df84`, 2026-11-30T16:30:55Z
- Read: yes, read at 16:31Z on 30 November 2026, 2 public RPC endpoints, identical answers, read 2026-11-30T16:31:21Z
- Expires: 2026-12-14
- Replay: `python3 scripts/prove.py --fact sablier-comptroller-admin-optimism`
- Same read with cast on Optimism (chain id 10): `cast call 0x58290bbdb51a4c6b022a81e9cded24be19ca57fd "getThreshold()(uint256)" --rpc-url https://mainnet.optimism.io --block 160228739 ; cast call 0x58290bbdb51a4c6b022a81e9cded24be19ca57fd "getOwners()(address[])" --rpc-url https://mainnet.optimism.io --block 160228739`

## curve-emergency-dao-base

- Claim: Curve Finance Emergency DAO Safe on Base: threshold 5 of 9 owners.
- Address: `0x6d447e544d01a59cb0774763bf15526574cfffed` on Base (chain id 8453)
- Block: number 64329499 on Base (chain id 8453), hash `0xdb94a519e912da0e404677a1f91d82104724f0b7be86f4638daeec6c7650f900`, 2026-11-30T16:31:15Z
- Read: yes, read at 16:31Z on 30 November 2026, 2 public RPC endpoints, identical answers, read 2026-11-30T16:31:21Z
- Expires: 2026-12-14
- Replay: `python3 scripts/prove.py --fact curve-emergency-dao-base`
- Same read with cast on Base (chain id 8453): `cast call 0x6d447e544d01a59cb0774763bf15526574cfffed "getThreshold()(uint256)" --rpc-url https://mainnet.base.org --block 64329499 ; cast call 0x6d447e544d01a59cb0774763bf15526574cfffed "getOwners()(address[])" --rpc-url https://mainnet.base.org --block 64329499`

## sablier-comptroller-admin-base

- Claim: Sablier Comptroller admin Safe on Base: threshold 2 of 4 owners.
- Address: `0x58290bbdb51a4c6b022a81e9cded24be19ca57fd` on Base (chain id 8453)
- Block: number 64329499 on Base (chain id 8453), hash `0xdb94a519e912da0e404677a1f91d82104724f0b7be86f4638daeec6c7650f900`, 2026-11-30T16:31:15Z
- Read: yes, read at 16:31Z on 30 November 2026, 2 public RPC endpoints, identical answers, read 2026-11-30T16:31:21Z
- Expires: 2026-12-14
- Replay: `python3 scripts/prove.py --fact sablier-comptroller-admin-base`
- Same read with cast on Base (chain id 8453): `cast call 0x58290bbdb51a4c6b022a81e9cded24be19ca57fd "getThreshold()(uint256)" --rpc-url https://mainnet.base.org --block 64329499 ; cast call 0x58290bbdb51a4c6b022a81e9cded24be19ca57fd "getOwners()(address[])" --rpc-url https://mainnet.base.org --block 64329499`

## curve-emergency-dao-arbitrum

- Claim: Curve Finance Emergency DAO Safe on Arbitrum One: threshold 5 of 9 owners.
- Address: `0x6d447e544d01a59cb0774763bf15526574cfffed` on Arbitrum One (chain id 42161)
- Block: number 528897062 on Arbitrum One (chain id 42161), hash `0x22a6634d8de348b39dc45095b0558aebcedeafdf3ae77112f2194f4c2f233917`, 2026-11-30T16:31:15Z
- Read: yes, read at 16:31Z on 30 November 2026, 2 public RPC endpoints, identical answers, read 2026-11-30T16:31:21Z
- Expires: 2026-12-14
- Replay: `python3 scripts/prove.py --fact curve-emergency-dao-arbitrum`
- Same read with cast on Arbitrum One (chain id 42161): `cast call 0x6d447e544d01a59cb0774763bf15526574cfffed "getThreshold()(uint256)" --rpc-url https://arb1.arbitrum.io/rpc --block 528897062 ; cast call 0x6d447e544d01a59cb0774763bf15526574cfffed "getOwners()(address[])" --rpc-url https://arb1.arbitrum.io/rpc --block 528897062`

## odos-router-owner-arbitrum

- Claim: Odos Router V3 owner Safe (a single signer acts alone) on Arbitrum One: threshold 1 of 6 owners.
- Address: `0x498292dc123f19bdbc109081f6cf1d0e849a9daf` on Arbitrum One (chain id 42161)
- Block: number 528897062 on Arbitrum One (chain id 42161), hash `0x22a6634d8de348b39dc45095b0558aebcedeafdf3ae77112f2194f4c2f233917`, 2026-11-30T16:31:15Z
- Read: yes, read at 16:31Z on 30 November 2026, 2 public RPC endpoints, identical answers, read 2026-11-30T16:31:21Z
- Expires: 2026-12-14
- Replay: `python3 scripts/prove.py --fact odos-router-owner-arbitrum`
- Same read with cast on Arbitrum One (chain id 42161): `cast call 0x498292dc123f19bdbc109081f6cf1d0e849a9daf "getThreshold()(uint256)" --rpc-url https://arb1.arbitrum.io/rpc --block 528897062 ; cast call 0x498292dc123f19bdbc109081f6cf1d0e849a9daf "getOwners()(address[])" --rpc-url https://arb1.arbitrum.io/rpc --block 528897062`

## Signers shared by several Safes

- signer-0xbd0a74e5-curve-convex-resupply: One externally owned address is an owner of the Curve Emergency DAO Safe, the Convex multisig and the Resupply main multisig on Ethereum mainnet. Signer `0xbd0a74e51729a4d0b92742e67183c4cbc97bca92` on Ethereum mainnet (chain id 1), Safes curve-emergency-dao-ethereum, convex-multisig-ethereum, resupply-main-multisig-ethereum, read at 16:31Z on 30 November 2026. An address does not say who holds it, so whether one person holds the key cannot be read from the chain.
- signer-0x4046b37f-curve-stakedao: One externally owned address is an owner of the Curve Emergency DAO Safe and of the StakeDAO treasury Safe on Ethereum mainnet. Signer `0x4046b37ffc36b0c723d7fc64e0c763b698d81934` on Ethereum mainnet (chain id 1), Safes curve-emergency-dao-ethereum, stakedao-treasury-ethereum, read at 16:31Z on 30 November 2026. An address does not say who holds it, so whether one person holds the key cannot be read from the chain.

