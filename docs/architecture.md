# On-device LLM for explaining Ethereum transactions

Design notes, November 2026.

No published small on-device model explains Ethereum transactions yet, and under 1 GB is a realistic size. The weak spot is training on raw calldata, not model size: use deterministic decoding and local simulation for the facts, and a small LLM only to put them into words.

**The idea:** have a cheap LLM explain every mainnet transaction in English, train a small model on (explanation, calldata) pairs, bundle it with a mobile wallet, and have it explain each transaction before the user signs.

## Does it exist?

Nothing public does exactly this. Commercial wallets may have unpublished work.

| Project | What it does | Gap vs. the idea |
| --- | --- | --- |
| [DMind-3-nano](https://huggingface.co/DMindAI/DMind-3-nano) | 270M model built for wallets, runs on-device; maps natural language to function calls (`SEARCH_TOKEN`, `EXECUTE_SWAP`) | Opposite direction (intent to call, not tx to explanation); labelled experimental |
| [TxSum / MATEX](https://aclanthology.org/2026.findings-emnlp.366.pdf) | Research dataset and multi-agent system (Qwen3-Max backbone, Findings of EMNLP 2026) that explains DeFi transactions | Cloud-only, not on a phone |
| [DeepTx](https://arxiv.org/html/2510.18438) | Pulls execution features and known malicious indicators; an LLM combines them into a risk assessment | Risk verdict, cloud LLM |
| [hexray](https://github.com/onyb/hexray), [calldata-guardian](https://github.com/Baneado98/calldata-guardian), [SignGuard](https://devfolio.co/projects/signguard-c190) | Hackathon/dev tools: decode with normal code, then a cloud LLM explains | Cloud LLM, not bundled |
| [Colibri TSA](https://www.corpuscore.tech/blog/dont-sign-blind-explaining-ethereum-transactions) | Simulates on verified state, then a fine-tuned Qwen3.5-4B explains in the browser (WebGPU) | ~2.4 GB download, desktop browser target (see case study below) |
| [ERC-7730](https://eips.ethereum.org/EIPS/eip-7730) clear signing | Deterministic JSON descriptors per contract, shipped with a neutral registry; no ML | Registry-based: only covers contracts that have a descriptor |

ERC-7730's coverage gap is the long tail a small model could fill.

## Realistic size

Under 1 GB is easy; 270M–1B parameters is the right range for a narrow task.

| Model | Size on device |
| --- | --- |
| [Qwen3.5-0.8B](https://huggingface.co/unsloth/Qwen3.5-0.8B-GGUF) | ~0.5 GB download (Q4_K_M GGUF); ~580 MB runtime memory at 4K context ([source](https://huggingface.co/ariacompute/qwen3.5-0.8b_q4)) |
| [Gemma 3 270M](https://developers.googleblog.com/en/own-your-ai-fine-tune-gemma-3-270m-for-on-device/) | under 300 MB memory after quantization |

A model this small only works well if its input is already structured, which leads to the main problem.

## Where the pipeline breaks

Training on raw calldata produces a model that is wrong in exactly the cases that matter.

1. **Calldata doesn't fully define what a transaction does.** It depends on the `to` contract's code, proxy implementations, current state (token decimals, who the spender is) and nested execution (multicall, delegatecall, Permit2). Labels written from raw calldata will often be wrong, and the student model learns those errors.
2. **Small models are bad with hex.** Turning 32-byte words into decimal amounts, adjusting for decimals and spotting `2^256-1` approvals is exactly what 0.5B models get wrong.
3. **Attackers choose the input.** Drainer contracts with names like `claimRewards()`, selector collisions and look-alike addresses are built to look harmless. Mainnet history is mostly benign, so the model learns that unfamiliar usually means harmless. A fluent wrong explanation is worse than showing hex, because it gives false confidence.
4. **Many drains are signatures, not transactions.** EIP-712 typed data, Permit and Permit2 need to be in scope too.

## What to build instead

Use code for the facts and the small LLM only to put them into words.

1. **Decode with normal code:** ABI from [Sourcify](https://sourcify.dev), ERC-7730 descriptors where they exist.
2. **Simulate locally** with `eth_call`/tracing against verified state, giving asset diffs, approvals and touched contracts. This is where [Myotis](https://github.com/VesperBats/myotis) fits. Wallet simulation today usually means sending the transaction to an outside simulator, which then sees the proposed call before the user has approved it ([Ledger research](https://www.ledger.com/academy/series/n3xt/research-transaction-simulation-privacy-tradeoff)). Simulating trustlessly on the phone removes both the trust and the privacy leak.
3. **Small LLM (270M–0.8B)** turns that structured result into a sentence. The UI still shows the facts it came from, so the model can't contradict them unnoticed.

**Training data:** the distillation idea still works with this design. Have a strong teacher model label (structured trace + state diff) → explanation, and drop any labels that contradict the simulated state diff. Sample by unique (contract, selector) patterns rather than all ~3B transactions, and deliberately add known drainer and phishing cases.

## Design refinements

The reducer between simulation and model does the security work; the model only narrates a compact, verified payload.

1. **Risk flags computed in code.** Hard checks such as `has_delegatecall`, `unlimited_approval`, `unknown_spender`, `modifies_proxy_impl` and `reverts` are set by the reducer. The model explains set flags; it never does threat detection itself.
2. **Standing permissions as their own category.** List changes that outlive the transaction without moving funds: `ApprovalForAll`, Permit2 allowances, Safe changes (owners, threshold, modules, fallback handler) and EIP-7702 delegations.
3. **Simulating signatures.** Signatures can't be executed, so simulate what they authorize:
   - Permit / Permit2: simulate `permit()` followed by the spender's `transferFrom()`, to show what the signature unlocks.
   - Safe signature: simulate the `execTransaction` it authorizes.
4. **Simulation vs. inclusion gap.** A contract can branch on `block.timestamp`, `block.number` or `coinbase`: harmless in simulation, malicious on-chain. The EVM inspector flags these opcode reads so the wallet warns the user. Also flag reads of storage in contracts the attacker controls, since that state can flip before inclusion.
5. **Compact payload, ~150–300 tokens.** Pre-scaled net asset changes, standing approvals, a short call summary and flags. Against Colibri's 16k window with Solidity source, this is what makes 0.8B realistic.
6. **Same format in training and inference.** Every training sample goes through the exact reducer the wallet uses, so the student sees production-shaped input.

**Token metadata caveat:** reading `symbol()` and `decimals()` against proven state proves what the contract returns, not that the token is genuine; any scam token can return `"USDC"`. Trust decimals from proven state. Trust names and symbols only for addresses on a bundled allowlist; otherwise show "unverified token claiming USDC".

Example reduced payload:

```json
{
  "chain": "Ethereum Mainnet",
  "sender": "YOU (0x1234...abcd)",
  "status": "SUCCESS",
  "net_balance_changes": [
    { "account": "YOU", "asset": "USDC", "token": "0xA0b8...eB48", "delta": "-500.00" },
    { "account": "YOU", "asset": "ETH", "delta": "+0.1421" }
  ],
  "standing_approvals": [
    { "asset": "USDC", "spender": "Permit2", "amount": "UNLIMITED" }
  ],
  "call_summary": [
    "CALL USDC.approve(spender=Permit2, amount=MAX_UINT256)",
    "CALL UniversalRouter.execute(commands, inputs)"
  ],
  "flags": ["UNLIMITED_APPROVAL", "BLOCK_TIMESTAMP_READ"]
}
```

## Fit with Myotis and Punicus

tx.plainer is a separate component between [Myotis](https://github.com/VesperBats/myotis) and [Punicus](https://github.com/VesperBats/punicus): Myotis simulates, tx.plainer turns the result into facts and an explanation, Punicus orchestrates and renders.

1. Punicus builds the transaction or signature and calls Myotis `simulate` (a synthetic bundle for signatures).
2. Myotis returns the raw simulation result from verified state.
3. tx.plainer reduces it to `{ facts, flags, explanation }`.
4. Punicus renders the facts next to the explanation.

| Component | Owns | Doesn't own |
| --- | --- | --- |
| Myotis | Verified state, EVM simulation, inspector output | Model, wording, risk policy |
| tx.plainer | Reducer, labels (ERC-7730, selector DB, token allowlist), risk flags, SLM runtime, training pipeline | Network access, state |
| Punicus | Building txs and signatures, model download UX, signing UI | Decoding, explanation |

**Why this split:**

- Myotis is positioned as "trustless Ethereum data access primitives". A verified `simulate` fits that and serves other integrators too; a ~500 MB model, wording rules and risk policy don't, and would tie Myotis releases to model updates.
- One-way dependency: tx.plainer depends on the Myotis result schema, Myotis knows nothing about tx.plainer. An adapter for Colibri's `colibri_simulateTransaction` output allows a direct benchmark against their 4B.
- tx.plainer is a pure function (tx, simulation result) → explanation with no network access, so it is easy to test and the training pipeline runs exactly the shipped code.
- Not inside Punicus: reducer and training pipeline share code, which is easier as a standalone library, and other wallets can adopt it.

**Move clear signing from Punicus into tx.plainer.** ERC-7730 decoding is one of the reducer's label sources. Two decoders would sooner or later disagree about the same transaction, which the user sees as a contradiction. Punicus keeps only the rendering.

**Requirements on Myotis:**

- [ ] Simulate a sequence of calls in order with a chosen sender (needed for `permit()` + spender `transferFrom()`)
- [ ] Inspector output: call tree incl. DELEGATECALL and CREATE, logs, storage and balance diffs, EIP-7702 code changes, flags for TIMESTAMP / NUMBER / COINBASE reads
- [ ] Token calls (`decimals()`, `symbol()`) against the same state, during or right after the simulation

**Library vs. RPC:** Punicus uses in-process library calls, which suits Android lifecycle handling and iOS, where an RPC server isn't an option. For third-party wallets, the Myotis daemon could optionally load tx.plainer as a plugin exposing an `explain` endpoint, as a separate module so Myotis core stays clean.

**Open question:** does Myotis's simulation exist in both the Rust and the Java engine? If only in Rust (revm), the inspector requirements apply only there.

## Case study: why Colibri uses a 4B model

Colibri's explainer uses a ~2.4 GB model because it gives the model a reasoning job, not a wording job. corpus.core hasn't published its rationale; what follows is read from their code and docs.

**What they ship** ([webllm.ts](https://github.com/corpus-core/colibri-stateless/blob/main/bindings/emscripten/packages/explainer/src/providers/webllm.ts), [doc.md](https://github.com/corpus-core/colibri-stateless/blob/main/bindings/emscripten/packages/explainer/doc.md)):

| Property | Value |
| --- | --- |
| Model | `colibri-tsa-4b-q4f16_1-MLC`, fine-tune of Qwen3.5-4B, 4-bit |
| Download | ~2.4 GB |
| VRAM | ~3.9 GB with 16k context (their estimate, not measured) |
| Runtime | WebLLM on WebGPU in the browser (current Chrome or Edge) |
| Roadmap | Code comment says larger variants come later |

**Why it's that big:**

1. **Long input.** The prompt carries the transaction overview, events, state reads, state changes, call trace and up to 10,000 characters of Solidity source by default ([prompt.ts](https://github.com/corpus-core/colibri-stateless/blob/main/bindings/emscripten/packages/explainer/src/prompt.ts)). Hence the 16k context; 32k was also considered.
2. **Reasoning, not wording.** Inferring intent from Solidity and a trace is a reasoning task, where 0.5–1B models fall apart. The design above keeps interpretation in code.
3. **Even 4B needed guardrails.** Per [issue #376](https://github.com/corpus-core/colibri-stateless/issues/376), the first fine-tune repeated amounts, spammed addresses, added negative filler ("no token approval was involved") and narrated as an observer, not to the signer. The model writes `eth://` placeholder links, and only addresses in the address book become real links, so an invented address never becomes clickable.
4. **Desktop target.** ~3.9 GB of VRAM suits a laptop GPU, not most phones.

**Implication for this idea:** under 1 GB only works with a much smaller input: decoded, labelled facts (decimal amounts, named tokens and addresses), no Solidity source, ~2–4k context. Shorter context also cuts the KV cache, which grows with context length.

**Cheap first experiment:**

- [ ] Generate prompts with Colibri's prompt builder, with the Solidity source budget set small or removed
- [ ] Fine-tune Qwen3.5-0.8B on those shorter prompts
- [ ] Compare it against Colibri's 4B on the same transactions

## Sources

- [DMind-3-nano model card](https://huggingface.co/DMindAI/DMind-3-nano/blob/main/README.md)
- [TxSum / MATEX, Findings of EMNLP 2026](https://aclanthology.org/2026.findings-emnlp.366.pdf) · [arXiv preprint](https://arxiv.org/abs/2512.06933)
- [DeepTx: Real-Time Transaction Risk Analysis](https://arxiv.org/html/2510.18438)
- [hexray](https://github.com/onyb/hexray) · [calldata-guardian](https://github.com/Baneado98/calldata-guardian) · [SignGuard](https://devfolio.co/projects/signguard-c190)
- [ERC-7730](https://eips.ethereum.org/EIPS/eip-7730) · [Clear Signing launch (Sourcify)](https://docs.sourcify.dev/blog/clear-signing-launch/) · [Trezor Clear Signing](https://trezor.io/guides/sending-receiving-staking-funds/interacting-with-smart-contracts/clear-signing)
- [corpus.core: Don't sign blind (TSA post, Oct 2026)](https://www.corpuscore.tech/blog/dont-sign-blind-explaining-ethereum-transactions)
- Colibri explainer: [webllm.ts](https://github.com/corpus-core/colibri-stateless/blob/main/bindings/emscripten/packages/explainer/src/providers/webllm.ts) · [doc.md](https://github.com/corpus-core/colibri-stateless/blob/main/bindings/emscripten/packages/explainer/doc.md) · [prompt.ts](https://github.com/corpus-core/colibri-stateless/blob/main/bindings/emscripten/packages/explainer/src/prompt.ts) · [issue #376](https://github.com/corpus-core/colibri-stateless/issues/376)
- [Qwen3.5-0.8B sizes](https://www.developersdigest.tech/local-models/qwen3-5-0-8b) · [Qwen3.5-0.8B q4 memory breakdown](https://huggingface.co/ariacompute/qwen3.5-0.8b_q4)
- [Fine-tune Gemma 3 270M for on-device](https://developers.googleblog.com/en/own-your-ai-fine-tune-gemma-3-270m-for-on-device/)
- [Ledger: transaction simulation privacy tradeoff](https://www.ledger.com/academy/series/n3xt/research-transaction-simulation-privacy-tradeoff)
