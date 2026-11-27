# tx.plainer

On-device explanations of Ethereum transactions and signatures, shown to the user before they sign.

> Status: design phase. No code yet. See [docs/architecture.md](docs/architecture.md).

## Idea

Wallets still show users calldata they can't read, so users sign blind. tx.plainer explains what a transaction or signature will do in a sentence or two, on the user's own device, with no cloud LLM and no outside simulation service.

The model doesn't read raw calldata. Code works out the facts, and a small model (~0.8B parameters, under 1 GB) only puts them into words:

1. **Simulate** the transaction against verified state with [Myotis](https://github.com/VesperBats/myotis), locally and trustlessly.
2. **Reduce** the result in deterministic code: asset changes scaled by token decimals, standing permissions (approvals, Permit2, Safe changes, EIP-7702 delegations), labels from [ERC-7730](https://eips.ethereum.org/EIPS/eip-7730) and a selector database, and risk flags.
3. **Narrate** the compact payload (~150–300 tokens) with a small fine-tuned on-device model.
4. **Show** the explanation next to the verified facts, so the user can check every figure.

## How it fits with Myotis and Punicus

| Component | Role |
| --- | --- |
| [Myotis](https://github.com/VesperBats/myotis) | Verified state and EVM simulation |
| **tx.plainer** | Reducer, labels, risk flags, model runtime, training pipeline |
| [Punicus](https://github.com/VesperBats/punicus) | Wallet: builds transactions and signatures, renders the result |

tx.plainer depends on Myotis's simulation output. Myotis doesn't depend on tx.plainer.

## Naming

`tx.plainer` is the project and repository name. Identifiers in code (Rust crate, Kotlin package, Maven artifact, Swift module) use `txplainer`.

## License

To be decided.
