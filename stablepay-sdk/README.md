# StablePay SDK

A React checkout widget for accepting Tectonic stablecoin payments.

> **Status: local Tectonic preview.** There is no public Tectonic deployment yet.
> npm `stablepay-sdk@1.0.3` is the legacy Djed build and does not match this
> repository. Use the local preview build until a new Tectonic package is
> published.

## Requirements

- React 18 or React 19
- An injected EIP-1193 wallet such as MetaMask
- A local Tectonic deployment on chain `31337`

## Build the preview package

From this directory:

```bash
npm install
npm run build
npm pack
```

Install the resulting tarball in the merchant app:

```bash
npm install /absolute/path/to/stablepay-sdk-2.0.0-preview.1.tgz
```

Do not run a bare `npm install stablepay-sdk`; npm currently resolves that to the
legacy Djed `1.0.3` package.

## Quick start

```jsx
import StablePay from 'stablepay-sdk';
import 'stablepay-sdk/dist/esm/styles.css';

const tectonicAddress = import.meta.env.VITE_TECTONIC_ADDRESS;
if (!tectonicAddress) {
  throw new Error('Set VITE_TECTONIC_ADDRESS to the deployed Tectonic address');
}

StablePay.useLocalTectonic(tectonicAddress);

const config = new StablePay.Config({
  receivingAddress: '0xYourMerchantAddress',
  amounts: {
    'tectonic-local': { stablecoin: 25 },
  },
});

const networkSelector = new StablePay.NetworkSelector(config);

export function Checkout() {
  return (
    <StablePay.Widget
      networkSelector={networkSelector}
      onTransactionComplete={({ txHash, amountReceived, receivedSymbol }) => {
        // Persist txHash; fulfil against amountReceived/receivedSymbol.
      }}
    />
  );
}
```

`useLocalTectonic` sets both the protocol address and the stablecoin token
address because the Tectonic contract is itself the stablecoin ERC-20.

## Supported network

Only `tectonic-local` (chain ID `31337`, RPC `http://127.0.0.1:8545`) is
configured. There are no public Tectonic networks in this preview.

## Callback

The callback fires after a successful receipt and receives:

`txHash`, `network`, `token`, `tokenSymbol`, `amount`, `amountReceived`,
`receivedSymbol`, and `receivingAddress`.

Use `amountReceived`/`receivedSymbol` for the merchant invoice. On the native
path, `amount` is the basecoin the consumer paid, not the stablecoin invoice.

See [INTEGRATION.md](./INTEGRATION.md) for the full contract, network details,
and troubleshooting.
