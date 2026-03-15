# Design: x/staking

## Invariants

| Invariant | Description | Enforced By |
|-----------|-------------|-------------|
| Non-negative power | Validator voting power must be non-negative | `PowerInvariant` |
| Positive delegation | Delegation shares must be positive | `DelegatorSharesInvariant` |
| Module accounts balanced | Bonded and not-bonded pools match sum of delegations | `ModuleAccountInvariant` |
| Validator consistency | All validators in power index exist in main store | `ValidatorInvariant` |
