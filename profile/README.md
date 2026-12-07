# Velo

**Accept USDC on Stellar.** A merchant creates an invoice, the payer scans a QR code or pays with Freighter, and the invoice is marked paid about five seconds later.

| Repo | What | Stack |
|---|---|---|
| [velo-core](https://github.com/VELOxyz/velo-core) | API, Rust reconciler, Postgres schema, `velo-pay` Soroban contract | NestJS · Rust · soroban-sdk 30 |
| [velo-dashboard](https://github.com/VELOxyz/velo-dashboard) | Merchant dashboard, hosted checkout, landing page | Next.js · Freighter · SEP-7 |
| [velo-sdk](https://github.com/VELOxyz/velo-sdk) | `@velo/pay`: create invoices, verify webhooks | TypeScript, zero deps |

**On testnet today:** the full classic flow (invoice → payment → reconciler match → signed webhook → daily settlement) and the [`velo-pay`](https://stellar.expert/explorer/testnet/contract/CDZ4HUMS3PW7CDPXB5QELHFCYJPBKBAM6ZCUJQCIRI3IYAZHOYBLKZMK) contract, which pays merchant and fee in one atomic transaction so merchant funds never pass through Velo.

**Next:** wiring the contract into checkout. [Open issues](https://github.com/search?q=org%3AVELOxyz+is%3Aissue+is%3Aopen&type=issues) are scoped for contributors, see [CONTRIBUTING](https://github.com/VELOxyz/velo-core/blob/main/CONTRIBUTING.md).
