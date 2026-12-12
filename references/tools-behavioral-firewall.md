# Behavioral Firewall — Reference

**Tool ID:** `behavioral_firewall`
**MCP Endpoint:** `https://prediction.mcp.chainaware.ai/sse`

Runs fraud check, reputation lookup, and credit score lookup **in parallel** for a wallet
address and returns a single combined verdict (`Accept / Investigate / Reject`). Use this
when you need a fast go/no-go decision without calling multiple tools individually.

---

## Supported Networks

`ETH` · `BNB` · `TON` · `POLYGON` · `HAQQ` · `BASE` · `TRON` (SOLANA not supported)

---

## Input Schema

| Field           | Type   | Required | Description                              |
|----------------|--------|----------|------------------------------------------|
| `apiKey`        | string | ✅*       | ChainAware API key — or pass empty string when using x402Payment |
| `network`       | string | ✅        | One of: `ETH`, `BNB`, `TON`, `POLYGON`, `HAQQ`, `BASE`, `TRON` |
| `walletAddress` | string | ✅        | EVM wallet address to evaluate (hex or ENS) |
| `x402Payment`   | string | —        | base64-encoded EIP-3009 signed authorization payload; pass on retry after receiving a 402, omitting `apiKey` |

---

## Output Schema

```json
{
  "verdict": "Accept | Investigate | Reject",
  "walletAddress": "string",
  "network": "string",
  "fraud": { "...": "full predictive_fraud response" },
  "reputation": { "...": "reputation fields — null if network unsupported" },
  "creditScore": { "risk_rating": "string — null if network unsupported" }
}
```

### Verdict Logic

| Verdict       | Condition                                      |
|--------------|------------------------------------------------|
| `Reject`      | fraud probability > 80%                        |
| `Investigate` | fraud probability 50–80%                       |
| `Accept`      | fraud probability ≤ 50% or fraud data unavailable |

> **Note:** `reputation` is only populated for ETH, BNB, BASE, POLYGON, TRON.
> `creditScore` is only populated for ETH, BNB, POLYGON.
> Sub-fields are `null` if the underlying call failed.

---

## Example Agent Prompts

```
"Should I accept this wallet?"
"Quick risk check on 0xABC123... on ETH"
"Is this wallet safe to interact with?"
"Gate this wallet — accept, investigate, or reject?"
"One-call risk verdict for this address"
```

---

## Example API Call (Node.js)

```javascript
const result = await client.call("behavioral_firewall", {
  apiKey: process.env.CHAINAWARE_API_KEY,
  network: "ETH",
  walletAddress: "0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045"
});

// result.verdict → "Accept" | "Investigate" | "Reject"
```

---

## Example API Call (Python)

```python
result = client.call("behavioral_firewall", {
    "apiKey": os.environ["CHAINAWARE_API_KEY"],
    "network": "ETH",
    "walletAddress": "0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045"
})

print(result["verdict"])  # "Accept"
```

---

## Use Cases

- **DeFi onboarding gate** — single call to decide whether to onboard a wallet
- **Transaction pre-screening** — block high-risk wallets before they interact with a contract
- **KYC/AML fast lane** — route `Accept` wallets straight through; flag `Investigate` for review
- **NFT / launchpad access control** — gate participation by verdict in real time

---

## Error Codes

| Code  | Meaning                                                  |
|-------|----------------------------------------------------------|
| `403` | Invalid or missing `apiKey` (not applicable when using x402 payments) |
| `402 Payment Required` | x402 payment required — pass proof as `x402Payment` on retry |
| `400` | Malformed `network` or `walletAddress`                   |
| `500` | Temporary downstream failure — retry after a short delay |
