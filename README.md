# Mintly Protocol

**AI-powered, non-custodial ETH yield optimization on Ethereum mainnet.**

Mintly deploys a personal smart contract vault for each user, then an AI agent automatically rebalances across Origin Protocol yield sources (OETH, ARM, OUSD) to maximize returns. Users retain full custody and can withdraw at any time.

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Contracts](#contracts)
- [How It Works](#how-it-works)
- [Yield Sources](#yield-sources)
- [Access Control & Security](#access-control--security)
- [Upgradeability](#upgradeability)
- [Deployment](#deployment)
- [Usage](#usage)
- [AI Agent Integration](#ai-agent-integration)
- [Testing](#testing)
- [Contract Addresses](#contract-addresses)
- [Audits](#audits)
- [License](#license)

---

## Overview

Mintly is a yield optimization protocol built on three core principles:

1. **Non-custodial** — Each user gets their own upgradeable proxy contract. The user's wallet is the sole `owner()`. No one else can withdraw user funds.
2. **AI-managed** — A backend agent with `BACKEND_ROLE` monitors yields across Origin Protocol's OETH and ARM vaults, then calls `updatePosition()` to rebalance.
3. **Composable** — The strategy supports OETH (liquid staking), ARM (automated redemption), and OUSD (stablecoin yield), with swaps executed via Curve Router NG.

### Key Properties

| Property | Detail |
|----------|--------|
| Chain | Ethereum Mainnet |
| Proxy pattern | UUPS (EIP-1822) |
| Compiler | Solidity 0.8.28 |
| Framework | Foundry |
| External protocols | Origin Protocol (OETH, ARM, OUSD), Curve Router NG |
| Runtime bytecode | 23,295 bytes |

---

## Architecture

```
User (EOA)
  │
  │  owns
  ▼
ERC1967Proxy ──delegates──▶ MintlyETHStrategy (implementation)
  │                              │
  │                              ├── deposit()      ──▶ OETH Zapper + ARM Zapper
  │                              ├── swapWithCurve() ──▶ Curve Router NG
  │                              ├── withdrawAll()   ──▶ Curve + ARM redemption queue
  │                              ├── depositUSDC()   ──▶ OUSD Vault
  │                              └── withdrawOUSD()  ──▶ OUSD Vault
  │
  │  registered in
  ▼
MintlyStrategyRegistry
  │
  │  deploys proxies via
  ▼
MintlyETHStrategyFactory
```

### Trust Model

| Actor | Role | Capabilities |
|-------|------|-------------|
| **User** | `owner()` of their proxy | Deposit, withdraw, upgrade, emergency reset, set config |
| **Backend** | `BACKEND_ROLE` | Rebalance allocations, execute Curve swaps, claim ARM redemptions |
| **Admin** | `DEFAULT_ADMIN_ROLE` | Whitelist new implementations, manage roles |
| **Guardian** | `GUARDIAN_ROLE` | Pause/unpause the registry in emergencies |

The backend **cannot** withdraw funds to itself — all ETH withdrawals are forced to `owner()`. The backend **cannot** upgrade the proxy. The backend **cannot** bypass slippage protections.

---

## Contracts

### MintlyETHStrategy

`src/Mintly/MintlyETHStrategy.sol`

The core user-facing strategy contract. Each user gets their own proxy instance initialized with their wallet as `owner()`.

**Deposit flow:**
- User calls `deposit()` with ETH
- ETH is split by `splitOETH` / `splitARM` (basis points, summing to 10,000)
- OETH leg: ETH → OETH via OETH Zapper (instant, 1:1)
- ARM leg: ETH → ARM shares via ARM Zapper (instant, market rate)
- OETH and ARM shares are held in the strategy contract, accruing yield

**Withdrawal flow:**
- Owner calls `withdrawAll()` which swaps all OETH → ETH via Curve and requests ARM share redemption
- After the ARM redemption delay (~24h), owner calls `finishWithdrawAll()` to claim ETH and sweep to wallet
- Alternative: `withdrawETH()` for ETH sitting in the contract, `withdrawOETHTokens()` or `withdrawARMShares()` for emergency token transfers to owner

**Rebalance flow (AI-managed):**
- Backend calls `updatePosition(newSplitOETH, newSplitARM, route, swap_params, pools, min_dy)`
- If reducing OETH: swaps OETH → ETH via Curve, deposits ETH to ARM (synchronous)
- If reducing ARM: requests ARM redemption (asynchronous), then `finalizeRebalance()` claims ETH and deposits to OETH

**OUSD flow:**
- Owner calls `depositUSDC(amount, minOUSD)` to mint OUSD from USDC
- OUSD rebases automatically for yield
- Owner calls `withdrawOUSD(amount, minUnitAmount)` to redeem OUSD → USDC

**Curve swap flow:**
- `swapWithCurve()` executes swaps via Curve Router NG
- Route endpoints are validated on-chain: `route[0] == tokenIn`, route terminal == `tokenOut`
- Same-denomination swaps (OETH↔ETH) enforce max 5% slippage on-chain
- Cross-denomination swaps require `min_dy > 0`
- Only OETH, OUSD, and ETH sentinel (`0xEeee...`) are accepted tokens

### MintlyETHStrategyFactory

`src/Mintly/MintlyETHStrategyFactory.sol`

Deploys new user strategy proxies. Not upgradeable — factory logic is simple and stable.

- `createStrategyForUser(user, splitOETH, splitARM)` — deploys an ERC1967Proxy, calls `initialize()`, and registers the strategy in the registry
- Only addresses with `BACKEND_ROLE` can create strategies
- All protocol addresses (OETH, OETH Vault, ARM, WETH, fee recipient) are stored as immutables

### MintlyStrategyRegistry

`src/Mintly/MintlyStrategyRegistry.sol`

Central registry that tracks user→strategy mappings and manages implementation whitelisting. Not upgradeable for integrity guarantees.

- `addStrategy(user, strategy)` / `removeStrategy(user, strategy)` — managed by `BACKEND_ROLE`
- `whitelistImplementation(impl, typeId)` / `deprecateImplementation(impl)` — managed by `DEFAULT_ADMIN_ROLE`
- `pause()` / `unpause()` — managed by `GUARDIAN_ROLE`
- `getUserStrategies(user)` — returns all strategy addresses for a user
- `isWhitelisted(impl)` — checks if an implementation is approved for upgrades
- `getLatestImplementation(typeId)` — returns the newest implementation for a strategy type

### MintlyTypes

`src/Mintly/libraries/MintlyTypes.sol`

Shared struct definitions:

```solidity
struct ETHStrategyInitParams {
    address strategyRegistry;
    address oeth;
    address oethZapper;
    address oethVault;
    address armVault;
    address weth;
    address feeRecipient;
    uint256 strategyTypeId;
    address owner;
    uint256 splitOETH;
    uint256 splitARM;
}
```

### ERC1967Proxy

`src/ERC1967Proxy.sol`

Modified OpenZeppelin ERC1967Proxy that exposes `getImplementation()` publicly. Used by the factory to deploy user strategy proxies.

---

## How It Works

### User Lifecycle

```
1. User signs up on Mintly frontend
       │
2. Backend deploys personal strategy (ERC1967Proxy → MintlyETHStrategy)
       │
3. User deposits ETH via deposit()
       │  ETH is split: e.g. 50% OETH + 50% ARM
       │
4. Yield accrues automatically
       │  OETH: rebasing (balance increases)
       │  ARM: share price appreciation
       │
5. AI agent monitors APYs across OETH and ARM
       │  If OETH APY > ARM APY → shift allocation toward OETH
       │  If ARM APY > OETH APY → shift allocation toward ARM
       │
6. AI calls updatePosition() to rebalance
       │
7. User can withdraw anytime via withdrawAll() + finishWithdrawAll()
```

### Rebalance State Machine

```
                 ┌─────────────┐
                 │   IDLE      │
                 │  (default)  │
                 └──────┬──────┘
                        │
           updatePosition() called
                        │
              ┌─────────┴──────────┐
              │                    │
    OETH → ARM (sync)     ARM → OETH (async)
    Swap + deposit        Request ARM redeem
    Return to IDLE        │
                          ▼
                 ┌─────────────────┐
                 │ REBALANCE       │
                 │ PENDING         │
                 │ (waiting for    │
                 │  ARM claim)     │
                 └────────┬────────┘
                          │
              finalizeRebalance() or
              emergencyResetRebalance()
                          │
                          ▼
                 ┌─────────────┐
                 │   IDLE      │
                 └─────────────┘
```

---

## Yield Sources

### OETH (Origin Ether)

- **APY:** ~3-5% (variable)
- **Mechanism:** Rebasing — the OETH balance in the strategy automatically increases over time
- **Backing:** ETH validators (liquid staking derivatives), DeFi strategies managed by Origin Protocol
- **Deposit:** Instant via OETH Zapper (`deposit{value: ethAmount}()`)
- **Withdrawal:** Swap OETH → ETH via Curve Router NG

### ARM (Automated Redemption Manager)

- **APY:** ~2-4% (variable)
- **Mechanism:** Share price appreciation — ARM shares represent a growing claim on underlying ETH
- **Backing:** Arbitrages stETH discount, idle capital lent on Morpho
- **Deposit:** Instant via ARM Zapper
- **Withdrawal:** Async — request redemption, wait ~24h, then claim. Claims may return WETH (automatically unwrapped by the strategy)

### OUSD (Origin Dollar)

- **APY:** ~4-8% (variable)
- **Mechanism:** Rebasing — OUSD balance increases over time
- **Backing:** USDC/USDT/DAI deployed across DeFi protocols by Origin
- **Deposit:** User transfers USDC, strategy mints OUSD via Origin OUSD Vault
- **Withdrawal:** Redeem OUSD → USDC via Origin OUSD Vault (0.25% fee)

---

## Access Control & Security

### Role-Based Permissions

The strategy uses a two-tier access control system:

1. **`owner()`** — The user's wallet address, set during initialization. Has full control over the strategy including deposits, withdrawals, upgrades, and emergency functions.

2. **`BACKEND_ROLE`** — The AI agent's wallet address, managed by the registry. Can rebalance positions and execute swaps, but **cannot** withdraw funds to itself or upgrade the contract.

### Security Properties

| Property | Guarantee |
|----------|-----------|
| **Funds always go to owner** | `withdrawETH()` called by backend forces recipient to `owner()`. All token withdrawal functions (`withdrawOETHTokens`, `withdrawARMShares`, `withdrawToken`) send to `owner()`. |
| **Max 5% slippage on OETH↔ETH swaps** | Enforced on-chain by `MAX_SLIPPAGE_BPS = 500`. Backend cannot bypass this. |
| **Curve route validation** | `route[0]` must match `tokenIn`, route terminal must match `tokenOut`. Prevents backend from routing through malicious pools. |
| **User-controlled upgrades** | Only `owner()` can call `upgradeTo()`. Implementation must be whitelisted AND be the latest for the strategy type. |
| **Emergency escape hatches** | `emergencyResetRebalance()` clears stuck state. `withdrawOETHTokens()`, `withdrawARMShares()`, `withdrawToken()` allow direct token recovery. |
| **Storage gap** | `uint256[50] private __gap` reserves 50 slots for future upgrade safety. |

### What the Backend Cannot Do

- Withdraw user funds to any address other than `owner()`
- Upgrade the proxy contract
- Change the split allocation beyond valid ranges (must sum to 10,000 bps)
- Execute swaps with tokens other than OETH, OUSD, or ETH
- Bypass the on-chain slippage check

---

## Upgradeability

The strategy uses the **UUPS** (Universal Upgradeable Proxy Standard) pattern:

- Each user's strategy is an `ERC1967Proxy` that delegates calls to a shared implementation
- Only the `owner()` can authorize upgrades via `_authorizeUpgrade()`
- The new implementation must be:
  1. Whitelisted in the `MintlyStrategyRegistry`
  2. The latest implementation for the strategy's `strategyTypeId`
- `uint256[50] private __gap` reserves storage slots for future state variables
- The implementation constructor calls `_disableInitializers()` to prevent direct initialization

### Upgrade Process

1. Admin deploys a new implementation contract
2. Admin calls `registry.whitelistImplementation(newImpl, existingTypeId)` to whitelist it
3. Each user individually calls `strategy.upgradeToAndCall(newImpl, "")` on their proxy
4. Users who don't upgrade continue on the old implementation (no forced upgrades)

---

## Deployment

### Prerequisites

```bash
# Install Foundry
curl -L https://foundry.paradigm.xyz | bash
foundryup

# Set environment variables
cp env.mintly.template .env
# Edit .env:
#   ETH_RPC_URL=<your RPC>
#   PRIVATE_KEY=<deployer key>
#   DEPLOYER_ADDRESS=<deployer address>
#   MINTLY_BACKEND=<backend wallet>
#   MINTLY_GUARDIAN=<guardian multisig>
#   MINTLY_FEE_RECIPIENT=<fee treasury>
#   ORIGIN_OETH=0x856c4Efb76C1D1AE02e20CEB03A2A6a08b0b8dC3
#   ORIGIN_OETH_ZAPPER=0x9858e47BCbBe6fBAC040519B02d7cd4B2C470C66
#   ORIGIN_OETH_VAULT=0x39254033945AA2E4809Cc2977E7087BEE48bd7Ab
#   ORIGIN_ARM_VAULT=0x85B78AcA6Deae198fBF201c82DAF6Ca21942acc6
#   WETH_MAINNET=0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2
```

### One-Command Deploy

```bash
forge script script/Mintly/DeployCompleteSystem.s.sol:DeployCompleteSystem \
  --rpc-url $ETH_RPC_URL \
  --broadcast \
  --verify \
  --slow \
  -vvv
```

This deploys:
1. `MintlyStrategyRegistry` — with admin, backend, and guardian roles
2. `MintlyETHStrategy` — implementation contract
3. Whitelists the implementation in the registry
4. `MintlyETHStrategyFactory` — with all protocol addresses
5. Grants `BACKEND_ROLE` to the factory for strategy registration
6. Creates a sample user strategy owned by the deployer

### Individual Scripts

| Script | Purpose |
|--------|---------|
| `DeployCompleteSystem.s.sol` | Full system deployment |
| `DeployMintlyRegistry.s.sol` | Registry only |
| `DeployMintlyETHStrategy.s.sol` | Implementation only |
| `DeployMintlyFactory.s.sol` | Factory only |
| `CreateUserStrategy.s.sol` | Create a new user strategy |
| `UpgradeMintlyStrategy.s.sol` | Upgrade a single strategy |

---

## Usage

### Deposit ETH

```bash
# Deposit 1 ETH (split automatically by current allocation)
cast send $STRATEGY "deposit()" \
  --value 1ether \
  --rpc-url $ETH_RPC_URL \
  --private-key $USER_KEY
```

### Check Balances

```bash
# Total ETH value (OETH + ARM + idle ETH)
cast call $STRATEGY "getTotalETHValue()(uint256)" --rpc-url $ETH_RPC_URL

# Individual balances
cast call $STRATEGY "getOETHBalance()(uint256)" --rpc-url $ETH_RPC_URL
cast call $STRATEGY "getARMBalance()(uint256)" --rpc-url $ETH_RPC_URL
cast call $STRATEGY "getARMShares()(uint256)" --rpc-url $ETH_RPC_URL

# Allocation split
cast call $STRATEGY "getSplit()(uint256,uint256)" --rpc-url $ETH_RPC_URL
```

### Withdraw All

```bash
# Step 1: Swap OETH → ETH and request ARM redemption
# (route/swap_params/pools from Curve API, min_dy = slippage protection)
cast send $STRATEGY "withdrawAll(address[11],uint256[5][5],address[5],uint256)" \
  $ROUTE $SWAP_PARAMS $POOLS $MIN_DY \
  --rpc-url $ETH_RPC_URL \
  --private-key $USER_KEY

# Step 2: After ARM claim delay (~24h), sweep all ETH to wallet
cast send $STRATEGY "finishWithdrawAll()" \
  --rpc-url $ETH_RPC_URL \
  --private-key $USER_KEY
```

### Emergency Withdrawals

```bash
# Transfer OETH tokens directly to wallet (bypasses swap)
cast send $STRATEGY "withdrawOETHTokens()" --rpc-url $ETH_RPC_URL --private-key $USER_KEY

# Transfer ARM shares directly to wallet
cast send $STRATEGY "withdrawARMShares()" --rpc-url $ETH_RPC_URL --private-key $USER_KEY

# Transfer any ERC20 to wallet
cast send $STRATEGY "withdrawToken(address)" $TOKEN_ADDRESS --rpc-url $ETH_RPC_URL --private-key $USER_KEY
```

---

## AI Agent Integration

The Mintly backend runs a Virtuals GAME agent that monitors yield rates and executes rebalances.

### Agent Capabilities

| Function | Description |
|----------|-------------|
| Monitor APYs | Fetch OETH and ARM current yield rates |
| Calculate optimal split | Determine best OETH/ARM allocation |
| Execute rebalance | Call `updatePosition()` with Curve swap params |
| Finalize rebalance | Call `finalizeRebalance()` after ARM claims mature |
| Claim ARM | Call `claimNextPendingARM()` to process redemption queue |

### ACP Integration (ERC-8004)

Mintly uses the Autonomous Coordination Protocol for agent-to-agent communication:
- **Buyer agent** (Base chain): Creates rebalance jobs with strategy parameters
- **Seller agent** (Ethereum mainnet): Executes the on-chain rebalance transactions

### Rebalance Parameters

The AI agent provides these parameters for each rebalance:

```solidity
function updatePosition(
    uint256 newSplitOETH,     // Target OETH allocation (bps)
    uint256 newSplitARM,      // Target ARM allocation (bps)
    address[11] route,        // Curve Router route
    uint256[5][5] swap_params, // Curve swap parameters
    address[5] pools,         // Curve pools
    uint256 min_dy            // Minimum output (slippage protection)
) external onlyBackend;
```

Curve route parameters are computed off-chain using the `@curvefi/api` package via FFI scripts in `script/Curve/`.

---

## Testing

All tests require an Ethereum mainnet fork.

```bash
# Run all Mintly tests
forge test --fork-url $ETH_RPC_URL --ffi --mc Mintly -vvv

# Individual test suites
forge test --fork-url $ETH_RPC_URL --ffi --mc MintlyDeploymentTest -vvv
forge test --fork-url $ETH_RPC_URL --ffi --mc MintlyDepositTest -vvv
forge test --fork-url $ETH_RPC_URL --ffi --mc MintlyOUSDTest -vvv
```

### Test Coverage

| Suite | Tests | Description |
|-------|-------|-------------|
| `MintlyDeploymentTest` | 15 | Strategy creation, initialization, registry integration |
| `MintlyDepositTest` | 10 | ETH deposits, OETH/ARM splits, yield tracking |
| `MintlyOUSDTest` | 5 | USDC deposits, OUSD minting, OUSD withdrawal |

---

## Contract Addresses

### Protocol Constants (Ethereum Mainnet)

| Contract | Address |
|----------|---------|
| OETH Token | `0x856c4Efb76C1D1AE02e20CEB03A2A6a08b0b8dC3` |
| OETH Zapper | `0x9858e47BCbBe6fBAC040519B02d7cd4B2C470C66` |
| OETH Vault | `0x39254033945AA2E4809Cc2977E7087BEE48bd7Ab` |
| ARM Vault | `0x85B78AcA6Deae198fBF201c82DAF6Ca21942acc6` |
| ARM Zapper | `0x01F30B7358Ba51f637d1aa05D9b4A60f76DAD680` |
| Curve Router NG | `0x16C6521Dff6baB339122a0FE25a9116693265353` |
| OUSD Token | `0x2A8e1E676Ec238d8A992307B495b45B3fEAa5e86` |
| OUSD Vault | `0xE75D77B1865Ae93c7eaa3040B038D7aA7BC02F70` |
| USDC | `0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48` |
| WETH | `0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2` |

---

## Audits

| Date | Type | Status |
|------|------|--------|
| 2026-02-15 | Internal security audit | 3 Critical, 5 High findings identified |
| 2026-02-15 | Audit fix implementation | All Critical + High findings fixed |
| 2026-02-15 | Post-fix adversarial review | All fixes verified, system approved for mainnet |

Audit reports are available in the [`audits/`](./audits/) directory.

---

## License

MIT License — see [LICENSE](./LICENSE) for details.

---

Built with [Foundry](https://book.getfoundry.sh/) | Powered by [Origin Protocol](https://originprotocol.com/) | AI by [Virtuals Protocol](https://virtuals.io/)
