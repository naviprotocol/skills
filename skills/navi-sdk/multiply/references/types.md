# Multiply types

| Export | Integration contract |
| --- | --- |
| `Strategy` | `registryKey`, `market`, distinct collateral and debt coin types, and a principal coin type from that pair. Optional `acceptedInputCoinTypes` defaults to principal only. Optional `emodeId` includes valid ID zero. |
| `Action` | `open` takes amount and target leverage. `add_principal` and `remove_principal` take amount and optional target. `set_leverage` takes target only. `repay` uses debt atoms, `add_collateral` uses collateral atoms, and `close` takes no amount. |
| `Constraints` | `minHealthFactor: string`, `maxSlippageBps: number`, optional `maxLeverage: string`. The ceiling is checked at minimum conversion output. Close, repay and add-collateral remain available above the leverage ceiling. |
| `MultiplyQuote` | Owner, strategy, action, constraints, expiry, estimates (inputs, outputs and minimums) and execution plan. |
| `BuildInputs` / `BuildResult` | Inputs pair a coin type with a PTB coin argument. The result includes remaining coins, the AccountCap and an optional newly created cap to transfer. |
