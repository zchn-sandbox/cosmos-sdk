# Design: x/bank

## Invariants

| Invariant | Description | Enforced By |
|-----------|-------------|-------------|
| Supply conservation | Total supply equals sum of all account balances | `TotalSupplyInvariant` |
| Non-negative balances | No account balance can be negative | `NonNegativeBalancesInvariant` |
| Send enabled | Tokens can only be sent if denom's send is enabled | `Keeper.SendCoins` |
| Module account balance | Sum of module account balances equals tracked supply | `ModuleAccountInvariant` |
