# Design: x/auth

> Last updated: 2026-03-15 | Status: current

## What This Is
The auth module manages accounts and transaction authentication for the Cosmos SDK. It defines the base account type, vesting account types, and the AnteHandler chain that validates every transaction before execution.

## Key Design Decisions
- **AnteHandler chain:** Transaction validation is composed as a chain of decorators (`ante.NewAnteHandler`), making it easy for app developers to add custom checks without forking the module.
- **Account number + sequence:** Two-field nonce (account number + per-account sequence) prevents replay across chains (account number) and replay within a chain (sequence).
- **Vesting accounts:** Vesting logic lives in account types, not as a separate module. This keeps token locking close to the account state it affects.
- **Params subspace:** Legacy params system; being migrated to x/consensus for chain-wide parameters.

## What Was Considered and Rejected
- **Sequence-only nonce:** A single sequence field is insufficient for replay protection across chain forks or resets — account number was added to scope the nonce to a specific chain state.
- **Vesting as a separate module:** Moving vesting to its own module would require circular dependencies with x/bank; keeping it in x/auth types avoids this.

## Invariants
- Account numbers are globally unique and never reused
- Transaction sequence == account sequence at time of execution
- Unvested coins cannot be transferred or used for fees

## Known Limitations
- Legacy vesting account types (ContinuousVestingAccount, DelayedVestingAccount) are difficult to extend without breaking state.
- The AnteHandler chain has no built-in prioritization; decorators run in registration order.
