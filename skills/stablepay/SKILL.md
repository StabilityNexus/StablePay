---
name: stablepay
description: Integrate the StablePay checkout widget for local Tectonic stablecoin payments in React. Use when adding StablePay, configuring a checkout, or handling payment callbacks.
---

# StablePay Checkout Integration

## Status: local Tectonic preview only

There is no public Tectonic deployment. This skill targets the local preview
build of `stablepay-sdk`.

- **Do not use npm `stablepay-sdk@1.0.3`.** It is the legacy Djed build and has
  different dependencies, networks, config keys, and callback fields.
- **Do not claim Sepolia, Ethereum Classic, Milkomeda, or mainnet support.**
  The current SDK only configures `tectonic-local` on chain `31337`.
- **Do not invent a Tectonic contract address.** Use the address printed by the
  local deploy script or provided by the operator.

The canonical source of truth is `stablepay-sdk/INTEGRATION.md` in the StablePay
repository. This skill repeats the minimum contract so it remains usable when
the repository is not open.

## When to use

Use this skill when the user wants to:

- add a StablePay checkout to a React app;
- configure a merchant receiving address and stablecoin amount;
- run the checkout against a local Tectonic deployment;
- handle the `onTransactionComplete` callback;
- debug a StablePay widget that is not connecting, quoting, or paying.

## Prerequisites

- React 18 or React 19.
- A Vite, Next.js, or similar React app.
- An injected EIP-1193 wallet such as MetaMask.
- A local Tectonic deployment on chain `31337`.
- The Tectonic contract address from `tectonic-local/deployments/local.json`
  or the deploy script output.

Next.js: put the widget in a client component (`"use client"`). It uses browser
wallet APIs.

## Install the local preview

From the StablePay repository:

```bash
cd stablepay-sdk
npm install
npm run build
npm pack
```

In the merchant app:

```bash
npm install /absolute/path/to/stablepay-sdk-2.0.0-preview.1.tgz
```

Use the local tarball or a local `file:` dependency. Do not run a bare
`npm install stablepay-sdk`.

Verify the installed version:

```bash
node -p "require('stablepay-sdk/package.json').version"
```

Accept `2.0.0-preview.1` or another approved `2.x` preview. If it reports
`1.0.3`, stop: the app has the legacy Djed package.

## Minimal integration

```jsx
import StablePay from 'stablepay-sdk';
import 'stablepay-sdk/dist/esm/styles.css';

const tectonicAddress = import.meta.env.VITE_TECTONIC_ADDRESS;
if (!tectonicAddress) {
  throw new Error('Set VITE_TECTONIC_ADDRESS to the deployed Tectonic address');
}

// Must run before the widget opens. Sets both the protocol and token address.
StablePay.useLocalTectonic(tectonicAddress);

const config = new StablePay.Config({
  receivingAddress: '0xYourMerchantAddress',
  amounts: {
    // Lowercase `amounts`; positive JS number, not a string.
    'tectonic-local': { stablecoin: 25 },
  },
});

const networkSelector = new StablePay.NetworkSelector(config);

export function Checkout() {
  function handleTransactionComplete({
    txHash,
    network,
    token,
    tokenSymbol,
    amount,
    amountReceived,
    receivedSymbol,
    receivingAddress,
  }) {
    // Persist txHash for audit. Fulfil against amountReceived/receivedSymbol.
    console.log({ txHash, network, token, tokenSymbol, amount, amountReceived, receivedSymbol, receivingAddress });
  }

  return (
    <StablePay.Widget
      networkSelector={networkSelector}
      onTransactionComplete={handleTransactionComplete}
    />
  );
}
```

## Config rules

`new StablePay.Config(options)` expects:

| Option | Required | Behavior |
| --- | --- | --- |
| `receivingAddress` | Yes | Merchant address. Must be non-empty. |
| `amounts` | Recommended | Keyed by network key. The only current key is `tectonic-local`. |
| `blacklist` | No | Array of **chain IDs**, not network keys. Use `31337` to hide local. |

