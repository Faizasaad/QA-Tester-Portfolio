# BUG_CART_001 — Checkout Can Be Completed With an Empty Cart

**Application:** SauceDemo  
**Module:** Shopping Cart / Checkout  
**Bug Type:** Functional  
**Severity:** High 
**Priority:** Medium
**Environment:** Google Chrome Version 159.0.8154.112 (Official Build) (64-bit)

## 1. Description

The application allows users to complete the checkout process even when the shopping cart contains no products.

After proceeding through checkout, the application generates an invoice with a total amount of $0.00 and displays an order confirmation message.

## 2. Preconditions

- User is logged in successfully.
- Shopping cart contains no products.

## 3. Steps to Reproduce

1. Log in to SauceDemo.
2. Ensure the shopping cart is empty.
3. Open the shopping cart.
4. Click the Checkout button.
5. Enter the required customer information.
6. Click Continue.
7. Verify that the checkout overview page opens.
8. Click Finish.
9. Observe the order confirmation message.

## 4. Expected Result

The application should prevent users from proceeding with order completion when the shopping cart is empty.

## 5. Actual Result

The application allows users to complete checkout with an empty cart.

The invoice displays a total of $0.00, and the application displays an order confirmation message.

## 6. Test Evidence

- Checkout was accessible with an empty cart.
- Checkout overview displayed a $0.00 total.
- Order completion was successful.
- Confirmation message: "Thank you for your order!"

## 7. Related Test Case

TC_CART_009 — Attempt checkout with an empty cart.

## 8. Notes

This issue is recorded against the expected business rule that an order must contain at least one product. Confirm the requirement with the product owner before treating it as a confirmed production defect.
## 9. Screenshots / Test Evidence

### Empty Cart
![Empty Cart](../Screenshots/BUG_CART_001_Empty_Cart.png)

### Checkout Overview — $0.00
![Zero Total](../Screenshots/BUG_CART_001_Zero_Total.png)

### Order Confirmation
![Order Confirmation](../Screenshots/BUG_CART_001_Order_Confirmation.png)
