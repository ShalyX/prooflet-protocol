# Telegraph paid-request evidence

## Scope

This document records one explicitly authorized, testnet-only paid external request. It is evidence of a Telegraph x402 receipt-to-signal binding. It is **not** a Prooflet settlement, does not move Arc testnet funds, and does not claim that Prooflet currently ships a persistent Telegraph connector.

## Request and quote

- Date: December 6, 2026
- Endpoint: `https://devnode.telegraphprotocol.com/engine/v1/ask`
- Intent: `CRYPTO_PRICE_USD`
- Input: `{ "symbol": "BTC" }`
- Rail: x402 exact payment on Base Sepolia (`eip155:84532`)
- Asset: Base Sepolia USDC `0x036CbD53842c5426634e7929541eC2318f3dCF7e`
- Quoted and reported amount: `10000` µUSDC (`0.01` test USDC)

## Returned evidence

- HTTP result: `200`
- Receipt hash: `0xc5aea5e48b555e4f013e745f57699573200d6db9231cb844fcdafa6f8bb9196f`
- Signal hash: `0x547c468d4f4db24d2981196005ada463fcbaffe2ea7ecd70ef5806c7b86615ee`
- x402 settlement transaction: [`0x84035853884f1f488aa2a7aa6d4c618baa4d24a79a802b16451425996cfe5aa5`](https://sepolia.basescan.org/tx/0x84035853884f1f488aa2a7aa6d4c618baa4d24a79a802b16451425996cfe5aa5)

The Base Sepolia transaction is confirmed successful. The provider response contained the same signal hash both at the response level and in its payment record alongside the receipt hash. That equality is the receipt-to-signal binding verified here.

## Trust boundary

The cryptographic payment settlement is handled by Telegraph's x402 path and its facilitator. Prooflet did not settle this payment and does not independently attest to the provider's underlying BTC data. The evidence establishes that this paid provider response associates the named receipt with the named signal.