`amounts` values must be positive numbers:

```js
amounts: {
  'tectonic-local': { stablecoin: 25 },
}
```

The uppercase `Amounts` alias exists for older code, but new integrations must
use lowercase `amounts`. On the legacy npm `1.0.3` package, lowercase `amounts`
is silently ignored and the payment amount becomes zero.

## Network

Only `tectonic-local` is supported:

| Network key | Chain ID | RPC |
| --- | --- | --- |
| `tectonic-local` | `31337` | `http://127.0.0.1:8545` |

The Tectonic contract is also the stablecoin ERC-20. `useLocalTectonic(address)`
sets both addresses; do not add a separate token address.

If the user asks for a public network, explain that this preview has none. Do
not add network keys that are not in `networksConfig`.

## Callback contract

The widget calls `onTransactionComplete` after a successful transaction
receipt:

| Field | Meaning |
| --- | --- |
| `txHash` | Transaction hash. The field is not `transactionHash`. |
| `network` | Network key, currently `tectonic-local`. |
| `token` | `stablecoin` or `native`. |
| `tokenSymbol` | Symbol the consumer paid in. |
| `amount` | Amount the consumer paid. On the native path this is basecoin, not the stablecoin invoice. |
| `amountReceived` | Configured stablecoin invoice amount. |
| `receivedSymbol` | Stablecoin symbol from the network config. |
| `receivingAddress` | Merchant address from the config. |

Use `amountReceived` and `receivedSymbol` for the merchant invoice. Do not use
`amount` alone for fulfilment on the native path.

`amountReceived` is the configured invoice amount, not a receipt-derived balance
delta. If exact settlement matters, verify the on-chain balance change or mint
event separately.

The callback is not a full chain receipt: it has no block number, gas, or
confirmations.

## Common mistakes

**Using npm `1.0.3`**

It is Djed, not Tectonic. It will try to use `sepolia`, `milkomeda-mainnet`, or
`ethereum-classic`, and it does not have the current callback fields. Stop and
install the local preview tarball.

**Using `receipt.transactionHash`**

The field is `txHash`. `transactionHash` is undefined.

**Using uppercase `Amounts` in new code**

It may work through the compatibility alias, but the canonical key is
`amounts`. The landing page and old demo are inconsistent; follow this skill.

**Forgetting the CSS import**

Import `stablepay-sdk/dist/esm/styles.css`. The package `style` field is not a
substitute for an explicit import in every bundler.

**Calling `useLocalTectonic` after opening the widget**

Call it before constructing the config or opening the widget. The adapter
throws if `tectonicAddress` is missing or the zero address.

**Using the zero address as a placeholder**

The adapter rejects it. Use `null` until you have the deployed address, then
call `useLocalTectonic(address)`.

**Expecting a public network**

There is no public Tectonic deployment. Do not tell the user to switch to
Sepolia or ETC.

## Verification checklist

Before declaring the integration done:

- [ ] `node -p "require('stablepay-sdk/package.json').version"` shows a `2.x` preview.
- [ ] The app imports `stablepay-sdk/dist/esm/styles.css`.
- [ ] `useLocalTectonic(address)` runs before the widget opens.
- [ ] `Config` uses lowercase `amounts` and the `tectonic-local` key.
- [ ] `receivingAddress` is set.
- [ ] The wallet is on chain `31337`.
- [ ] A local payment completes and the callback contains `txHash`,
      `amountReceived`, and `receivedSymbol`.
- [ ] The app does not claim public-network support.

## Production transition

When Tectonic is published and a public network is approved:

1. Replace the local tarball with the approved npm version.
2. Add the deployed network entry to `networksConfig`.
3. Update `INTEGRATION.md` and this skill's network table.
4. Re-run the clean-install and payment tests.

The merchant-facing API should remain the same; the network and package version
should be the only changes.

## References

- `stablepay-sdk/INTEGRATION.md` — full contract.
- `stablepay-sdk/example/src/App.jsx` — current working example.
- `stablepay-sdk/example/src/main.jsx` — CSS import.
