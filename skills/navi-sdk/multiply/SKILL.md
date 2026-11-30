---
name: multiply
description: Integrate NAVI Multiply leveraged positions, strategy-bound AccountCaps, live quotes and composable PTB builders on Sui.
---

# @naviprotocol/multiply

Use Node.js 22 or later. Install `@naviprotocol/multiply@^0.3.1` with `@mysten/sui@^2.20.2`.

1. Create a client with the application's registered strategies. Without overrides the SDK uses `strategies.vsuiSui` and `strategies.hasuiSui`. A registry key identifies an immutable strategy version and E-Mode. Pass retired keys for wallet discovery.
2. Call `getPosition(owner, { strategy })` to discover registered positions. A missing AccountCap yields an empty list. A retained cap can represent an empty position.
3. Call `quote(owner, strategy, action, constraints)`. Use token-native integer strings for amounts and decimal strings for leverage and health factor. Open/add-principal input must be accepted by the strategy. Live NAVI oracle prices drive risk checks. The default converter uses Astros exact-input routes.
4. Pass the quote and funding coin handles to `buildPTB(tx, quote, { coins })`. It checks expiry and live state. If the quote expires, get a fresh quote before rebuilding. Consume all returned change coins and any newly created cap, set the sender and simulate the complete transaction.

[Type reference](references/types.md) · [Worked example](references/examples/openPosition.md)
