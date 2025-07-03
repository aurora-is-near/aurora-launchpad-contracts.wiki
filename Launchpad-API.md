## Aurora Launchpad Smart Contract API

This document describes the JSON-based API for interacting with the Aurora Launchpad smart contract.

**Conventions:**
*   All amounts, such as `U128`, and large integers like `u64` are represented as **strings** in JSON to avoid precision loss (e.g., `"1000000000000000000000000"`).
*   `AccountId` and `IntentAccount` are represented as **strings** (e.g., `"user.near"`).
*   Methods marked with `[Payable]` require attaching exactly **1 yoctoNEAR** to the transaction.

### 1. View Methods (Queries)

These methods read data from the contract state and do not require a signed transaction. They can be called using the `query` RPC endpoint.

| Method | JSON Input | JSON Output | Description                                                                                                                          |
| :--- | :--- | :--- |:-------------------------------------------------------------------------------------------------------------------------------------|
| `is_not_started` | `{}` | `boolean` | Returns `true` if the launchpad sale has not yet started.                                                                            |
| `is_ongoing` | `{}` | `boolean` | Returns `true` if the launchpad sale is currently in progress.                                                                       |
| `is_success` | `{}` | `boolean` | Returns `true` if the launchpad has successfully met its soft cap by the end date.                                                   |
| `is_failed` | `{}` | `boolean` | Returns `true` if the launchpad did not meet its soft cap by the end date.                                                           |
| `is_locked` | `{}` | `boolean` | Returns `true` if the contract is paused, which puts it in a `Locked` state.                                                         |
| `get_status` | `{}` | `string` | Returns the current status of the launchpad. Return values can be: `"NotStarted"`, `"Ongoing"`, `"Success"`, `"Failed"`, `"Locked"`. |
| `get_config` | `{}` | `LaunchpadConfig (Object)` | Returns the full launchpad configuration object.                                                                                     |
| `get_participants_count` | `{}` | `string` | Returns the total number of unique participants as a string.                                                                         |
| `get_total_deposited` | `{}` | `string` | Returns the total amount of deposit tokens received from all users (`U128` string).                                                  |
| `get_investments` | `{"account": "user.intent.near"}` | `string \| null` | Returns the total deposit amount (`U128` string) for a specific `IntentAccount`, or `null` if none.                                  |
| `get_claimed` | `{"account": "user.intent.near"}` | `string \| null` | Returns the total amount of sale tokens (`U128` string) already claimed by a specific `IntentAccount`, or `null` if none.            |
| `get_distribution_proportions` | `{}` | `DistributionProportions (Object)` | Returns the configured proportions for token distribution among stakeholders.                                                        |
| `get_start_date` | `{}` | `string` | Returns the sale's start timestamp (nanoseconds) as a string.                                                                        |
| `get_end_date` | `{}` | `string` | Returns the sale's end timestamp (nanoseconds) as a string.                                                                          |
| `get_soft_cap` | `{}` | `string` | Returns the soft cap amount (`U128` string).                                                                                         |
| `get_sale_amount` | `{}` | `string` | Returns the number of sale tokens allocated for the sale (`U128` string).                                                            |
| `get_sale_token_account_id` | `{}` | `string` | Returns the account ID of the sale token contract.                                                                                   |
| `get_total_sale_amount` | `{}` | `string` | Returns the total number of sale tokens required to initialize the contract (`U128` string).                                         |
| `get_solver_allocation` | `{}` | `string` | Returns the token allocation for the solver (`U128` string).                                                                         |
| `get_mechanics` | `{}` | `Mechanics (Object)` | Returns the launchpad's mechanics (e.g., `{"FixedPrice": {...}}`).                                                                   |
| `get_vesting_schedule` | `{}` | `VestingSchedule (Object) \| null` | Returns the vesting schedule configuration object, or `null` if not set.                                                             |
| `get_deposit_token_account_id` | `{}` | `DepositToken (Object)` | Returns the deposit token info (e.g., `{"Nep141": "token.near"}`).                                                                   |
| `get_available_for_claim` | `{"account": "user.intent.near"}` | `string` | Calculates and returns the amount of sale tokens (`U128` string) currently available for a user to claim.                            |
| `get_version` | `{}` | `string` | Returns the contract's version string.                                                                                               |

