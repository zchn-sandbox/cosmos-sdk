# Design: x/bank

> Last updated: 2026-03-15 | Status: current

## What This Is
The bank module handles token transfers, supply tracking, and balance management for the Cosmos SDK. It is the canonical way to move fungible tokens between accounts on a Cosmos chain.

## Key Design Decisions
- **Denom-based supply tracking:** Total supply per denom is tracked explicitly in state (not derived from summing balances) for O(1) supply queries.
- **Send restrictions:** A pluggable `SendRestrictionFn` allows modules (e.g., x/auth vesting) to block transfers without coupling to bank internals.
- **Module accounts:** Special accounts (bonded_tokens_pool, etc.) are tracked by name via `AccountKeeper`, allowing bank to credit/debit them without knowing their address.
- **Blocked addresses:** A static set of addresses (module accounts) cannot receive tokens via `MsgSend` to prevent accidental fund loss.

## What Was Considered and Rejected
- **Lazy supply calculation:** Summing all balances at query time — rejected because it requires a full KV scan, O(n) in number of accounts.
- **Per-module send restrictions as middleware:** Rejected in favor of the `SendRestrictionFn` pattern, which avoids import cycles.

## Invariants
- Total supply == sum of all balances for every denom
- No account balance is negative
- Module accounts are never recipients of `MsgSend`

## Known Limitations
- Denomination metadata is optional; chains are not required to register it.
- `MsgMultiSend` is largely deprecated in favor of multiple `MsgSend` messages but is kept for backwards compatibility.
