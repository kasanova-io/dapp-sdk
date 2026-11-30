# Kasanova dApp SDK

TypeScript types, detection helpers, and examples for integrating **Kasanova** as a wallet provider in your Kaspa dApp.

Kasanova's dApp browser exposes account and Kaspa L1 methods through `window.kasware`. Trestly KCC-20 transactions use `window.kasanova.signPskt` through the SDK adapter below.

This SDK gives you:
- Full TypeScript types for the wallet provider API
- Detection and connection helpers
- Working examples (vanilla JS + React)

## Quick Start

### Install

```bash
npm install @kasanovaio/dapp-sdk
```

### Detect & Connect (TypeScript)

```ts
import { waitForKasware } from '@kasanovaio/dapp-sdk';

async function connect() {
  try {
    const kasware = await waitForKasware();
    const accounts = await kasware.requestAccounts(); // Shows approval UI
    console.log('Connected:', accounts[0]);

    const balance = await kasware.getBalance();
    console.log('Balance:', balance.confirmed / 1e8, 'KAS');
  } catch (err) {
    console.error('Wallet connection failed:', err);
  }
}
```

### Detect & Connect (Plain JavaScript)

No build step needed — just check `window.kasware`:

```html
<script>
  function onReady() {
    window.kasware.requestAccounts().then(accounts => {
      console.log('Connected:', accounts[0]);
    });
  }

  if (window.kasware) {
    onReady();
  } else {
    // Kasanova fires both events — listen for either
    window.addEventListener('kasware#initialized', onReady, { once: true });
    window.addEventListener('kasanova:ready', onReady, { once: true });
  }
</script>
```

### Integrate Trestly kUSDT

Add **Kasanova** to the wallet picker. Call `connectTrestlyWallet` from the Connect button in Kasanova’s dApp browser. Use the returned address and public key in your builder. Both Trestly networks use the same adapter.

```ts
import {
  getKasanova, waitForKasware, signTrestlyPskt,
  type TrestlySigningRequest,
} from '@kasanovaio/dapp-sdk';

export async function connectTrestlyWallet(network: TrestlySigningRequest['network']) {
  await waitForKasware();
  const wallet = getKasanova();
  if (!wallet?.signPskt) throw new Error('Open Trestly in a Kasanova wallet with KCC-20 support.');
  const [address] = await wallet.kasware.requestAccounts();
  if (!address) throw new Error('Wallet connection was declined.');
  const publicKey = await wallet.kasware.getPublicKey();

  return {
    address, publicKey,
    sign(
      txJsonString: string,
      walletInputIndexes: readonly number[],
      built: { value: { outputs: TrestlySigningRequest['outputs'] } },
      positionInputs: TrestlySigningRequest['positionInputs'] = [],
    ) {
      return signTrestlyPskt({
        network, address, txJsonString, signInputs: walletInputIndexes,
        outputs: built.value.outputs, positionInputs,
      });
    },
  };
}
```

In the external signer, keep the final builder result alongside its transaction ID. If you build with a placeholder key, pass the result **after** replacing the owner and recomputing the scripts and transaction ID. Pass the same SafeJSON string and signing indexes used by Trestly’s existing external signer. Each token, pool and position output needs its builder state. For every LP position spent, also pass its original state and input index as `{index, state}`.

Register Kasanova in the same direct-signature branch as KasWare so covenant inputs reach the witness assembler. Parse the returned SafeJSON and pass each selected input’s `signatureScript` to Trestly’s existing witness assembler. The returned script contains the signature push with SIGHASH_ALL. The assembler inserts it into the appropriate funding or covenant input and submits the finished transaction.

Build against confirmed inputs. If the pool tip is still in the mempool, wait for confirmation, fetch its updated UTXO data, and rebuild before requesting another signature.

Use Trestly's ordered SafeJSON inputs with their full UTXO entries and v1 compute budgets. The wallet checks the live outpoints, token and pool deployment, output states, wallet-owned signing inputs and the redemption payout where applicable. It returns the same transaction with signature scripts on the selected inputs. The site submits through its own Kaspa node. If the user dismisses review, the promise rejects. Raw KCOM PSKT hex uses the separate `signPsbt` method below.