### 2. Change Methods (Transactions)

These methods modify the contract state and must be sent as a signed transaction using the `function_call` RPC action.

| Method | JSON Input | JSON Output (on success) | Description |
| :--- | :--- | :--- | :--- |
| `new` | `{"config": LaunchpadConfig (Object)}` | `void` | **[Initializer]** Initializes the contract. Must be called only once upon deployment. The `config` object must match the `LaunchpadConfig` struct. |
| `claim` | `{"withdraw_direction": "Near"}` or `{"withdraw_direction": "Intents"}` | `Promise` | **[Call, Payable]** Allows a user to claim their purchased sale tokens. Fails if the launchpad status is not `Success`. The method is pausable. The output is a `Promise` that resolves upon completion of the cross-contract transfers. |
| `withdraw` | `{"amount": "1000000", "withdraw_direction": "Near"}` | `Promise` | **[Call, Payable]** Allows a user to withdraw their deposited tokens. Only permitted if the launchpad has `Failed`, is `Locked`, or is an ongoing `PriceDiscovery` sale. The method is pausable. The output is a `Promise` that resolves upon completion of the cross-contract transfer. |
| `distribute_tokens` | `{"withdraw_direction": "Near"}` | `Promise` | **[Call, Payable]** Distributes remaining sale tokens to stakeholders. Can only be called once when the launchpad is in `Success` status. The output is a `Promise` that resolves upon completion of the cross-contract transfers. |
| `ft_on_transfer` | (as `msg` in `ft_transfer_call`) `"near_account_id:intent_account_id"` | `string` | **[Callback]** NEP-141 receiver. Handles deposits and contract initialization. Not called directly. Triggered by an `ft_transfer_call` to the deposit token contract. The `msg` field must contain the NEAR and Intent accounts. Returns the amount of unused tokens to be refunded (`U128` string). |
| `mt_on_transfer` | (as `msg` in `mt_transfer_call`) `"near_account_id:intent_account_id"` | `[string]` | **[Callback]** NEP-245 receiver. Handles deposits via Multi-Tokens. Triggered by an `mt_transfer_call`. Returns a list with the amount of unused tokens to be refunded (`[U128 string]`). |

### 3. Plugin-provided APIs

These methods are provided by `near-plugins` for administration.

| Method | JSON Input | JSON Output | Description |
| :--- | :--- | :--- | :--- |
| `acl_grant_role` | `{"role": "Admin", "account_id": "new_admin.near"}` | `boolean \| null` | **[Call]** Grants a role (`Admin`, `PauseManager`, `UnpauseManager`) to an account. Requires `Admin` role. |
| `acl_revoke_role` | `{"role": "Admin", "account_id": "admin_to_remove.near"}` | `boolean \| null` | **[Call]** Revokes a role from an account. Requires `Admin` role. |
| `acl_has_role` | `{"role": "Admin", "account_id": "user.near"}` | `boolean` | Checks if an account has a specific role. |
| `pa_pause_feature` | `{"feature": "claim"}` or `{"feature": "__PAUSED__"}` | `void` | **[Call]** Pauses a specific feature or the entire contract (`__PAUSED__`). Requires `PauseManager` role. |
| `pa_unpause_feature` | `{"feature": "claim"}` | `void` | **[Call]** Unpauses a specific feature. Requires `UnpauseManager` role. |
| `pa_is_paused` | `{"feature": "claim"}` | `boolean` | Checks if a specific feature is paused. |
| `up_stage_code` | `{"code": "<base64_encoded_wasm_string>"}` | `void` | **[Call]** Stages new contract code (as a base64 string) for a future upgrade. Requires `Admin` role. |
| `up_deploy_code` | `{}` | `Promise` | **[Call]** Deploys the staged code, upgrading the contract. Requires `Admin` role. |