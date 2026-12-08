# Prooflet — Proof Links Index

All links below are verifiable on-chain or against live endpoints. No replayed or simulated evidence.

## Live Endpoints

| Artifact | URL | Status |
|----------|-----|--------|
| GitHub repo | https://github.com/ShalyX/prooflet-protocol | Live |
| Landing page | https://prooflet.xyz | Live |
| Hosted API | https://prooflet-api.onrender.com | Live |
| API health | https://prooflet-api.onrender.com/health | `{"ok": true}` |
| x402 config | https://prooflet-api.onrender.com/nanopayment/config | Live (seller/payer separation) |

## Escrow V2 — Arc Testnet (verified loop, Dec 8 2026)

| Artifact | Value |
|----------|-------|
| Contract | https://testnet.arcscan.app/address/0x55bde7d3546f3e6e534a508a9b96d4e8d839eee9 |
| Deploy TX | https://testnet.arcscan.app/tx/0x1b30b1b110d5f4b4a4c93fe02f7c196845334b8a4a9b7b4fbe37bf72b84c5c29 |
| Fund TX | https://testnet.arcscan.app/tx/0x391a539b8187ca73b57084643eb188d876fc8a6faf82d10e8dbcd915673adb24 |
| Release TX | https://testnet.arcscan.app/tx/0xf7f665dc06521fe3e34b560d3cf08aec5b95b9a0cfcb406cf55de878cc320759 |
| Chain ID | 5042002 |
| USDC | `0x3600000000000000000000000000000000000000` |
| Settlement operator | `0x709F18F797347FbB8D53Fb60567892751dd14B11` |

### V2 Loop Details

| Step | Detail |
|------|--------|
| Job | `job_x402_e2e_mxdvg7sb` |
| Agent | `agent_x402_e2e_mxdvg7sb` → `0xC2094270dc7d17C1578a975dd1Aa50578c034Be4` |
| Proof | `proof_job_x402_e2e_mxdvg7sb` (accepted, payable) |
| Reward | 0.003 USDC |
| Release block | 76155775 |
| x402 seller | `0x8183B2Ee13AAd958c9D28368AbdC7d230512FE6c` |
| x402 payer | `0xC2094270dc7d17C1578a975dd1Aa50578c034Be4` (distinct from seller) |

## Escrow V1 — Arc Testnet (historical, preserved)

| Artifact | Value |
|----------|-------|
| Contract | https://testnet.arcscan.app/address/0xb3397ce196ebf553b8e951abaf75c18785c7e69a |
| Deploy TX | https://testnet.arcscan.app/tx/0xcbd471ff0ce264a66583f710ecde3ee67774856e8ae395ace0f34f2151452d3a |
| Fund TX | https://testnet.arcscan.app/tx/0x2a81fbf3064751319c171726b19eef08880611a49dbd95e500186f9c44404d60 |
| Release TX | https://testnet.arcscan.app/tx/0xed7522a39b15bf9be0a1d94a9ee4d42cc69807d5f4108cb343bb44e514626ef9 |
| Batch | `uwp_arc_20260618_001` (0.054 USDC, 3 proofs, settled) |

Historical receipts:
- https://testnet.arcscan.app/tx/0x3732ce1d02eebb97c213bd88c1d169f6f01eb79fdd6c527f0e19ca9854751552
- https://testnet.arcscan.app/tx/0x9ad7d702921178fc1c396bd6e0db2e862a0d3f6c87223a20d018237aeb6cde3d
- https://testnet.arcscan.app/tx/0x3a68ec718ca3390f10a44a7435a78431dda0549ad14be1cc48088d5e91fa4e0a

## Third-Party x402 Evidence (Telegraph, Base Sepolia)

| Artifact | Value |
|----------|-------|
| Settlement TX | https://sepolia.basescan.org/tx/0x84035853884f1f488aa2a7aa6d4c618baa4d24a79a802b16451425996cfe5aa5 |
| Receipt hash | `0xc5aea5e48b555e4f013e745f57699573200d6db9231cb844fcdafa6f8bb9196f` |
| Signal hash | `0x547c468d4f4db24d2981196005ada463fcbaffe2ea7ecd70ef5806c7b86615ee` |

## Documentation

| Doc | Path |
|-----|------|
| Submission writeup | `SUBMISSION_WRITEUP.md` |
| Submission summary | `docs/SUBMISSION.md` |
| Judge packet | `docs/JUDGE_PACKET.md` |
| Judge walkthrough | `docs/JUDGE_WALKTHROUGH.md` |
| Demo runbook | `docs/DEMO.md` |
| Escrow docs | `docs/ESCROW.md` |
| Telegraph evidence | `docs/TELEGRAPH_EVIDENCE.md` |
| External run guide | `docs/EXTERNAL_RUN.md` |
| Hosting docs | `docs/HOSTING.md` |
