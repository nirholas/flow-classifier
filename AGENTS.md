# AGENTS.md

Notes for AI coding agents working in this repository. Everything here comes from the files in the tree.

## What this repository is

FlowClassifier is a Uniswap v4 hook (Solidity 0.8.26, Foundry, EVM `cancun`). It claims `beforeSwap` and `afterSwap` (address mask `0xc0`), records per pool how many swaps led their block (first by `block.number`) and the absolute tick movement of leading and following swaps, and publishes them through `IFlowStats` (`flowStats`, `leadShareBps`, `leadImpactRatioBps`) and the `FlowObserved` event. It returns a zero delta and no fee override, has no configuration, no owner and holds no funds. It is unaudited.

## Layout

- `src/hooks/FlowClassifierHook.sol`: the hook. The NatSpec holds the summary, prior art and limitation that feed `hook.json` and the site.
- `src/base/`: `ForgeHook` (OpenZeppelin `BaseHook` plus metadata), `ForgeMetadata`.
- `src/interfaces/`: `IFlowStats`. `src/libraries/`: `Saturating` (counters that cap instead of wrapping), `Chains` (v4 `PoolManager` address per chain id).
- `src/demo/` and `script/DeployLocal.s.sol`: faucet tokens, a router and a local-chain deploy for the site's demo.
- `test/FlowClassifierHook.t.sol`: unit and fuzz tests against a real `PoolManager`. `test/utils/ForgeTest.sol` is the shared harness.
- `script/Deploy.s.sol`: mines a CREATE2 salt and deploys.
- `hook.json`: generated manifest (permissions, errors, deployments). `specURI()` points at its published copy.
- `web/`: static site. `web/src/index.html` is the source, `web/build.mjs` writes `web/dist` (gitignored).
- `docs/`: `deploying.md`, `integrating.md`. `lib/`: git submodules.

## Commands

```bash
git clone --recurse-submodules https://github.com/nirholas/flow-classifier
forge build
forge test            # 13 tests, fuzz runs 512 by default
node web/build.mjs    # builds web/dist, no npm install needed
```

There is no npm install step: `package.json` only names scripts that call `forge` and `node`.

## Rules

- A change to a permission flag changes the required address bits (`0xc0`). Update `Deploy.s.sol` `FLAGS`, the test's `deployHookTo` flags, `hook.json` and the README together.
- There is no `configure` and no per-pool configuration. Do not add one to the docs.
- The hook must not change what a swap pays or receives: keep the zero delta and no fee override (a test compares against an unhooked pool).
- `leadImpactRatioBps` returns `0` when it cannot compute a ratio. Do not describe zero as parity (`10_000`).
- A dust swap at the top of a block takes the lead slot, so the figures are aggregate statistics, not a manipulation defence.
- Do not describe the hook as deployed, audited or production-ready. The addresses in `hook.json` marked `deterministic` have no code at them.
- Never commit `.env` or a private key. `PRIVATE_KEY` and `RPC_URL` come from the environment.
- Do not add GitHub Actions workflows.
- Commit messages follow `type(scope): what changed and why`.

## Where to raise things

- Bugs and ideas: https://github.com/nirholas/flow-classifier/issues
- Security issues: https://github.com/nirholas/flow-classifier/security/advisories/new, never a public issue.
