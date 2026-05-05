# Revision Notes: Stock Buy & Sell (Maximum Profit)

---

## Problem Statement

Given an array of stock prices where `arr[i]` is the price on day `i`, find the **maximum profit** from **one buy and one sell**.

---

## Algorithm: Greedy (Kadane's Variant)

> At every step, buy at the **lowest price seen so far** — this locally optimal choice guarantees the globally maximum profit.

---

## Core Idea

```
1. Always track the LOWEST price seen so far  → best day to buy
2. At every price, compute profit if sold TODAY → candidate profit
3. Keep the BEST candidate profit seen so far  → final answer
```

---

## Solution Code

```java
class Solution {
    public int stockBuySell(int[] arr, int n) {

        int buy = arr[0];   // best buy price so far
        int profit = 0;     // best profit so far

        for(int i = 1; i < n; i++){
            if(arr[i] < buy){
                buy = arr[i];              // new low → update buy
            } else if(arr[i] - buy > profit){
                profit = arr[i] - buy;     // better profit → update
            }
        }
        return profit;
    }
}
```

### Clean Alternate Version

```java
for(int i = 1; i < n; i++){
    buy    = Math.min(buy, arr[i]);           // update buy first
    profit = Math.max(profit, arr[i] - buy);  // then profit
}
```

---

## Dry Run

Prices: `[7, 1, 5, 3, 6, 4]`

| Day | Price | Buy | Profit | Action |
|-----|-------|-----|--------|--------|
| 0 | 7 | 7 | 0 | Init |
| 1 | 1 | 1 | 0 | New low |
| 2 | 5 | 1 | 4 | 5−1=4 ✅ |
| 3 | 3 | 1 | 4 | 3−1=2, no update |
| 4 | 6 | 1 | 5 | 6−1=5 ✅ |
| 5 | 4 | 1 | 5 | 4−1=3, no update |

**Answer → 5**

---

## Complexity

| | Value | Reason |
|--|-------|--------|
| Time | **O(n)** | Single pass through array |
| Space | **O(1)** | Only 2 variables used |

> ⚡ This is the **theoretical minimum** — cannot be optimised further.

---

## Why Greedy Works Here?

| Reason | Explanation |
|--------|-------------|
| No future knowledge needed | Min price before day `i` is all you need |
| One pass is enough | Every decision is final and correct |
| No backtracking | Never need to revisit a previous choice |
| Optimal substructure | Best profit at day `i` depends only on min price before `i` |

---

## Connection to Kadane's Algorithm

| Kadane's (Max Subarray) | Stock Problem |
|------------------------|---------------|
| Track max sum ending here | Track min buy price so far |
| Update global max sum | Update global max profit |
| Single pass O(n) | Single pass O(n) |
| Greedy choice at each step | Greedy choice at each step |

---

## Why NOT Other Algorithms?

| Algorithm | Complexity | Reason to Avoid |
|-----------|------------|-----------------|
| Brute Force | O(n²) | Check every pair — too slow |
| Dynamic Programming | O(n) | Overkill — no overlapping subproblems |
| Divide & Conquer | O(n log n) | Unnecessarily complex |
| Binary Search | O(log n) | Prices aren't sorted |

---

## Common Mistakes to Avoid

| Mistake | Fix |
|---------|-----|
| Variable name mismatch (`price` vs `profit`) | Declare and use the **same name** |
| Loop starts at `i=0` | Always start at `i=1` |
| Using `arr.length` when `n` is passed | Use `n` as loop bound |
| Updating profit before buy | Update `buy` **first**, then `profit` |
| Returning negative profit | Initialize `profit = 0` (no trade = 0 profit) |

---

## Edge Cases

| Case | Example | Output |
|------|---------|--------|
| Prices always decreasing | `[5, 4, 3, 2, 1]` | `0` (don't trade) |
| Prices always increasing | `[1, 2, 3, 4, 5]` | `4` (buy day 0, sell day 4) |
| Single element | `[5]` | `0` |
| All same prices | `[3, 3, 3, 3]` | `0` |

---

## One Line Summary

> **Track minimum price so far as buy, compute profit at every step, return the maximum profit seen — Greedy, O(n) time, O(1) space.**
