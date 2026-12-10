# FlowClassifier

FlowClassifier is a Uniswap v4 hook that measures a pool's order flow and publishes the result on-chain: what share of swaps were first in their block, and how much further those leading swaps move the price than the swaps behind them. It does not change what any swap pays or receives. It is unaudited.

- **Site:** https://flow-classifier.pages.dev
- **Catalogue:** https://hookforge.pages.dev
- **Contract:** [`src/hooks/FlowClassifierHook.sol`](src/hooks/FlowClassifierHook.sol)
- **Licence:** Apache-2.0

## What it does

| | |
| --- | --- |
| Callbacks | `beforeSwap`, `afterSwap` (2 of 14, address mask `0xc0`) |
| What it records | Per pool: swap count, leading swap count, cumulative absolute tick movement of leading swaps, and of all other swaps |
| Leading | A swap is leading when it is the first swap this pool sees in the current `block.number` |
| Published as | `flowStats(id)`, `leadShareBps(id)` and `leadImpactRatioBps(id)`, the `IFlowStats` interface, announced through ERC-165. Every swap also emits `FlowObserved(id, lead, ticksMoved)` |
| Effect on swaps | None. `beforeSwap` returns a zero delta and no fee override, and a test checks a swap through a measured pool against an identical unhooked pool |
| Fee | Not touched. The pool keeps whatever fee its key sets, static or dynamic |
| Liquidity | Not touched. The hook claims no liquidity callbacks |
| Where value goes | Nowhere. The hook has no payable function and takes no balance delta, so it holds no funds |
| Pools served | Any number of pools, each with its own counters. No configuration |
| Admin | None. No owner, no pause key, no upgrade path |
| Constructor | `FlowClassifierHook(IPoolManager poolManager)` |

## How it works

Almost every fee mechanism in this catalogue is a guess about who is trading, and each one re-derives the same hidden quantity privately. This hook measures it once and publishes it.

The signature it uses is position in the block. Arbitrage arrives first, because being second is worthless when the whole trade is closing a gap somebody else can close instead. Ordinary flow does not care where in a block it lands. So the split between swaps that led their block and swaps that followed one is a proxy for the split between informed and uninformed flow, and how far each group moves the price is a proxy for how costly the informed half is.

In `beforeSwap` the hook reads the pool's tick and checks whether this pool's last traded block equals `block.number`. In `afterSwap` it reads the tick again, takes the absolute difference, and files the swap under leading or following. It publishes two numbers:

- `leadShareBps`: leading swaps divided by all swaps, in basis points. Zero before any swap.
- `leadImpactRatioBps`: the average ticks moved by a leading swap divided by the average for a following swap, in basis points of a ratio. `10_000` means they move the price equally and `30_000` means leaders move it three times as far. A pool being arbitraged reads well above `10_000`.

Counters saturate instead of wrapping: swap and lead counts at the `uint32` maximum, tick totals at the `uint64` maximum. A saturated counter stops moving and keeps a value a reader can recognise as capped, where a wrapped one would silently report a small number.

Five things follow from the code and are worth knowing before you build on the numbers:

- **The ratio reads zero when it cannot be computed.** It returns `0` unless there are both leading and following swaps, and it also returns `0` when the average following swap moved less than one tick or the average leading swap moved less than one tick. Zero means "no usable ratio", not parity. Parity is `10_000`.
- **The numbers can be gamed by anyone who pays for a swap.** Position in the block is a place in the queue, not a property of the trade. A dust swap at the top of a block takes the lead slot and the large trade behind it is filed under following. A test pins this. Treat the figures as aggregate statistics over many blocks, not as a defence against someone who wants to move them.
- **Impact is measured in ticks, so it is coarse.** A swap that moves the price but stays inside one tick records zero movement, and each average is an integer division of tick totals.
- **"Block" means `block.number`.** On chains where `block.number` is not the chain's own block height (Arbitrum documents it as an approximation of the L1 block number), the first swap of each such interval leads, not the first of each real block.
- **It costs gas.** Every swap through the pool reads the tick twice and writes the pool's counters and pending record to storage, and the trader pays for that gas.

## Prior art

Off-chain, order-flow toxicity is standard: VPIN, markout, and the lead-lag analysis every market maker runs on its own fills. On-chain, hooks consume such signals privately to set a fee. Publishing the measurement itself, from a hook that deliberately does nothing else, so that every other contract can read one pool's flow quality instead of each guessing at it, is the contribution here.

## Where it does not help

First-in-block is a proxy, not a fact. A private-mempool arbitrage that lands second still leads economically, and an ordinary swap that happens to be first is counted as leading. The measure is meaningful in aggregate over many blocks and says nothing reliable about any single swap. On a chain with sub-second blocks where most blocks hold one swap, nearly everything leads and the ratio degenerates.

## Using it

This hook needs no configuration. Deploy it with the chain's v4 `PoolManager` as its only constructor argument (see [Deploy](#deploy); the address needs the `0xc0` bits, so the deploy script mines a CREATE2 salt), then create a pool whose key names it. Every swap through that pool is measured from its first one. A pool's hook is fixed in its key, so an existing pool cannot be attached to it afterwards.

