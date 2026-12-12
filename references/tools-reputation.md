# Reputation Score — Reference

**Tool ID:** `reputation`
**MCP Endpoint:** `https://prediction.mcp.chainaware.ai/sse`

Returns the on-chain reputation score for a wallet or contract address. The score reflects
real-world behavioral history across DeFi protocols, lending, staking, and transaction
patterns — an independent trust signal complementary to fraud probability and credit scores.

---

## Supported Networks

`ETH` · `BNB` · `BASE` · `POLYGON` · `TRON`

---

## Input Schema

| Field           | Type   | Required | Description                              |
|----------------|--------|----------|------------------------------------------|
| `apiKey`        | string | ✅*       | ChainAware API key — or pass empty string when using x402Payment |
| `network`       | string | ✅        | One of: `ETH`, `BNB`, `BASE`, `POLYGON`, `TRON` |
| `walletAddress` | string | ✅        | Wallet or contract address to evaluate (hex or ENS) |
| `x402Payment`   | string | —        | base64-encoded EIP-3009 signed authorization payload; pass on retry after receiving a 402, omitting `apiKey` |

---

## Output Schema

```json
{
  "address": "string",
  "chain": "string",
  "reputation_score": "number",
  "reputation_tier": "string",
  "details": {}
}
```

---

## Example Agent Prompts

```
"What is the reputation score for this wallet?"
"How reputable is 0xABC123... on Ethereum?"
"Get the on-chain reputation for vitalik.eth"
"Is this address a trusted participant in DeFi?"
```

---

## Example API Call (Node.js)

```javascript
const result = await client.call("reputation", {
  apiKey: process.env.CHAINAWARE_API_KEY,
  network: "ETH",
  walletAddress: "0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045"
});

// result.reputation_score → number
// result.reputation_tier  → "string"
```

---

## Example API Call (Python)

```python
result = client.call("reputation", {
    "apiKey": os.environ["CHAINAWARE_API_KEY"],
    "network": "ETH",
    "walletAddress": "0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045"
})

print(result["reputation_score"])
print(result["reputation_tier"])
```

---

## Use Cases

- **Trust gating** — require a minimum reputation score before granting protocol access
- **Reputation-weighted voting** — DAO governance models weighted by on-chain reputation
- **DeFi personalization** — tailor rates or limits based on a user's reputation tier
- **Complementary signal** — combine with `predictive_fraud` and `credit_score` for a full wallet profile

---

## Error Codes

| Code  | Meaning                                                  |
|-------|----------------------------------------------------------|
| `403` | Invalid or missing `apiKey` (not applicable when using x402 payments) |
| `402 Payment Required` | x402 payment required — pass proof as `x402Payment` on retry |
| `404` | No reputation record found for this address              |
| `400` | Malformed `network` or `walletAddress`                   |
| `500` | Temporary backend failure — retry after a short delay    |
