| Product stage | Document versions | 
|---------------|-------------------|
| launch        | v20251105         |

## Aurora Launchpad Smart Contract API

---
This document describes the JSON-based API for interacting with the Aurora Launchpad smart contract.

**Conventions:**

* All amounts, such as `U128`, and large integers like `u64` are represented as **strings** in JSON to avoid precision
  loss (e.g., `"1000000000000000000000000"`).
* `AccountId` and `IntentsAccount` are represented as **strings**. Examples: `"alice.near"` (AccountId),
  `"intents:alice.near"` or `"near:alice.near"` (IntentsAccount).
* Methods marked with `[Payable]` require attaching at least **1 yoctoNEAR** or in some cases more to the transaction.

### Common Types

- AccountId: a standard NEAR account ID string, e.g., "alice.near".
- IntentsAccount: an account format that is used in the contract
  `intents.near`. [Here](https://docs.near-intents.org/near-intents/market-makers/verifier/account-abstraction) is more
  detail.
- DistributionAccount: namespaced string indicating where a distribution should go. Two forms are supported:
    - "intents:<account_id>" (e.g., "intents:alice.near") — means that the distribution is sent to the `intents.near`
      contract.
    - "near:<account_id>" (e.g., "near:alice.near") — means that the distribution is sent to the `near` account.
- PublicKey: a NEAR public key string, e.g., "ed25519:JBCK9jZD1rnSM9U8W54km7DmEBZT1ZykcgZDhC7kRLem".
- Numeric strings: all large numeric values (U128) are passed as decimal strings.
- Time encodings:
    - View methods such as `get_start_date`/`get_end_date` return UNIX timestamps in seconds (u64).
    - Config fields like `start_date`/`end_date` and discount phase times are ISO 8601 strings (e.g., "2025-05-04T12:00:
      00Z").
- Percentages: discount percentages and some rate fields use basis points (bps), where 10000 = 100.00% and 1 bps =
  0.01%.

### 1. View Methods (Queries)

These methods read data from the contract state and do not require a signed transaction. They can be called using the
`query` RPC endpoint.

| Method                                       | JSON Input                                              | JSON Output                        | Description                                                                                                                                                                                                                                          |
|----------------------------------------------|---------------------------------------------------------|------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `is_not_initialized`                         | `{}`                                                    | `boolean`                          | Returns `true` if the launchpad is not initialized yet.                                                                                                                                                                                              |
| `is_not_started`                             | `{}`                                                    | `boolean`                          | Returns `true` if the launchpad sale has not yet started.                                                                                                                                                                                            |
| `is_ongoing`                                 | `{}`                                                    | `boolean`                          | Returns `true` if the launchpad sale is currently in progress.                                                                                                                                                                                       |
| `is_success`                                 | `{}`                                                    | `boolean`                          | Returns `true` if the launchpad has successfully met its soft cap by the end date.                                                                                                                                                                   |
| `is_failed`                                  | `{}`                                                    | `boolean`                          | Returns `true` if the launchpad did not meet its soft cap by the end date.                                                                                                                                                                           |
| `is_locked`                                  | `{}`                                                    | `boolean`                          | Returns `true` if the contract is paused, which puts it in a `Locked` state.                                                                                                                                                                         |
| `is_deposits_distributed`                    | `{}`                                                    | `boolean`                          | Returns `true` if the deposit tokens are distributed.                                                                                                                                                                                                |
| `get_status`                                 | `{}`                                                    | `string`                           | Returns the current status of the launchpad. Return values can be: `"NotStarted"`, `"Ongoing"`, `"Success"`, `"Failed"`, `"Locked"`.                                                                                                                 |
| `get_config`                                 | `{}`                                                    | `LaunchpadConfig (Object)`         | Returns the full launchpad configuration object.                                                                                                                                                                                                     |
| `get_participants_count`                     | `{}`                                                    | `string`                           | Returns the total number of unique participants as a string.                                                                                                                                                                                         |
| `get_total_deposited`                        | `{}`                                                    | `string`                           | Returns the total amount of deposit tokens received from all users (`U128` string).                                                                                                                                                                  |
| `get_investments`                            | `{"account":"alice.near"}`                              | `string \| null`                   | Returns the total deposit amount (`U128` string) for a specific `IntentsAccount`, or `null` if none.                                                                                                                                                 |
| `get_claimed`                                | `{"account":"alice.near"}`                              | `string \| null`                   | Returns the total amount of sale tokens (`U128` string) already claimed by a specific `IntentsAccount`, or `null` if none.                                                                                                                           |
| `get_individual_vesting_claimed`             | `{"account":"intents:alice.near" \| "near:alice.near"}` | `string \| null`                   | Returns the total amount of Individual Vesting sale tokens (`U128` string) already claimed by a specific `IntentsAccount`, or `null` if none.                                                                                                        |
| `get_distribution_proportions`               | `{}`                                                    | `DistributionProportions (Object)` | Returns the configured proportions for token distribution among stakeholders.                                                                                                                                                                        |
| `get_start_date`                             | `{}`                                                    | `u64`                              | Returns the sale's start timestamp (seconds) as an integer.                                                                                                                                                                                          |
| `get_end_date`                               | `{}`                                                    | `u64`                              | Returns the sale's end timestamp (seconds) as an integer.                                                                                                                                                                                            |                                      
| `get_soft_cap`                               | `{}`                                                    | `string`                           | Returns the soft cap amount (`U128` string).                                                                                                                                                                                                         |
| `get_sale_amount`                            | `{}`                                                    | `string`                           | Returns the number of sale tokens allocated for the sale (`U128` string).                                                                                                                                                                            |
| `get_sold_amount`                            | `{}`                                                    | `string`                           | Returns the number of tokens sold at the current moment (`U128` string).                                                                                                                                                                             |
| `get_sale_token_account_id`                  | `{}`                                                    | `string`                           | Returns the account ID of the sale token contract.                                                                                                                                                                                                   |
| `get_total_sale_amount`                      | `{}`                                                    | `string`                           | Returns the total number of sale tokens required to initialize the contract (`U128` string).                                                                                                                                                         |
| `get_solver_allocation`                      | `{}`                                                    | `string`                           | Returns the token allocation for the solver (`U128` string).                                                                                                                                                                                         |               
| `get_mechanics`                              | `{}`                                                    | `Mechanics (Object)`               | Returns the launchpad's mechanics (e.g., `{"FixedPrice": {...}}`).                                                                                                                                                                                   |
| `get_vesting_schedule`                       | `{}`                                                    | `VestingSchedule (Object) \| null` | Returns the vesting schedule configuration object, or `null` if not set.                                                                                                                                                                             |                         
| `get_deposit_token_account_id`               | `{}`                                                    | `DepositToken (Object)`            | Returns the deposit token info (e.g., `{"Nep141": "token.near"}`).                                                                                                                                                                                   |                                  
| `get_available_for_claim`                    | `{"account":"alice.near"}`                              | `string`                           | Calculates and returns the amount of sale tokens (`U128` string) currently available for a user to claim.                                                                                                                                            |
| `get_user_allocation`                        | `{"account":"alice.near"}`                              | `string`                           | Returns the total amount of sale tokens (`U128` string) allocated to the user, regardless of vesting status or whether any tokens have already been claimed. This represents the full amount purchased or granted to the account.                    |
| `get_remaining_vesting`                      | `{"account":"alice.near"}`                              | `string`                           | Returns the amount of sale tokens (`U128` string) that are still locked in the vesting schedule for the user. This includes tokens that are currently vesting (even after the cliff period).                                                         |
| `get_individual_vesting_user_allocation`     | `{"account":"intents:alice.near" \| "near:alice.near"}` | `string`                           | Returns the total amount of Individual Vesting sale tokens (`U128` string) allocated to the user, regardless of vesting status or whether any tokens have already been claimed. This represents the full amount purchased or granted to the account. |
| `get_available_for_individual_vesting_claim` | `{"account":"intents:alice.near" \| "near:alice.near"}` | `string`                           | Calculates and returns the amount of sale tokens (`U128` string) currently available for individual vesting to claim from Distribution.                                                                                                              |
| `get_individual_vesting_remaining_vesting`   | `{"account":"intents:alice.near" \| "near:alice.near"}` | `string`                           | Returns the amount of Individual vesting sale tokens (`U128` string) that are still locked in the vesting schedule for the user. This includes tokens that are currently vesting (even after the cliff period).                                      |
| `get_whitelist_for_discount_phase`           | `{"phase_id": 0}`                                       | `Array<IntentsAccount> \| null`    | Returns the content of the whitelist for the specified phase ID.                                                                                                                                                                                     |
| `get_version`                                | `{}`                                                    | `string`                           | Returns the contract's version string.                                                                                                                                                                                                               |
| `get_tge`                                    | `{}`                                                    | `string \| null`                   | Returns the TGE date time in the iso 8601 format in UTC or `null` if TGE is not set.                                                                                                                                                                 |

### 2. Change Methods (Transactions)

These methods modify the contract state and must be sent as a signed transaction using the `function_call` RPC action.

| Method                                     | JSON Input                                                                                                              | JSON Output (on success) | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
|--------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|--------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `new`                                      | `{"config": LaunchpadConfig (Object), "admin": AccountId \| null}`                                                      | `void`                   | **[Initializer]** Initializes the contract. Must be called only once upon deployment. The `config` object must match the `LaunchpadConfig` struct. Also, there is an optional field `admin` for setting an external admin of the contract.                                                                                                                                                                                                                               |
| `claim`                                    | `{"account": "alice.near", "intents": [`MultiPayload`] \| null, "refund_if_fails": false \| null}`                      | `Promise`                | **[Call, Payable]** Allows a user to claim their purchased sale tokens. Fails if the launchpad status is not `Success`. When `intents` is provided, the contract forwards the claimed tokens to the Intents contract together with the payload; if forwarding fails and `refund_if_fails` is `true`, funds are returned to the `account`. This method is pausable. The output is a `Promise` that resolves upon completion of cross-contract transfers.                  |
| `claim_individual_vesting`                 | `{"account":"intents:alice.near" \| "near:alice.near"}`                                                                 | `Promise`                | **[Call, Payable]** Allows a user to claim their sale tokens for Distribution with Individual vesting schedule. Fails if the launchpad status is not `Success`. The method is pausable. The output is a `Promise` that resolves upon completion of the cross-contract transfers.                                                                                                                                                                                         |                                                                                                                                                                                                                                                                                                               |
| `withdraw`                                 | `{"amount": "1000000", "account": "alice.near", "intents": [`MultiPayload`] \| null, "refund_if_fails": false \| null}` | `Promise`                | **[Call, Payable]** Allows a user to withdraw their deposited tokens. Only permitted if the launchpad has `Failed`, is `Locked`, or is an ongoing `PriceDiscovery` sale. When `intents` is provided, the contract forwards withdrawn tokens with the payload; if forwarding fails and `refund_if_fails` is `true`, funds are returned to the `account`. This method is pausable. The output is a `Promise` that resolves upon completion of the cross-contract transfer. |
| `distribute_sale_tokens`                   | `{}`                                                                                                                    | `Promise`                | **[Call, Payable]** Distributes remaining sale tokens to solver and stakeholders. Can be called multiple times when the launchpad is in `Success` status. The output is a `Promise` that resolves upon completion of the cross-contract transfers. The call can be repeated until all distributions completed.                                                                                                                                                           |
| `distribute_deposit_tokens`                | `{}`                                                                                                                    | `Promise`                | **[Call, Payable]** Distributes collected deposit tokens to solver and fee receiver account id. Can be called when the launchpad is in `Success` status. The output is a `Promise` that resolves upon completion of the cross-contract transfers.                                                                                                                                                                                                                        |
| `ft_on_transfer`                           | (as `msg` in `ft_transfer_call`) `"<IntentsAccount>"`                                                                   | `string`                 | **[Callback]** NEP-141 receiver. Handles deposits and contract initialization. Not called directly. Triggered by an `ft_transfer_call` to the deposit token contract. The `msg` field must be a single `IntentsAccount` string (e.g., `"intents:alice.near"` or `"near:alice.near"`). Returns the amount of unused tokens to be refunded (`U128` string).                                                                                                                |
| `mt_on_transfer`                           | (as `msg` in `mt_transfer_call`) `"<IntentsAccount>"`                                                                   | `[string]`               | **[Callback]** NEP-245 receiver. Handles deposits via Multi-Tokens. Triggered by an `mt_transfer_call`. The `msg` field must be a single `IntentsAccount` string. Returns a list with the amount of unused tokens to be refunded (`[U128 string]`).                                                                                                                                                                                                                      |
| `admin_withdraw`                           | [`AdminWithdrawArgs`](#adminwithdrawargs) `(Object)`                                                                    | `Promise`                | **[Call]** Allows an administrator to withdraw tokens from the contract's balance. Can be used to withdraw collected `deposit_token` or remaining `sale_token`. Requires `Admin` role.                                                                                                                                                                                                                                                                                   |
| `lock`                                     | `{}`                                                                                                                    | `void`                   | **[Call]** Switches the contract to locked mode. Requires `Admin` role.                                                                                                                                                                                                                                                                                                                                                                                                  |
| `unlock`                                   | `{}`                                                                                                                    | `void`                   | **[Call]** Switches the contract to unlocked mode. Requires `Admin` role.                                                                                                                                                                                                                                                                                                                                                                                                |
| `add_full_access_key`                      | `{"public_key": PublicKey (Type)}`                                                                                      | `void`                   | **[Call]** Adds a full access key to the account id of the contract. Requires `Admin` role.                                                                                                                                                                                                                                                                                                                                                                              |
| `extend_whitelist_for_discount_phase`      | `{"phase_id": 0, "accounts": ["alice.near", "bob.near"]}`                                                               | `void`                   | **[Call]** Extends the whitelist with the provided accounts (Array<IntentsAccount>) for the specified phase ID. Creates the whitelist if it does not exist. After this change, the phase is available only to accounts in the whitelist. Requires `Admin` role.                                                                                                                                                                                                          |
| `remove_from_whitelist_for_discount_phase` | `{"phase_id": 0, "accounts": ["alice.near"]}`                                                                           | `void`                   | **[Call]** Removes the provided accounts (Array<IntentsAccount>) from the whitelist for the specified phase ID. Panics if there is no whitelist for the phase. Requires `Admin` role.                                                                                                                                                                                                                                                                                    |
| `delete_whitelist_for_discount_phase`      | `{"phase_id": 0}`                                                                                                       | `void`                   | **[Call]** Removes whitelist for specified phase id, and the operation makes the phase available for any account. Panics if there is no whitelist for the phase. Requires `Admin` role.                                                                                                                                                                                                                                                                                  |
| `update_tge`                               | `{"tge": "2025-12-05T14:15:10Z"}`                                                                                       | `void`                   | **[Call, Payable]** Sets a new TGE date time. Panics if the new TGE date time is before end date time of the sale or in the past. Requires `Admin` role.                                                                                                                                                                                                                                                                                                                 |

### 3. Plugin-provided APIs

These methods are provided by `near-plugins` for administration.

| Method               | JSON Input                                                | JSON Output       | Description                                                                                                |
|----------------------|-----------------------------------------------------------|-------------------|------------------------------------------------------------------------------------------------------------|
| `acl_grant_role`     | `{"role": "Admin", "account_id": "new_admin.near"}`       | `boolean \| null` | **[Call]** Grants a role (`Admin`, `PauseManager`, `UnpauseManager`) to an account. Requires `Admin` role. |
| `acl_revoke_role`    | `{"role": "Admin", "account_id": "admin_to_remove.near"}` | `boolean \| null` | **[Call]** Revokes a role from an account. Requires `Admin` role.                                          |
| `acl_has_role`       | `{"role": "Admin", "account_id": "user.near"}`            | `boolean`         | Checks if an account has a specific role.                                                                  |
| `pa_pause_feature`   | `{"feature": "claim"}` or `{"feature": "__PAUSED__"}`     | `void`            | **[Call]** Pauses a specific feature or the entire contract (`__PAUSED__`). Requires `PauseManager` role.  |
| `pa_unpause_feature` | `{"feature": "claim"}`                                    | `void`            | **[Call]** Unpauses a specific feature. Requires `UnpauseManager` role.                                    |
| `pa_is_paused`       | `{"feature": "claim"}`                                    | `boolean`         | Checks if a specific feature is paused.                                                                    |
| `up_stage_code`      | `{"code": "<base64_encoded_wasm_string>"}`                | `void`            | **[Call]** Stages new contract code (as a base64 string) for a future upgrade. Requires `Admin` role.      |
| `up_deploy_code`     | `{}`                                                      | `Promise`         | **[Call]** Deploys the staged code, upgrading the contract. Requires `Admin` role.                         |

## JSON Object Schemas

This section provides a reference for the JSON objects used as parameters in the Aurora Launchpad smart contract API.

**Note:** All numerical types that can exceed JavaScript's `Number.MAX_SAFE_INTEGER` (such as `u64`, `u128`, `U128`) are
represented as **strings** in JSON to ensure precision.

### `LaunchpadConfig`

This is the main configuration object required to initialize the launchpad.

| Field                      | Type                                                    | Description                                                                                                |
|----------------------------|---------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| `deposit_token`            | [DepositToken](#deposittoken)                           | The token accepted for deposits (either NEP-141 or NEP-245).                                               |
| `min_deposit`              | `string (U128)`                                         | The minimal amount of deposit.                                                                             |
| `sale_token_account_id`    | `string`                                                | The account ID of the NEP-141 token being sold.                                                            |
| `intents_account_id`       | `string`                                                | The account ID of the intents contract for token transfers.                                                |
| `start_date`               | `string (DateTime<Utc>)`                                | The sale start date time (in iso8601 format).                                                              |
| `end_date`                 | `string (DateTime<Utc>)`                                | The sale end date time (in iso8601 format).                                                                |
| `tge`                      | `string (DateTime<Utc>)`                                | The TGE (token generation event) date time (in iso8601 format).                                            |
| `soft_cap`                 | `string (U128)`                                         | The minimum total deposit amount required for the sale to be successful.                                   |
| `mechanics`                | [Mechanics](#mechanics)                                 | The sale pricing model (e.g., `FixedPrice` or `PriceDiscovery`).                                           |
| `sale_amount`              | `string (U128)`                                         | The total amount of `sale_token` available for public sale participants.                                   |
| `total_sale_amount`        | `string (U128)`                                         | The total amount of `sale_token` deposited into the contract (includes `sale_amount` + all distributions). |
| `vesting_schedule`         | [VestingSchedule](#vestingschedule) \| `null`           | The optional vesting schedule for purchased tokens. `null` if no vesting.                                  |
| `distribution_proportions` | [DistributionProportions](#distributionproportions)     | The allocation of tokens to the solver and other stakeholders.                                             |
| `discounts`                | [DiscountPhasesObject](#discountPhasesObject) \| `null` | A set of discount phases applicable during the sale.                                                       |

#### Example `LaunchpadConfig`

```json
{
    "deposit_token": {
        "Nep141": "usdc-fake.near"
    },
    "min_deposit": "100",
    "sale_token_account_id": "aurora.token.near",
    "intents_account_id": "intents.near",
    "start_date": "2025-05-04T12:00:00Z",
    "end_date": "2025-05-14T12:00:00Z",
    "tge": "2025-05-17T12:00:00Z",
    "soft_cap": "5000000000000",
    "mechanics": {
        "FixedPrice": {
            "deposit_token": "1000000",
            "sale_token": "2000000000000000000"
        }
    },
    "sale_amount": "1000000000000000000000000",
    "total_sale_amount": "1500000000000000000000000",
    "vesting_schedule": {
        "cliff_period": 7776000,
        "vesting_period": 31536000,
        "vesting_scheme": "AfterCliff",
        "instant_claim_percentage": 1500
    },
    "distribution_proportions": {
        "deposits": {
            "fee_account": "fees.intents.near",
            "fee_percentage": 500,
            "solver_percentage": 5000
        },
        "solver_account_id": "intents:solver-1.pool.near",
        "solver_allocation": "400000000000000000000000",
        "stakeholder_proportions": [
            {
                "account": "near:team.wallet.near",
                "allocation": "100000000000000000000000"
            }
        ]
    },
    "discounts": {
        "phases": [
            {
                "id": 0,
                "start_time": "2025-05-04T12:00:00Z",
                "end_time": "2025-05-05T12:00:00Z",
                "percentage": 2000,
                "whitelist": [
                    "alice.near",
                    "bob.near"
                ],
                "phase_sale_limit": "100000",
                "min_limit_per_account": "50",
                "max_limit_per_account": "50000",
                "remaining_go_to_phase_id": 1
            },
            {
                "id": 1,
                "start_time": "2025-05-05T12:00:00Z",
                "end_time": "2025-05-06T12:00:00Z",
                "percentage": 1000
            }
        ],
        "public_sale_start_time": "2025-05-05T12:00:00Z"
    }
}
```

---

### `DepositToken`

An enum representing the token that users will deposit to participate in the sale.

| Variant  | JSON Structure                               | Description                                                                                                        |
|----------|----------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| `Nep141` | `{"Nep141": "<account_id>"}`                 | A standard NEP-141 fungible token. The value is the token's contract account ID.                                   |
| `Nep245` | `{"Nep245": ["<account_id>", "<token_id>"]}` | A NEP-245 multi-token. The value is a two-element array: the contract account ID and the specific token ID string. |

#### Example `DepositToken`

For a NEP-141 token:

```json
{
    "Nep141": "usdc.fakes.near"
}
```

For a NEP-245 token:

```json
{
    "Nep245": [
        "multi-token.near",
        "usdt-variant-1"
    ]
}
```

---

### `Mechanics`

An enum that defines the pricing model for the sale.

| Variant          | JSON Structure                                                  | Description                                                                                                               |
|------------------|-----------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| `FixedPrice`     | `{"FixedPrice": {"deposit_token": "...", "sale_token": "..."}}` | Defines a fixed exchange rate between the deposit and sale tokens. The values are `U128` strings.                         |
| `PriceDiscovery` | `"PriceDiscovery"`                                              | The final price is determined by the total amount deposited versus the total sale tokens available. It has no parameters. |

#### Example `Mechanics`

For `FixedPrice`:

```json
{
    "FixedPrice": {
        "deposit_token": "1000000",
        "sale_token": "5000000000000000000"
    }
}
```

For `PriceDiscovery`:

```json
"PriceDiscovery"
```

---

### `DistributionProportions`

Defines how a portion of the `total_sale_amount` is allocated to the solver and other key stakeholders.

| Field                     | Type                                                                    | Description                                                                      |
|---------------------------|-------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| `deposits`                | Object<[DepositDistributionProportion](#depositDistributionProportion)> | A object which contains information of how deposit tokens should be distributed. |
| `solver_account_id`       | `"intents:solver.intents.near" \| "near:solver.intents.near"`           | The `DistributionAccount` of the solver.                                         |
| `solver_allocation`       | `string (U128)`                                                         | The amount of `sale_token` allocated to the solver.                              |
| `stakeholder_proportions` | Array<[StakeholderProportion](#stakeholderproportion)>                  | A list of other stakeholders and their respective allocations.                   |

#### Example `DistributionProportions`

```json
{
    "deposits": {
        "fee_account": "fees.intents.near",
        "fee_percentage": 500,
        "solver_percentage": 5000
    },
    "solver_account_id": "intents:solver-1.pool.near",
    "solver_allocation": "400000000000000000000000",
    "stakeholder_proportions": [
        {
            "account": "near:team.wallet.near",
            "allocation": "100000000000000000000000"
        },
        {
            "account": "intents:marketing.wallet.near",
            "allocation": "50000000000000000000000",
            "vesting": {
                "cliff_period": 2592,
                "vesting_period": 7776,
                "vesting_scheme": "Immediate",
                "instant_claim_percentage": 1500
            }
        }
    ]
}
```

---

### `DepositDistributionProportion`

A simple object representing a single distribution of deposit tokens.

| Field               | Type           | Description                                                      |
|---------------------|----------------|------------------------------------------------------------------|
| `fee_account`       | `string`       | Intents account of receiver fee.                                 |
| `fee_percentage`    | `number (u16)` | Percentage of fee from whole amount of deposits.                 |
| `solver_percentage` | `number (u16)` | Percentage of amount which should be sent to the solver account. |

---

### `StakeholderProportion`

A simple object representing a single stakeholder's allocation.

| Field        | Type                                        | Description                                               |
|--------------|---------------------------------------------|-----------------------------------------------------------|
| `account`    | `string`                                    | The `DistributionAccount` of the stakeholder.             |
| `allocation` | `string (U128)`                             | The amount of `sale_token` allocated to this stakeholder. |
| `vesting`    | [VestingSchedule](#vestingschedule) \| null | Vesting for the distribution.                             |

#### Example `StakeholderProportion`

```json
{
    "account": "near:team.wallet.near",
    "allocation": "100000000000000000000000"
}
```

#### Example `StakeholderProportion` with vesting

```json
{
    "account": "near:team.wallet.near",
    "allocation": "100000000000000000000000",
    "vesting": {
        "cliff_period": 2592,
        "vesting_period": 7776,
        "vesting_scheme": "Immediate",
        "instant_claim_percentage": 1000
    }
}
```

---

### `VestingSchedule`

Defines the vesting terms for tokens purchased in the sale.

| Field                      | Type                            | Description                                                                                                                                                  |
|----------------------------|---------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `cliff_period`             | `number (u64)`                  | The duration (in seconds) from the start of the sale during which no tokens can be claimed.                                                                  |
| `vesting_period`           | `number (u64)`                  | The total duration (in seconds) over which the tokens will vest linearly after the cliff.                                                                    |
| `vesting_scheme`           | [VestingScheme](#vestingscheme) | Represents different types of vesting schedules and defines when a claiming amount starts to increase (not to unlock). Could be `Immediate` or `AfterCliff`. |
| `instant_claim_percentage` | `number (u16) \| null`          | The percentage of tokens that can be claimed immediately after the sale finishes. 1 % == 100                                                                 |

#### Example `VestingSchedule`

```json
{
    "cliff_period": 7776000,
    "vesting_period": 31536000,
    "vesting_scheme": "Immediate",
    "instant_claim_percentage": 1000
}
```

**NOTE:** It means for example that if cliff is 10 minutes, and vesting is 15 minutes, then all the tokens will release after 15 minutes.

---

### `DiscountPhasesObject`

Defines an object which contains a list of discount phases on the purchase price for a specific time window
and optional time of the public sale starts. Phases support whitelisting and different types of sale token
limits: per-phase and min/max per account. This only applies to Fixed Price mechanics and optional.
The percentage is represented with a basis points system (e.g., 2000 = 20.00%).

| Field                    | Type                   | Description                                                    |
|--------------------------|------------------------|----------------------------------------------------------------|
| `phases`                 | `Array<DiscountPhase>` | A list of discount phases.                                     |
| `public_sale_start_time` | `string \| null`       | The date time (in iso8601 format) when the public sale starts. |

### `DiscountPhase`

| Field                      | Type                            | Description                                                                                 |
|----------------------------|---------------------------------|---------------------------------------------------------------------------------------------|
| `id`                       | `number (u16)`                  | The ID of the discount phase.                                                               |
| `start_time`               | `string`                        | The date time (in iso8601 format) when this discount phase starts.                          |
| `end_time`                 | `string`                        | The date time (in iso8601 format) when this discount phase ends.                            |
| `percentage`               | `number (u16)`                  | The discount percentage in basis points (10000 = 100%).                                     |
| `whitelist`                | `Array<IntentsAccount> \| null` | Optional allowlist of accounts permitted to use the discount. `null` means phase is public. |
| `phase_sale_limit`         | `string (U128) \| null`         | A total limit of sale tokens that could be bought with a discount during this phase.        |
| `min_limit_per_account`    | `string (U128) \| null`         | A minimal amount of sale tokens that a user can buy with a discount with **first** deposit. |
| `max_limit_per_account`    | `string (U128) \| null`         | A maximum amount of sale tokens that a user can buy with a discount during this phase.      |
| `remaining_go_to_phase_id` | `number (u16) \| null`          | Defines an ID of the phase where the left tokens from the current phase should be moved to. |

#### Example of `DiscountPhasesObject`

```json
{
    "phases": [
        {
            "id": 0,
            "start_time": "2025-05-04T12:00:00Z",
            "end_time": "2025-05-05T12:00:00Z",
            "percentage": 2000,
            "whitelist": [
                "alice.near",
                "bob.near"
            ],
            "phase_sale_limit": "100000",
            "min_limit_per_account": "50",
            "max_limit_per_account": "50000",
            "remaining_go_to_phase_id": 1
        },
        {
            "id": 1,
            "start_time": "2025-05-05T12:00:00Z",
            "end_time": "2025-05-06T12:00:00Z",
            "percentage": 1000
        }
    ],
    "public_sale_start_time": "2025-05-05T12:00:00Z"
}
```

### `AdminWithdrawArgs`

This object is used to specify the parameters for an administrative withdrawal.

| Field       | Type                                                   | Description                                                                                                          |
|-------------|--------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| `token`     | [WithdrawalToken](#withdrawaltoken-enum)               | The type of token balance to withdraw (`Deposit` or `Sale`).                                                         |
| `direction` | [AdminWithdrawDirection](#adminwithdrawdirection-enum) | The destination for the withdrawn tokens.                                                                            |
| `amount`    | `string (U128) \| null`                                | The amount of tokens to withdraw. If `null`, the entire available balance for the specified token will be withdrawn. |

#### Example `AdminWithdrawArgs`

**Example 1:** Withdraw the full balance of the DEPOSIT token to a NEAR account.

```json
{
    "token": "Deposit",
    "direction": {
        "Near": "treasury.aurora.near"
    },
    "amount": null
}
```

**Example 2:** Withdraw 500 SALE tokens to an IntentsAccount.

```json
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

| JSON Value  | Description                                                                              |
|-------------|------------------------------------------------------------------------------------------|
| `"Deposit"` | The balance of the token collected from participants (e.g., NEAR or a specific NEP-141). |
| `"Sale"`    | The balance of the `sale_token` held by the contract.                                    |

---

#### `AdminWithdrawDirection` (Enum)

An enum specifying the destination accounts for the withdrawal.

| Variant   | JSON Structure                       | Description                                      |
|-----------|--------------------------------------|--------------------------------------------------|
| `Near`    | `{"Near": "<account_id>"}`           | Withdraws tokens to a standard NEAR `AccountId`. |
| `Intents` | `{"Intents": "<intent_account_id>"}` | Withdraws tokens to an `IntentsAccount`.         |

---

#### `VestingScheme` (Enum)

An enum is used to define when a claiming amount starts to increase (not to unlock).

| JSON Value     | Description                                                                              |
|----------------|------------------------------------------------------------------------------------------|
| `"Immediate"`  | A scheme in which the claiming amount starts to increase right away after a sale ends.   |
| `"AfterCliff"` | A scheme in which the claiming amount starts to increase after a specified cliff period. |