```solidity
PoolKey memory key = PoolKey({
    currency0: currencyA,          // must sort below currency1
    currency1: currencyB,
    fee: 3000,
    tickSpacing: 60,
    hooks: IHooks(address(hook))
});
poolManager.initialize(key, startingSqrtPriceX96);

// later, from any contract or off-chain
uint256 share = IFlowStats(address(hook)).leadShareBps(key.toId());
uint256 ratio = IFlowStats(address(hook)).leadImpactRatioBps(key.toId());
```

Check that a hook speaks the interface with `supportsInterface(type(IFlowStats).interfaceId)`. For a time series, index `FlowObserved(id, lead, ticksMoved)` instead of polling the counters.

### Parameters

None. The hook has no per-pool configuration.

## FAQ

### What is FlowClassifier?

A Uniswap v4 hook that counts, per pool, how many swaps were first in their block and how far they moved the price, compared with the swaps behind them. It publishes the result through `IFlowStats` so that other contracts, routers and indexers can read a pool's flow quality. It changes nothing about the pool.

### What does "leading" mean?

A swap leads when it is the first swap the pool sees in the current `block.number`. Every later swap in that block, and in the same pool, follows. The next block starts a new leader.

### What do `leadShareBps` and `leadImpactRatioBps` mean?

`leadShareBps` is the percentage of swaps that led, in basis points, so `5000` is half. `leadImpactRatioBps` is how far the average leading swap moved the tick divided by the same figure for following swaps, so `10_000` is parity and `30_000` is three times as far. It returns `0` when either population is missing or an average rounds down to zero ticks.

### Does it make swaps more expensive or change the price?

It does not change what a swap pays or receives. `beforeSwap` returns a zero delta and no fee override, and a test compares a swap through a measured pool with the same swap through an identical unhooked pool. It does add gas to every swap, because it writes counters to storage.

### Does it detect arbitrage or MEV?

Not directly. It measures a proxy: arbitrage tends to land first in its block, so a high lead share with a high impact ratio is consistent with a pool being arbitraged. A private-mempool arbitrage that lands second is counted as following, and an ordinary swap that happens to be first is counted as leading. It is meaningful in aggregate and says nothing reliable about any single swap.

### Can the numbers be manipulated?

Yes. Anyone willing to pay a swap fee can take the lead slot with a dust swap, and the larger trade behind it is then counted as following. A test pins that behaviour. Read the figures over many blocks and do not rely on them where someone profits from moving them.

### Can I attach it to a pool that already exists?

No. A v4 pool's hook is part of its key and cannot be changed, so the pool has to be created with this hook's address. There is nothing to configure: initialize the pool and the first swap is measured.

### Which chains does it work on, and is it audited?

Any chain with a Uniswap v4 `PoolManager`, with the `block.number` caveat above. [`src/libraries/Chains.sol`](src/libraries/Chains.sol) lists the `PoolManager` for 18 chains and the deploy script picks it from `block.chainid`. The `deterministic` addresses in [`hook.json`](hook.json) are mined CREATE2 results with no code at them: nothing here is deployed. No third party has audited the contract. It is built on OpenZeppelin's `BaseHook` and tested against a real `PoolManager` with unit and fuzz tests, which is not an audit.

## The callbacks it claims

Uniswap v4 reads a hook's permissions from the low fourteen bits of its own address, which is why deploying one means mining a CREATE2 salt. This hook claims 2 of the fourteen:

- `beforeSwap`
- `afterSwap`

Mask: `0xc0`, so every deployment of this hook has an address ending in those bits.

## It says what it is, on-chain

Every hook in this family implements `IHookMetadata`: four view functions that let an indexer, a wallet, a router or an agent identify a hook from its address alone, with no registry in the loop.

```bash
cast call $HOOK "hookName()(string)"    # FlowClassifier
cast call $HOOK "hookVersion()(string)" # 1.0.0
cast call $HOOK "specURI()(string)"     # the machine-readable manifest
cast call $HOOK "hookTags()(string[])"  # mev, public-good, analytics, order-flow, oracle-free
```

The manifest this repository ships as [`hook.json`](hook.json) is what `specURI()` points at.

## Build and test

```bash
git clone --recurse-submodules https://github.com/nirholas/flow-classifier
cd flow-classifier
forge build
forge test
```

Foundry 1.7 or newer, Solidity 0.8.26, EVM version `cancun` (Uniswap v4 requires transient storage).

## Deploy

```bash
# Dry run: mines the salt and prints the address without sending anything.
forge script script/Deploy.s.sol --rpc-url $RPC_URL

# For real.
forge script script/Deploy.s.sol --rpc-url $RPC_URL --broadcast --verify
```

Needs a funded deployer on the target chain: `PRIVATE_KEY` in the environment, or `--account` / `--ledger`. See [`docs/deploying.md`](docs/deploying.md).

## Status

**Unaudited.** Built on OpenZeppelin's hook bases and tested against a real `PoolManager`. No third party has reviewed this code. Read "where it does not help" above before putting money behind it.

Not affiliated with Uniswap Labs.

<!-- three.ws:growth -->
## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/flow-classifier` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/flow-classifier/issues) or [start a discussion](https://github.com/nirholas/flow-classifier/discussions)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
