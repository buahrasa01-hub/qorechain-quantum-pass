# Quantum Pass — One Hybrid-Signed Transaction on QoreChain

Entry for the **QoreChain Developer Fest "Build Before Q-Day"**, Quantum Pass track:
a minimal Hardhat project that deploys a `Counter` contract to the QoreChain
testnet through **one hybrid-signed transaction** — secp256k1 + ML-DSA-87
(post-quantum), authorised by a registered PQC key and a live EVM window.

Built from the official `create-qorechain-dapp@latest` (0.14.0) Hardhat
template. The contract and scripts are the unmodified starter template; the
work of this entry is the end-to-end flow: key registration, window opening,
deployment, and on-chain verification.

## Live deployment (testnet `qorechain-diana`, EVM chain ID 9800)

| Item | Value |
| --- | --- |
| Contract (`Counter`) | `0x487fC98c52F7Cd6C02d11B6A1F928254b467600D` |
| Deployer (EVM) | `0x981Bb31a4468a38ef4BD9A7386dF8DE26eF7d729` |
| Deployer (Cosmos) | `qor1nqdmxxjydz3caa9anfecdhudufh004efkqrxj7` |
| Faucet claim | 100 QOR — tx `97EC4E825CE4B8998A40A22D903C6A2636C6ED2338FDBF87D3A04A65461FC19A`, block 11032555 |
| PQC key registration | `registered: F3B3975457DA9BFD58EF81B0CADD5054CEADF17D7E6056C405432C8B36902F7F` |
| EVM window open | `opened: 7A86E5783D341BD9E15F7D1E23A9D1273281AB18E4E2E12B8893A60D57112A64` — 600 blocks, 5 tx, 3,750,000 uqor |

## How the post-quantum claim is verified

1. **Window-open transaction** (`7A86E578…`, height 11032619):
   `GET https://api-testnet.qore.host/cosmos/tx/v1beta1/txs/7A86E5783D341BD9E15F7D1E23A9D1273281AB18E4E2E12B8893A60D57112A64`
   returns `"code": 0` with extension `/qorechain.pqc.v1.PQCHybridSignature`
   (6,172 base64 chars, ≈ 4,627 bytes).
2. The same transaction carries the event `pqc_hybrid_verify` with
   `status: verified` (algorithm `dilithium5`, `hybrid_mode: required`), and
   the event `pqc_evm_window_opened` (expiry height 11033219, `max_txs: 5`,
   `max_value: 3750000`).
3. **Contract on chain:** `eth_getCode` at the contract address returns
   371 bytes of runtime bytecode, and `eth_call count()` returns `0`.
   RPC: `https://evm-testnet.qore.host`.

A 79-second demo video walking through this flow is submitted with the fest
entry (not stored in this repo).

## Setup

```sh
pnpm install
cp .env.example .env   # then put a funded testnet key in .env — never commit it
```

## Build and test

```sh
pnpm build    # hardhat build
pnpm test     # hardhat test, on the simulated network (2/2 pass)
```

## Before you deploy: open an EVM window

QoreChain admits an EVM transaction only when the sender has a registered
**ML-DSA-87** key and a live **EVM authorisation window**:

```sh
pnpm window status         # shows the PQC key / window state
pnpm window recovery-code  # create the QRC1 recovery code (once, keep it safe)
pnpm window register       # registers the PQC key on chain (~0.09 QOR)
pnpm window open           # opens a window (default 600 blocks, 5 tx)
```

Fund the account first — 100 QOR per 24 h from
`https://dashboard.qorechain.io/faucet`.

## Deploy

```sh
pnpm deploy:testnet        # Hardhat Ignition, CounterModule
```

## AI usage

- The demo video's narration was generated with Gemini TTS (en-US, voice
  Kore); the video was assembled from still slides + narration.
- The contract, scripts, and config are the official QoreChain starter
  template, unmodified. This README was drafted with AI assistance.

## License

MIT — see [LICENSE](LICENSE).
