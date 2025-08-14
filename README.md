## Overview
This is a simple Python program that calculates the final price of an item based on a given discount percentage.  
The program applies a discount **only if** the discount percentage is **20% or higher**. Otherwise, the original price remains unchanged.

---

## Features
- Accepts **user input** for the original price and discount percentage.
- Applies the discount **only if it meets the 20% threshold**.
- Displays the final price with proper formatting to 2 decimal places.

---

## How It Works
1. The user enters:
   - The original price of the item.
   - The discount percentage.
2. The program checks if the discount is **20% or more**.
3. If yes, it calculates and applies the discount.
4. If not, it retains the original price.
5. The final price is displayed.

---

## Code Explanation
```python
def calculate_discount(price, discount_percent):
    if discount_percent >= 20:
        return price - (discount_percent / 100) * price
    else:
        return price
