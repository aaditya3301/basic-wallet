# HD Wallet

A browser-based educational wallet prototype for Solana and Ethereum. It creates addresses from a shared mnemonic and can display balances via configured JSON-RPC endpoints.

## Stack

Next.js, React, TypeScript, bip39, ed25519-hd-key, ethers and Solana Web3.js.

## Local development

```sh
npm ci
npm run dev
```

For balance lookups, configure `NEXT_PUBLIC_ETH_RPC_URL` and `NEXT_PUBLIC_SOL_RPC_URL` in `.env.local`. These variables are visible in browser code: use only public or appropriately restricted RPC endpoints, never private service credentials. Existing embedded provider credentials should be revoked if still active. If an endpoint is not configured or a lookup fails, the app reports that rather than assuming a zero balance.

**Prototype only:** do not enter a real wallet recovery phrase or use this application to custody funds. The existing derivation scheme has not been verified for compatibility with standard wallet recovery. This review does not change address derivation or execute any transactions.
