# Security Checklist — Week 12

- **Wallet:** `B2M6bVA2Ak5XGuvhRsd1BR1FN8SZRcjfzECiFWxgVcMx`
- **Cluster:** Devnet

## Checks
- [x] `is_paused` state flag added to `VaultState`
- [x] `set_paused` restricted to `authority` via `has_one = authority`
- [x] `deposit` and `withdraw` blocked when `is_paused == true`
