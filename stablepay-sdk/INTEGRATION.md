# StablePay SDK Integration Contract

Status: **local Tectonic preview**. There is no public Tectonic deployment yet.
Do not use npm `stablepay-sdk@1.0.3` for this contract; that package is the legacy Djed build.

## Contract version

| Item | Value |
| --- | --- |
| Package | `stablepay-sdk` |
| Preview version | `2.0.0-preview.1` |
| Protocol | Tectonic |
| Supported network | `tectonic-local` only (chain ID `31337`) |
| React | 18 or 19 |
| Module format | ESM and UMD |
| CSS | `stablepay-sdk/dist/esm/styles.css` |

The Tectonic contract is itself the stablecoin ERC-20. There is no separate token contract; `tectonicAddress` and the stablecoin token address are the same value.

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

Do not run a bare `npm install stablepay-sdk`. npm currently resolves that to the legacy `1.0.3` Djed package. Until a new package is published and approved, use the local tarball or a local `file:` dependency.

Check the installed version before integrating:

```bash
node -p "require('stablepay-sdk/package.json').version"
```

Expected: `2.0.0-preview.1` or another approved 2.x preview.

## Local network setup

Deploy Tectonic to a local Anvil chain with the repository's `tectonic-local` project. The deploy script prints the Tectonic address and writes it to `tectonic-local/deployments/local.json`.

The merchant app must pass that address to the SDK before creating the widget:

```js
import StablePay from 'stablepay-sdk';
import 'stablepay-sdk/dist/esm/styles.css';

const tectonicAddress = import.meta.env.VITE_TECTONIC_ADDRESS;
if (!tectonicAddress) {
  throw new Error('Set VITE_TECTONIC_ADDRESS to the deployed Tectonic address');
}

StablePay.useLocalTectonic(tectonicAddress);
```

`useLocalTectonic` sets both the protocol address and the stablecoin token address because they are the same Tectonic contract.

## Configure the checkout

```jsx
import StablePay from 'stablepay-sdk';
import 'stablepay-sdk/dist/esm/styles.css';

const config = new StablePay.Config({
  receivingAddress: '0xYourMerchantAddress',
  // Lowercase `amounts`. Amounts are positive JS numbers, not strings.
  amounts: {
    'tectonic-local': { stablecoin: 25 },
  },
});

const networkSelector = new StablePay.NetworkSelector(config);
```

`Config` behavior:

- `receivingAddress` is required.
- `amounts` is keyed by network key. The only current key is `tectonic-local`.
- `stablecoin` must be a positive number.
- `blacklist` accepts **chain IDs**, not network keys. To hide the local chain, pass `31337`.
- The uppercase `Amounts` alias exists for older code, but new integrations should use lowercase `amounts`.

## Render the widget

```jsx
<StablePay.Widget
  networkSelector={networkSelector}
  onTransactionComplete={handleTransactionComplete}
/>
```

The widget provides the pay button, network selector, token selector, wallet connection, chain switching, quote, transaction submission, and receipt wait. The callback fires only after a successful transaction receipt.

Next.js: render the widget from a client component (`"use client"`), because it uses browser wallet APIs.

## Callback contract

```js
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
  // Persist txHash for audit/reconciliation.
  // Fulfil against amountReceived/receivedSymbol, not amount alone.
}
```

| Field | Meaning |
| --- | --- |
| `txHash` | Submitted transaction hash. This is not `transactionHash`. |
| `network` | Network key, currently `tectonic-local`. |
| `token` | `stablecoin` or `native`. |
| `tokenSymbol` | Symbol the consumer paid in. |
| `amount` | Amount the consumer paid. On the native path this is basecoin, not the stablecoin invoice. |
| `amountReceived` | Configured stablecoin invoice amount. |
| `receivedSymbol` | Stablecoin symbol from the network config. |
| `receivingAddress` | Merchant address from the config. |

`amountReceived` is the invoice amount, not a receipt-derived balance delta. If exact settlement matters, verify the on-chain balance change or mint event separately.

The callback is not a full chain receipt: it has no block number, gas, or confirmations. Wait for your own confirmation policy before irreversible fulfilment if required.

## Supported networks

| Network key | Chain ID | RPC | Status |
| --- | --- | --- | --- |
| `tectonic-local` | `31337` | `http://127.0.0.1:8545` | Local development only |

There are no public Tectonic networks in this contract. Do not configure Sepolia, Ethereum Classic, or Milkomeda with this SDK. The landing page and old demo may still mention Djed-era networks; those are stale for the Tectonic implementation.

## Wallet requirements

- An injected EIP-1193 wallet, such as MetaMask.
- The wallet must be on chain `31337` for the local preview.
- The merchant's `receivingAddress` must be a valid address on that chain.
- The consumer needs local ETH for gas and, on the native path, for the payment itself.

## Production transition

The merchant-facing API should not change when Tectonic is published. To move from local preview to production:

1. Publish the Tectonic SDK and `stablepay-sdk` through the approved release process.
2. Replace the local tarball with the approved npm version.
3. Add the deployed network entry to `networksConfig`.
4. Update this contract's version and network table.
5. Re-run the clean-install and payment tests.

Until then, treat this as a local-development preview and do not promise live merchant payments.

## Troubleshooting

**`TectonicAdapter: network config has no usable tectonicAddress`**
Call `StablePay.useLocalTectonic(address)` with the deployed address before opening the widget.

**`Invalid network: ...`**
Use `tectonic-local` as the `amounts` key. Public network keys are not part of this preview.

**The widget shows a zero amount**
Use lowercase `amounts`, not `Amounts`, and make sure the network key matches `tectonic-local`.

**`No wallet found`**
Install or enable an injected wallet such as MetaMask.

**`Unsupported network`**
The wallet chain mapping only knows `tectonic-local` in this preview. Do not pass public network keys.