Use [Trestly mainnet](https://trestly.io) with a mainnet wallet and [Trestly testnet](https://testnet.trestly.io) with a TN10 wallet. The DEV catalog also recognizes the requested `https://tn10.trestly.io` origin. Each origin requires its own connection approval. Use `typeof window.kasanova?.signPskt === 'function'` for Kasanova KCC-20 capability detection.

## How It Works

When a user opens your dApp inside Kasanova's built-in browser, the app injects JavaScript providers into the page before your code runs:

```
┌───────────────────────────────────────────────┐
│              Kasanova Mobile App               │
│  ┌─────────────────────────────────────────┐  │
│  │         In-App WebView (your dApp)      │  │
│  │                                         │  │
│  │   window.kasware  ← KasWare API        │  │
│  │                                         │  │
│  │   Your dApp code calls these providers  │  │
│  │   ↓                                     │  │
│  │   Kasanova shows approval UI            │  │
│  │   ↓                                     │  │
│  │   User swipes to confirm                │  │
│  │   ↓                                     │  │
│  │   Wallet returns the result             │  │
│  └─────────────────────────────────────────┘  │
└───────────────────────────────────────────────┘
```

**Sensitive operations** (connect, send, sign) show a native approval sheet that the user must confirm. Read-only operations (getBalance, getNetwork) resolve immediately.

## API Reference (window.kasware)

The KasWare-compatible provider for Kaspa L1 operations.

### Account Methods

#### `requestAccounts()`
Request wallet connection. Shows an approval UI to the user.

```ts
const accounts: string[] = await window.kasware.requestAccounts();
// accounts[0] = "kaspa:qr..."
```

- First call for an origin shows the connection approval sheet
- Subsequent calls return the cached address (until the user revokes)
- Throws if the user rejects

#### `getAccounts()`
Get connected accounts without triggering approval.

```ts
const accounts: string[] = await window.kasware.getAccounts();
// Returns [] if not connected
```

#### `getPublicKey()`
Get the connected account's X-only public key (hex).

```ts
const pubkey: string = await window.kasware.getPublicKey();
// "a1b2c3..." (64-character hex string)
```

#### `getBalance()`
Get the connected account's balance.

```ts
const balance = await window.kasware.getBalance();
// { total: 1234500000, confirmed: 1234500000, unconfirmed: 0 }

const kas = balance.confirmed / 100_000_000; // Convert sompi to KAS
```

> **Note:** 1 KAS = 100,000,000 sompi

### Network Methods

#### `getNetwork()`
Get the current Kaspa network.

```ts
const network: string = await window.kasware.getNetwork();
// "kaspa_mainnet" | "kaspa_testnet"
```

| Network String   | Environment |
|-----------------|-------------|
| `kaspa_mainnet` | Mainnet     |
| `kaspa_testnet` | Testnet 10  |

#### `switchNetwork(network)` *(not yet implemented)*

> Will throw an error. Network is determined by the user's Kasanova settings.

```ts
await window.kasware.switchNetwork('kaspa_testnet');
```

### Transaction Methods

#### `sendKaspa(toAddress, sompi, options?)`
Send KAS. Shows approval UI with amount, recipient, and fee breakdown.

```ts
const txid: string = await window.kasware.sendKaspa(
  'kaspa:qr...recipient',
  500_000_000, // 5 KAS in sompi
  { feeRate: undefined } // optional fee override
);
console.log('Transaction:', txid);
```

- Amount is in **sompi** (multiply KAS by 100,000,000)
- Fee is calculated automatically
- User sees the full breakdown before confirming
- Returns the transaction ID on success

#### `signPsbt(psbtHex, options?)`

Pass a hex-encoded KCOM JSON PSKT. Use `inputIndex` or `inputIndexes` to select inputs. Omitting both asks the wallet to sign every input. The wallet rejects unsupported signing options before opening review.

```ts
const signed = await window.kasware.signPsbt(psbtHex, {
  sigHashType: 1,
  inputIndexes: [0],
});
```

#### `signPsbts(psbtHexs, options?)`

Pass up to 20 KCOM PSKTs and a single set of signing options for the batch.

```ts
const signed = await window.kasware.signPsbts([firstPsbtHex, secondPsbtHex], {
  sigHashType: 1,
});
```

#### `pushTx(rawTx)` *(not yet implemented)*

Broadcast a raw transaction.

> Will throw an error in the current version.

```ts
const txid: string = await window.kasware.pushTx(rawTransactionHex);
```

#### `pushPsbt(psbtHex)` *(not yet implemented)*

Finalize and broadcast a signed PSKT.

> Will throw an error in the current version.

```ts
const txid: string = await window.kasware.pushPsbt(signedPsbtHex);
```

### Message Signing

#### `signMessage(message, type?)`
Sign a text message. Shows approval UI with the message content.

```ts
// Schnorr signature (default)
const sig: string = await window.kasware.signMessage('Hello dApp!');

// ECDSA signature
const sigEcdsa: string = await window.kasware.signMessage('Hello dApp!', 'ecdsa');
```

- Default signature type is `'schnorr'` (Kaspa native)
- `'ecdsa'` is available for compatibility

### Utility

#### `getVersion()`
Get the wallet version.

```ts
const version: string = await window.kasware.getVersion();
// "1.2.3"
```

### Events

Subscribe to wallet state changes:

```ts
// Account changed (user switched wallet)
window.kasware.on('accountsChanged', (accounts: string[]) => {
  console.log('Active account:', accounts[0]);
});

// Network changed
window.kasware.on('networkChanged', (network: string) => {
  console.log('Network:', network);
});

// Wallet disconnected
window.kasware.on('disconnect', () => {
  console.log('Wallet disconnected');
});

// Wallet locked (session expired)
window.kasware.on('lock', () => {
  console.log('Wallet locked — user needs to re-authenticate');
});

// Wallet unlocked (biometric passed)
window.kasware.on('unlock', () => {
  console.log('Wallet unlocked');
});
```

| Event              | Data       | Description                     |
|--------------------|------------|---------------------------------|
| `connect`          | `{}`       | Provider ready                  |
| `disconnect`       | —          | Connection lost                 |
| `accountsChanged`  | `string[]` | Active account changed          |
| `networkChanged`   | `string`   | Network switched                |
| `lock`             | —          | Wallet locked (session expired) |
| `unlock`           | —          | Wallet unlocked                 |

Unsubscribe:

```ts
const handler = (accounts) => { /* ... */ };
window.kasware.on('accountsChanged', handler);
window.kasware.removeListener('accountsChanged', handler);
```

## Provider Detection Pattern

Here's the recommended pattern for supporting multiple wallets:

```ts
async function connectWallet() {
  // Option 1: Running inside Kasanova
  if (window.kasanova) {
    const accounts = await window.kasanova.kasware.requestAccounts();
    return { provider: 'kasanova', address: accounts[0] };
  }

  // Option 2: KasWare-compatible provider (works with both Kasanova and KasWare)
  if (window.kasware) {
    const accounts = await window.kasware.requestAccounts();
    return { provider: 'kasware', address: accounts[0] };
  }

  // Option 3: No wallet found
  throw new Error('No Kaspa wallet detected. Please install Kasanova or KasWare.');
}
```

## Examples

### Vanilla JavaScript
See [`examples/vanilla/index.html`](./examples/vanilla/index.html) — a self-contained HTML page with connect, send, and sign flows. Open it inside Kasanova's dApp browser.

### React
See [`examples/react/KasanovaWallet.tsx`](./examples/react/KasanovaWallet.tsx) — a `useKasanova()` hook and example component. Drop it into any React app.

## Opening Your dApp from a Deeplink

Your dApp can include a button or link that opens it directly inside Kasanova's dApp browser. This is how The Lucky Chamber's "Open in Kasanova" button works.

### Deeplink Format

The raw scheme for opening a dApp in Kasanova:

```
kasanova://open-dapp?url=https://yourdapp.com
```

Short form:
```
ksnv://open-dapp?url=https://yourdapp.com
```

### Using Airbridge (Recommended)

In production, use Kasanova's Airbridge link (`go.kasanova.app`) instead of the raw scheme. This gives you:
- **Install fallback** — redirects to App Store / Play Store if Kasanova isn't installed
- **Deferred deep linking** — the dApp opens automatically after install
- **Attribution tracking** — know where your users come from

```html
<!-- Recommended: Airbridge link with deferred deep link -->
<a href="https://go.kasanova.app?deeplink_url=kasanova%3A%2F%2Fopen-dapp%3Furl%3Dhttps%3A%2F%2Fyourdapp.com">
  Open in Kasanova
</a>
```

With JavaScript:

```js
function openInKasanova() {
  const dappUrl = 'https://yourdapp.com';
  const deeplink = `kasanova://open-dapp?url=${encodeURIComponent(dappUrl)}`;
  const airbridgeUrl = `https://go.kasanova.app?deeplink_url=${encodeURIComponent(deeplink)}`;

  window.location.href = airbridgeUrl;
}
```

> Contact the Kasanova team to get a dedicated Airbridge tracking URL for your dApp (with `sub_id` for attribution).

### Raw Scheme (Development Only)

For local testing, you can use the raw scheme directly:

```js
// Only for development — no install fallback
window.location.href = 'kasanova://open-dapp?url=http://localhost:4200';
```

### How It Works

1. User taps the Airbridge link on their phone
2. If Kasanova is installed, it opens directly
3. If not installed, user is sent to App Store / Play Store (then deep link fires after install)
4. If the wallet is locked, biometric authentication is triggered
5. Kasanova validates the URL against its backend-configured dApp allowlist
6. The dApp browser opens at your URL with `window.kasware` injected

### Requirements

- Your dApp URL must be **registered in Kasanova's backend dApp list** for the deeplink to work (security measure — unregistered URLs are silently rejected)
- URL must use **HTTPS** (except `localhost` for local development)
- URL matching is by **origin** (scheme + host + port), case-insensitive

## Getting Listed in Kasanova

Kasanova's dApp browser has a discovery screen with curated dApps. To get your dApp listed:

1. Integrate the supported `window.kasware` methods using this guide and test your
   connection and signing flows inside Kasanova. The SDK is optional if your site
   already implements those methods; read-only projects do not need wallet access.
2. Serve the site over public HTTPS. Use your mainnet URL in the listing and a
   separate `dev_url` for a TN10 deployment. Ask maintainers to enable the DEV
   origin before testing; installing the SDK does not grant provider access.
3. Follow the [public submission guide](https://github.com/kasanova-io/kasanova-ecosystem-dapps#add-your-dapp):
   fork the registry, add your JSON listing, generate the catalog and open a PR
   targeting `dev`. Include wallet-connection/signing test steps and results.

Browse the [live directory](https://kasanova.app/dapps) and the
[integration checklist](https://github.com/kasanova-io/kasanova-ecosystem-dapps#test-before-publishing).
For integration help, use [SDK issues](https://github.com/kasanova-io/dapp-sdk/issues),
[Discord](https://discord.gg/23K5zZ2rbZ) or [Telegram](https://t.me/KasanovaWallet).

Listed dApps appear in the discovery grid with:
- Icon, name, and description
- Category badge (games, marketplace, defi, social, etc.)

The wallet enables the provider for origins in its environment-specific dApp catalog.

## Sompi Conversion Reference

| KAS       | Sompi           |
|-----------|-----------------|
| 0.001 KAS | 100,000         |
| 0.01 KAS  | 1,000,000       |
| 0.1 KAS   | 10,000,000      |
| 1 KAS     | 100,000,000     |
| 10 KAS    | 1,000,000,000   |
| 100 KAS   | 10,000,000,000  |

```ts
// KAS to sompi
const sompi = Math.round(kasAmount * 100_000_000);

// Sompi to KAS
const kas = sompi / 100_000_000;
```

## Security Notes

- **The provider API does not expose private keys to your site.** Kasanova handles key custody and signing.
- **Every sensitive operation requires user confirmation.** Your dApp cannot silently send transactions or sign messages.
- **Origin-based permissions.** Users grant access per-origin and can revoke at any time from Settings.
- **HTTPS required.** Kasanova rejects HTTP URLs (except `localhost` during development).

## KasWare Compatibility

Kasanova implements the same `window.kasware` API as the KasWare browser extension. This means:

- Existing KasWare integrations can reuse the supported Kaspa L1 methods.
- Check the API reference for unsupported methods and detect optional capabilities
  before using them. Kasanova-specific methods such as `signPskt` require Kasanova.

KasWare uses browser extension messaging; Kasanova uses an in-app WebView bridge.
Handle approval rejection, missing providers and unsupported methods in your UI.

## License

MIT
