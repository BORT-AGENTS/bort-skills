# Sign in with the Binance Agentic Wallet

BORT has no account of its own. The user signs in to their Binance Agentic Wallet with `baw`; every read
below is public and every write is signed by that wallet. The source of truth for "am I connected" is
`baw wallet status --json`, never what the Binance App screen shows.

Sign-in needs `baw` 1.13.0 or newer. The pairing code is shown in the Binance App after the user confirms,
never by the CLI.

## Flow

1. `baw auth signin --json`. Open `urlForWeb` exactly as returned (never edit or rebuild it) and also show it
   as a link the user can open by hand. Keep the `qrCodeId`. If it answers `status: ALREADY_CONNECTED`, skip
   to step 5.
2. `baw auth verify --qrCodeId <qrCodeId> --json`, with no `--code`. This blocks until the user confirms the
   sign-in in the Binance App, then answers `status: PAIRING_REQUIRED` with `attemptsLeft`. Keep it running
   until it answers; do not background it or ask for a code before `PAIRING_REQUIRED`.
3. Ask the user to type the 6-character pairing code the Binance App now shows. Never guess, generate or
   reuse a code.
4. `baw auth verify --qrCodeId <qrCodeId> --code <code> --json`. Sign-in is complete only when this answers
   `status: SUCCESS`. On `PAIRING_CODE_INVALID`, show `attemptsLeft` and ask for the code again with the same
   `qrCodeId`; do not start a new sign-in.
5. `baw wallet status --json`. Proceed only on `CONNECTED`. On `CREATING`, wait a moment and check again.
6. `baw wallet address --json`. Keep the `binanceChainId: "56"` address as `<wallet>`; show it to the user in
   full once.

## When sign-in stops

These end the sign-in. Do not retry `verify` with the same `qrCodeId`; start again from step 1 when the
user wants to:

| Answer | Meaning |
|---|---|
| `LOGIN_EXPIRED` | More than five minutes passed: start again |
| `LOGIN_REJECTED` | Refused by Binance's security check: tell the user to sign in only from a Binance page their own agent opened; do not retry by yourself |
| `LOGIN_CANCELLED` | The user cancelled in the Binance App: start again only if they ask |
| `PAIRING_LOCKED` | A wrong code three times: start again |
| `NO_PENDING_LOGIN` | No sign-in is waiting for this `qrCodeId`: start again |

- `LOGIN_WAITING_CONFIRM` is not an error: run step 2 again and wait for `PAIRING_REQUIRED`.
- `CLI_VERSION_UNSUPPORTED` (10001006) or `PAIRING_NOT_AVAILABLE` (10001008): `baw` is too old. Ask the
  user to update it (`npm install -g @binance/agentic-wallet`), then sign in again. Updating this skill
  alone does not fix it.
- `APP_VERSION_UNSUPPORTED` (10001007): the Binance App is too old. Ask the user to update it.
- The App says "signed in" but `wallet status` is still `UNCONNECTED`, or step 4 was interrupted: start again
  from step 1. Trust `wallet status`, not the App screen.

## `baw auth signin`

```bash
baw auth signin --json
```

Response:

```json
{ "success": true, "data": { "urlForWeb": "https://web3.binance.com/en/agent-login?...", "qrCodeId": "P-a191884d-...", "expireAt": "1772767626000" } }
```

## `baw auth verify`

```bash
baw auth verify --qrCodeId <qrCodeId> --json
baw auth verify --qrCodeId <qrCodeId> --code <code> --json
```

Without `--code` it waits for the App and answers `status: PAIRING_REQUIRED`. With `--code` it answers
`{ "success": true, "data": { "status": "SUCCESS" } }` once the wallet is ready.

## `baw wallet status`

```bash
baw wallet status --json
```

| `data.status` | Meaning |
|---|---|
| `UNCONNECTED` | Not signed in: run the flow above |
| `CREATING` | Signed in, wallet still being set up: wait |
| `CONNECTED` | Ready |

## `baw wallet address`

```bash
baw wallet address --json
```

Response: `data.addresses[]` with one entry per chain. Use the entry whose `binanceChainId` is `"56"`.
