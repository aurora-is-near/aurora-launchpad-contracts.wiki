| Product stage | Document versions | 
|:--------------|:------------------|
| pre-launch    | v20250603         |

## Aurora Launchpad: Sale Mechanics Explained

The Aurora Launchpad contract supports two distinct mechanics for conducting a token sale: `FixedPrice` and
`PriceDiscovery`. The choice of mechanic fundamentally determines how the sale tokens are priced and allocated to
participants. This document provides a detailed explanation of each model.

### 1. `FixedPrice` Mechanic

The `FixedPrice` mechanic operates on a **first-come, first-served (FCFS)** basis with a predetermined, non-negotiable
exchange rate between the deposit token and the sale token. Participants can buy tokens at this fixed rate until the
total `sale_amount` allocated for the public sale is exhausted.

**Core Concepts:**

* **Predetermined Price:** The price is set in the launchpad configuration and does not change, regardless of demand.
* **FCFS:** Participants who deposit earlier are guaranteed to receive their tokens. The sale can conclude before the
  official `end_date` if all available tokens are sold out (it means `Success status` of the contract).
* **Ratio-Based:** The price is not a single number but a ratio of the smallest indivisible units (base units) of the
  deposit token and the sale token, accounting for their respective decimals.

---

#### **Example: `FixedPrice` Calculation**

This example demonstrates how to configure the `FixedPrice` mechanic for a sale, correctly accounting for token
decimals.

**Scenario:**

* **Deposit Token:** USDT, with **6 decimals** (1 USDT = 1,000,000 base units).
* **Sale Token:** NEW_TOKEN, with **18 decimals** (1 NEW_TOKEN = 1,000,000,000,000,000,000 base units).
* **Desired Rate:** A user should receive **3 NEW_TOKEN** for every **14 USDT** they deposit.

**Step 1: Convert to Base Units**

Smart contracts operate on integers representing the smallest indivisible unit of a token. We must convert the desired
rate into these base units.

* **USDT Amount (Base Units):** `14 * 10^6` = `14,000,000`
* **NEW_TOKEN Amount (Base Units):** `3 * 10^18` = `3,000,000,000,000,000,000`

This means `14,000,000` base units of USDT are exchangeable for `3,000,000,000,000,000,000` base units of NEW_TOKEN.

**Step 2: Simplify the Ratio**

To configure the contract, we provide the simplest integer ratio that represents this exchange rate. We can simplify the
ratio by finding a common divisor. The greatest common divisor of the two numbers is `1,000,000`.

* `14,000,000 / 1,000,000` = **14**
* `3,000,000,000,000,000,000 / 1,000,000` = `3,000,000,000,000` (or `3 * 10^12`)

This simplified ratio means that for every **14 base units of USDT**, a user will receive **3 * 10^12 base units of
NEW_TOKEN**.

**Step 3: Formulate the JSON**

This simplified ratio is what is placed into the `mechanics` object in the contract configuration.

```json
{
    "FixedPrice": {
        "deposit_token": "14",
        "sale_token": "3000000000000"
    }
}
```

When a user deposits, the contract uses this ratio to calculate their allocation. For example, if a user deposits 28
USDT (`28,000,000` base units), the contract calculates their `NEW_TOKEN` allocation as:
`(28,000,000 / 14) * 3,000,000,000,000` = `6,000,000,000,000,000,000` base units, which is exactly 6 NEW_TOKEN.

---

### 2. `PriceDiscovery` Mechanic

The `PriceDiscovery` mechanic, often called a "fair launch" model, distributes a fixed supply of sale tokens
proportionally among all participants based on the size of their deposit relative to the total amount deposited by
everyone.

**Core Concepts:**

* **Pro-Rata Distribution:** Your share of the sale tokens is equal to your share of the total deposit pool.
* **Variable Price:** The final price per token is not known until `the Success status` of the sale. It is determined by
  the total demand (total deposits) for the fixed supply of tokens.
* **No FCFS:** All participants who deposit before the `end_date` are included in the final calculation. There is no
  advantage to depositing early, and no risk of the sale "selling out."

The formula for calculating a user's allocation is:

`User's Sale Token Allocation = (User's Individual Deposit / Total Deposits from All Users) * Total Sale Amount`

---

#### **Example 1: `PriceDiscovery` with Smaller Deposits**

**Scenario:**

* **Total `sale_amount`:** 1,000 NEW_TOKEN
* **Participant Deposits:**
    * User 1 deposits: 150 USDT
    * User 2 deposits: 200 USDT
    * User 3 deposits: 10 USDT

**Step 1: Calculate Total Deposits**
The total amount deposited by all participants is:
`150 + 200 + 10 = 360 USDT`

**Step 2: Calculate Individual Allocations**
Each user's share of the 1,000 NEW_TOKEN is calculated based on their share of the 360 USDT deposit pool.

* **User 1's Allocation:** `(150 / 360) * 1000` = **~416.67 NEW_TOKEN**
* **User 2's Allocation:** `(200 / 360) * 1000` = **~555.56 NEW_TOKEN**
* **User 3's Allocation:** `(10 / 360) * 1000` = **~27.78 NEW_TOKEN**

In this scenario, the final discovered price is `360 USDT / 1000 NEW_TOKEN` = **0.36 USDT per NEW_TOKEN**.

---

#### **Example 2: `PriceDiscovery` with Larger Deposits**

This example shows how the final price changes with higher demand, even though the `sale_amount` is the same.

**Scenario:**

* **Total `sale_amount`:** 1,000 NEW_TOKEN
* **Participant Deposits:**
    * User 1 deposits: 150,000 USDT
    * User 2 deposits: 300,000 USDT
    * User 3 deposits: 10,000 USDT

**Step 1: Calculate Total Deposits**
The total demand is much higher in this case:
`150,000 + 300,000 + 10,000 = 460,000 USDT`

**Step 2: Calculate Individual Allocations**
The distribution of the 1,000 NEW_TOKEN is recalculated with the new weights.

* **User 1's Allocation:** `(150,000 / 460,000) * 1000` = **~326.09 NEW_TOKEN**
* **User 2's Allocation:** `(300,000 / 460,000) * 1000` = **~652.17 NEW_TOKEN**
* **User 3's Allocation:** `(10,000 / 460,000) * 1000` = **~21.74 NEW_TOKEN**

In this second scenario, the higher demand resulted in a final discovered price of `460,000 USDT / 1000 NEW_TOKEN` = *
*460 USDT per NEW_TOKEN**. This illustrates the core principle of price discovery: the community collectively sets the
price based on total demand.
