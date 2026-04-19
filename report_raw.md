# T-Swap Raw Audit Findings

Scope: `src/TSwapPool.sol`, `src/PoolFactory.sol`

---

## HIGH

### H-1: `_swap` breaks protocol invariant (x * y = k) by gifting extra output tokens every 10 swaps
- File: `src/TSwapPool.sol`
- Lines: 399-403
```solidity
swap_count++;
if (swap_count >= SWAP_COUNT_MAX) {
    swap_count = 0;
    outputToken.safeTransfer(msg.sender, 1_000_000_000_000_000_000);
}
```

### H-2: `getInputAmountBasedOnOutput` uses wrong fee scalar (10000 instead of 1000), overcharging ~10x
- File: `src/TSwapPool.sol`
- Lines: 293-295
```solidity
return
    ((inputReserves * outputAmount) * 10000) /
    ((outputReserves - outputAmount) * 997);
```

### H-3: `sellPoolTokens` calls `swapExactOutput` with `poolTokenAmount` as `outputAmount` (wrong function / wrong arg)
- File: `src/TSwapPool.sol`
- Lines: 365-375
```solidity
function sellPoolTokens(
    uint256 poolTokenAmount
) external returns (uint256 wethAmount) {
    return
        swapExactOutput(
            i_poolToken,
            i_wethToken,
            poolTokenAmount,
            uint64(block.timestamp)
        );
}
```

### H-4: `swapExactInput` declares named return `output` but never assigns it (always returns 0)
- File: `src/TSwapPool.sol`
- Lines: 298-324
```solidity
returns (uint256 output)
...
uint256 outputAmount = getOutputAmountBasedOnInput(...);
...
_swap(inputToken, inputAmount, outputToken, outputAmount);
// `output` never set
```

### H-5: `LiquidityAdded` event emitted with parameters in wrong order (pool/weth swapped)
- File: `src/TSwapPool.sol`
- Line: 196
```solidity
emit LiquidityAdded(msg.sender, poolTokensToDeposit, wethToDeposit);
```
Event definition (lines 52-56) expects `(lp, wethDeposited, poolTokensDeposited)`.

---

## MEDIUM

### M-1: `deposit` accepts `deadline` parameter but never enforces it (missing `revertIfDeadlinePassed`)
- File: `src/TSwapPool.sol`
- Lines: 113-122
```solidity
function deposit(
    uint256 wethToDeposit,
    uint256 minimumLiquidityTokensToMint,
    uint256 maximumPoolTokensToDeposit,
    uint64 deadline
)
    external
    revertIfZero(wethToDeposit)
    returns (uint256 liquidityTokensToMint)
```

### M-2: `swapExactOutput` has no slippage/maxInputAmount protection
- File: `src/TSwapPool.sol`
- Lines: 337-358
```solidity
function swapExactOutput(
    IERC20 inputToken,
    IERC20 outputToken,
    uint256 outputAmount,
    uint64 deadline
)
    public
    revertIfZero(outputAmount)
    revertIfDeadlinePassed(deadline)
    returns (uint256 inputAmount)
{
    ...
    inputAmount = getInputAmountBasedOnOutput(outputAmount, inputReserves, outputReserves);
    _swap(inputToken, inputAmount, outputToken, outputAmount);
}
```

### M-3: `PoolFactory::createPool` uses `.name()` instead of `.symbol()` for liquidity token symbol
- File: `src/PoolFactory.sol`
- Line: 52
```solidity
string memory liquidityTokenSymbol = string.concat("ts", IERC20(tokenAddress).name());
```

---

## LOW / INFO

### L-1: `PoolFactory::createPool` — no zero-address check on `tokenAddress`
- File: `src/PoolFactory.sol`
- Lines: 47-58

### L-2: `PoolFactory` constructor — no zero-address check on `wethToken`
- File: `src/PoolFactory.sol`
- Lines: 40-42

### L-3: `PoolFactory::createPool` — no check preventing pool creation where `tokenAddress == i_wethToken`
- File: `src/PoolFactory.sol`
- Line: 47

### I-1: `TSwapPool::swapExactInput` visibility should be `external` instead of `public`
- File: `src/TSwapPool.sol`
- Line: 305

### I-2: `TSwapPool::MINIMUM_WETH_LIQUIDITY` magic number referenced in custom error, no indexed event, error is already in strict-typed form — informational only
- File: `src/TSwapPool.sol`
- Line: 45, 124

### I-3: Unused custom error `TSwapPool__InvalidToken` path uses strict `==` comparison — informational
- File: `src/TSwapPool.sol`
- Lines: 391-397

### I-4: `swap_count` state variable is not documented; incentive mechanism lacks natspec
- File: `src/TSwapPool.sol`
- Lines: 46-47, 399-403

### I-5: Missing natspec on several external/public functions (`swapExactInput`, `swapExactOutput`, `sellPoolTokens`, `_swap`)
- File: `src/TSwapPool.sol`
- Lines: 298, 337, 365, 385

### I-6: `_isUnknown` can be simplified / made `pure`-style comparison
- File: `src/TSwapPool.sol`
- Lines: 416-421

### I-7: `PoolFactory` does not emit indexed fields in `PoolCreated` event
- File: `src/PoolFactory.sol`
- Line: 35
