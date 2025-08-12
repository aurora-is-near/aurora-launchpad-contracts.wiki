### `AdminWithdrawArgs`

This object is used to specify the parameters for an administrative withdrawal.

| Field       | Type                                                   | Description                                                                                                          |
|:------------|:-------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------|
| `token`     | [WithdrawalToken](#withdrawaltoken-enum)               | The type of token balance to withdraw (`Deposit` or `Sale`).                                                         |
| `direction` | [AdminWithdrawDirection](#adminwithdrawdirection-enum) | The destination for the withdrawn tokens.                                                                            |
| `amount`    | String (U128) \| `null`                                | The amount of tokens to withdraw. If `null`, the entire available balance for the specified token will be withdrawn. |

#### Example `AdminWithdrawArgs`

```json
// Example 1: Withdraw the full balance of the DEPOSIT token to a NEAR account.
{
  "token": "Deposit",
  "direction": {
    "Near": "treasury.aurora.near"
  },
  "amount": null
}
```

```json
// Example 2: Withdraw 500 SALE tokens to an IntentAccount.
{
  "token": "Sale",
  "direction": {
    "Intents": "solver.intents.near"
  },
  "amount": "500000000000000000000"
}
```

---

#### `WithdrawalToken` (Enum)

An enum indicating which token balance to access for withdrawal.

| JSON Value  | Description                                           |
|:------------|:------------------------------------------------------|
| `"Deposit"` | The balance of the token collected from participants. |
| `"Sale"`    | The balance of the `sale_token` held by the contract. |

---

#### `AdminWithdrawDirection` (Enum)

An enum specifying the destination account for the withdrawal.

| Variant   | JSON Structure                       | Description                                      |
|:----------|:-------------------------------------|:-------------------------------------------------|
| `Near`    | `{"Near": "<account_id>"}`           | Withdraws tokens to a standard NEAR `AccountId`. |
| `Intents` | `{"Intents": "<intent_account_id>"}` | Withdraws tokens to an `IntentAccount`.          |