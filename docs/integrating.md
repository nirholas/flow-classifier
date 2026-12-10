# Integrating FlowClassifier

## From Solidity

The hook's constructor takes the chain's v4 `PoolManager`; the contract must sit at an address with the `0xc0` permission bits (see [deploying](deploying.md)). It needs no configuration. Read the stats with `IFlowStats(address(hook)).leadShareBps(key.toId())` and `leadImpactRatioBps`.

```solidity
import {FlowClassifierHook} from "flow-classifier/src/hooks/FlowClassifierHook.sol";
import {PoolKey} from "@uniswap/v4-core/src/types/PoolKey.sol";

PoolKey memory key = PoolKey({
    currency0: currencyA,          // must sort below currency1
    currency1: currencyB,
    fee: 3000,
    tickSpacing: 60,
    hooks: IHooks(address(hook))
});

poolManager.initialize(key, startingSqrtPriceX96);
```

## Identifying the hook from an address

Any caller holding only a hook address can find out what it is, without a registry:

```solidity
IHookMetadata(hookAddress).hookName();   // "FlowClassifier"
IHookMetadata(hookAddress).specURI();    // points at hook.json
```

The permission bits are in the address itself: the low fourteen bits of the hook address are the callbacks it implements, so a caller can read them with no call at all.

## Things that will bite you

- **Deterministic addresses are not deployments.** An address published before a deploy is where the hook *will* be. There is no code at it until the deploy runs.

More at https://flow-classifier.pages.dev.
