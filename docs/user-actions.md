# User Actions --> Architecture Requirements

Trying to understand architecture requirements from actions that could be taken by bitcoin students.


| Student Action | Architecture Requirements |
|---|---|
| **On-chain basics** | |
| Create a Bitcoin wallet and generate receive addresses | basic wallet UX web app with RPC connection to the VPS  |
| Obtain sats from the faucet | Faucet UX web app connected to Bitcoin Core on the VPS |
| Send sats to another address | basic wallet UX web app  |
| Visualise resulting transactions in mempool.space | mempool instance + Electrum server installed on the VPS |
| **Existing Bitcoin Wallet** | |
| Connect external wallet (e.g. Sparrow) to Signet | connects to Bitcoin Core over RPC or Electrum server installed on the VPS |
| Learn Sparrow: create bitcoin wallet, generate addresses, get sats from faucet, send sats, view resulting transactions in mempool.space | Electrum server + mempool installed on the VPS |
| Advanced Sparrow learning: experiment with multisig transactions and inspect them in mempool.space | same |
| **Lightning** | |
| Create Lightning channels | At least 2 LND nodes running on the VPS + some existing Lightning UX like Thunderbolt installed on VPS|
| Learn to configure a phone wallet such as Zeus|Connection to VPS LND with REST and a macaroon|
| Send Lightning payments from a phone app (e.g. Zeus) | same |
| **Ark, Cashu, ...** | |
| TBD | TBD |


