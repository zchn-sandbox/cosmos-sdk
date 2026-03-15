# Design: x/auth

## Invariants

| Invariant | Description | Enforced By |
|-----------|-------------|-------------|
| Account number uniqueness | Each account has a unique account number | `AccountKeeperInvariant` |
| Sequence monotonic | Transaction sequence must equal account sequence | `AnteHandler` |
| Fee payer exists | Fee payer account must exist in state | `DeductFeeDecorator` |
| Vesting schedule | Unvested tokens cannot be transferred | `PeriodicVestingAccount.SpendableCoins` |
