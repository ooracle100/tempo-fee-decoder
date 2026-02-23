# Tempo Fee Structure Decoder

Why `Transfer` logs are NOT fees on Tempo, and how to calculate actual gas costs. Critical for anyone analyzing Tempo testnet or mainnet data.

## The Problem

If you analyze Tempo blockchain transactions and read `Transfer` event logs sent to the FeeManager contract as "fees paid," your numbers will be **1,000x to 1,000,000x too high**.

We discovered this while analyzing 38,019 Tempo testnet transactions. Initial analysis showed fees of ~$662,000 for a single transaction. The actual gas fee was $0.006.

## Why This Happens

Tempo's FeeManager contract handles **two completely different things** via the same `Transfer` event:

| What goes through FeeManager | Example Amount | What it actually is |
|------------------------------|---------------|-------------------|
| Gas fee for block space | $0.006 | Actual fee |
| Liquidity deposit | $662,000 | Routed value (NOT a fee) |
| Swap amount | $50,000 | Routed value (NOT a fee) |
| Pool mint operation | $100,000 | Routed value (NOT a fee) |

Both show up as `Transfer(from, FeeManager, amount)` in the event logs. There is no log-level distinction.

## The Correct Formula

```python
# CORRECT: Gas-based fee calculation
gas_fee = (gas_used * effective_gas_price) / (10 ** 18)

# In Python with web3:
receipt = w3.eth.get_transaction_receipt(tx_hash)
gas_used = receipt['gasUsed']
gas_price = receipt['effectiveGasPrice']
fee_in_token_units = (gas_used * gas_price) / (10 ** 18)
```

```python
# WRONG: Transfer log amount
# This includes routed liquidity, NOT just fees
for log in receipt['logs']:
    if log['topics'][0] == TRANSFER_TOPIC:
        if log['topics'][2] == FEE_MANAGER_ADDRESS:
            fee = int(log['data'], 16)  # <-- THIS IS WRONG
```

## Real Numbers from Our Analysis

| Metric | Transfer Log Method (WRONG) | Gas Method (CORRECT) |
|--------|---------------------------|---------------------|
| Total fees (38,019 txs) | ~$8.2M | ~$232 |
| Average fee per tx | ~$215 | ~$0.006 |
| Max single tx "fee" | $662,000 | $0.02 |

## How to Implement Correctly

```python
from web3 import Web3

def get_actual_fee(w3, tx_hash):
    """Return the real gas fee in token units (USD-equivalent for Tempo stablecoins)."""
    receipt = w3.eth.get_transaction_receipt(tx_hash)
    
    gas_used = receipt['gasUsed']
    gas_price = receipt['effectiveGasPrice']
    
    # Tempo fee tokens are 6-decimal stablecoins
    # Gas calculation gives wei-like units, convert to token units
    fee = (gas_used * gas_price) / (10 ** 18)
    
    return {
        'gas_used': gas_used,
        'gas_price': gas_price,
        'fee_usd': round(fee, 6),
        'method': 'gasUsed × effectiveGasPrice'
    }
```

## Who This Affects

- Anyone building a Tempo block explorer
- Analytics dashboards tracking Tempo fee revenue
- Institutional clients evaluating Tempo's fee structure
- Researchers comparing L2 fee economics

Tempo's own block explorer labels both gas fees and routed liquidity as "Transaction Fee" — which can mislead analysts and institutional evaluators.

## Context

Discovered during the [Tempo Testnet Fee Analysis](https://github.com/ooracle100/tempo-fee-analysis) — 38,019 transactions with full pipeline from collection to corrected charts.

---

Built by [Marvin Ohanwe](https://github.com/ooracle100)
