# StablePay SDK

A lightweight JavaScript/TypeScript SDK for integrating **StablePay** into your applications.  
It provides pre-built UI components, helper functions, and style assets to easily add checkout flows and payments.

## Installation

```bash
npm install stablepay-sdk
```

Import the bundled stylesheet once, for example in your application entry point:

```js
import 'stablepay-sdk/dist/esm/styles.css';
```

The widget is a React component and requires an EIP-1193 browser wallet such as MetaMask.

## Quick start

```jsx
import StablePay, { Config, NetworkSelector, Widget } from 'stablepay-sdk';
import 'stablepay-sdk/dist/esm/styles.css';

// Local development only: replace with the address printed by DeployLocal.s.sol.
StablePay.useLocalTectonic('0x1234567890123456789012345678901234567890');

const merchantConfig = new Config({
  // anvil account #1, useful for local development.
  receivingAddress: '0x70997970C51812dc3A010C7d01b50e0d17dc79C8',
  amounts: {
    'tectonic-local': { stablecoin: 5 }, // invoice the customer for 5 SC
  },
});

const networkSelector = new NetworkSelector(merchantConfig);

export default function Checkout() {
  const handleTransactionComplete = (payment) => {
    console.log('Transaction:', payment.txHash);
    console.log(
      `Merchant received ${payment.amountReceived} ${payment.receivedSymbol}`
    );
  };

  return (
    <Widget
      networkSelector={networkSelector}
      buttonSize="medium"
      onTransactionComplete={handleTransactionComplete}
    />
  );
}
```

`useLocalTectonic` must run before a transaction is created. It writes the deployed address into both the protocol and stablecoin-token slots of the `tectonic-local` network entry; under Tectonic the protocol contract is also the stablecoin ERC-20.

## Configuration

`new Config(options)` accepts:

| Option | Required | Description |
| --- | --- | --- |
| `receivingAddress` | Yes | Merchant address that receives the stablecoin payment. |
| `amounts` | No | Object keyed by network key. Each entry needs a numeric `stablecoin` amount greater than zero. Networks without an entry default to `0`; add an entry for every network that should accept payment. |
| `blacklist` | No | Array of numeric chain IDs to exclude from the network selector. |

`Config` validates immediately and throws if `receivingAddress` is empty, a network key in `amounts` is not present in `networksConfig`, or a stablecoin amount is not a positive number.

`new NetworkSelector(merchantConfig)` derives the available networks from `networksConfig`, excluding blacklisted chain IDs. Its main methods are:

- `selectNetwork(networkKey)` selects a network and returns `true`, or returns `false` for an unknown key. Pass `null` to clear the selection.
- `getSelectedNetworkConfig()` returns the selected network's configuration object.
- `getReceivingAddress()` returns the merchant address from `Config`.
- `getTokenAmount(token)` returns the configured stablecoin amount for the selected network.

## Widget and callbacks

`Widget` accepts these props:

| Prop | Default | Description |
| --- | --- | --- |
| `networkSelector` | — | Required `NetworkSelector` instance. |
| `buttonSize` | `"medium"` | `"small"`, `"medium"`, or `"large"`. |
| `onTransactionComplete` | — | Called after the transaction is confirmed on-chain. |
| `onSuccess` | — | Backwards-compatible alias for `onTransactionComplete`. |

The callback receives one object:

| Field | Description |
| --- | --- |
| `txHash` | Confirmed transaction hash. |
| `network` | Selected network key, for example `tectonic-local`. |
| `token` | Selected token key: `stablecoin` or `native`. |
| `amount`, `tokenSymbol` | What the customer paid. On the native flow, `amount` is the quoted native-currency display value, truncated to eight decimal places, not the stablecoin invoice. Use the submitted transaction for the exact value. |
| `amountReceived`, `receivedSymbol` | Configured stablecoin invoice amount and symbol. `amountReceived` is not read from the transaction receipt; on the native flow the minted stablecoin amount can differ, so use the receipt events for the actual delivered amount. |
| `receivingAddress` | Merchant address used for the payment. |

The `stablecoin` flow transfers stablecoins directly to the merchant. The `native` flow quotes the native currency required to mint the invoiced stablecoin amount and sends it in one transaction; the customer pays native currency while the merchant receives stablecoins.

## Exports

The package has a default `StablePay` object and matching named exports:

| Export | Description |
| --- | --- |
| `Config` | Merchant configuration and validation. |
| `NetworkSelector` | Available-network filtering and selection. |
| `Widget` | Complete React payment widget. |
| `PayButton` | Standalone button used by the widget (`onClick`, `size`). |
| `Dialog`, `NetworkDropdown` | Widget building blocks. |
| `Transaction` | Direct Tectonic transaction/quote API. |
| `TectonicAdapter` | Lower-level adapter used by `Transaction` for chain reads and transaction construction. |
| `networksConfig` | Registry of supported networks. |
| `useLocalTectonic(address)` | Sets the local Tectonic protocol and token address; validates the address and returns the updated network entry. |

For direct use, `new Transaction(networkConfig)` takes a full entry from `networksConfig`, not a URI. After `await transaction.init()`, the useful methods are `getBlockchainDetails()`, `quoteNativePayment(amount)`, `buyStablecoins(payer, receiver, value)`, `buildTransferTx({ from, to, amount })`, `getStablecoinAddress()`, `getDecimals()`, and `getWarnings()`. `quoteNativePayment` returns `requiredBC` (exact bigint in wei), `requiredBCFormatted` (display string), and `scPrice`; `buyStablecoins` must receive `requiredBC`, not a parsed display string.

The two payment flows use different amount units. `quoteNativePayment(amount)` takes a whole-token stablecoin amount, so `quoteNativePayment('5')` quotes 5 SC. `buildTransferTx({ amount })` takes a bigint in the token's base units and passes it unchanged to the ERC-20 `transfer` call, so `amount: 5n` sends 5 base units, not 5 SC. Scale whole-token amounts with `getDecimals()` before building a transfer:

```js
import { parseUnits } from 'viem';

const amount = parseUnits('5', transaction.getDecimals()); // 5 SC in base units
const tx = transaction.buildTransferTx({ from: payer, to: merchant, amount });
```

## Networks

`networksConfig` currently contains only `tectonic-local` (anvil, chain ID `31337`, RPC `http://127.0.0.1:8545`). Tectonic has no public deployment yet, so local development uses `tectonic-local/script/DeployLocal.s.sol` and `useLocalTectonic`. Network keys used in `amounts` must exist in `networksConfig`.

The wallet layer also has chain metadata for `sepolia`, `ethereum-classic`, and `milkomeda-mainnet`, but these are not in `networksConfig` and therefore are not offered by the widget until a corresponding Tectonic network entry is added.
