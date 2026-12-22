# Shopping Cart – Test Execution Report

**Application:** SauceDemo  
**Module:** Shopping Cart  
**Browser:** Google Chrome
Version 159.0.8154.112 (Official Build) (64-bit)
**Testing Type:** Functional Testing  
**Execution Date:** 22 December 2026

## Execution Summary

| Metric | Result |
|---|---:|
| Total Test Cases | 9 |
| Passed | 8 |
| Failed | 1 |
| Blocked | 0 |
| Not Executed | 0 |

## Test Execution Results

| Test Case ID | Test Scenario | Actual Result | Status |
|---|---|---|---|
| TC_CART_001 | Add a product to the cart | Product added successfully; button changed to Remove. | PASS |
| TC_CART_002 | Verify cart badge count | Badge displayed 2 after adding two products. | PASS |
| TC_CART_003 | Open shopping cart | Cart page opened and displayed both products. | PASS |
| TC_CART_004 | Verify product details | Product name, description, price, and quantity were correct. | PASS |
| TC_CART_005 | Remove a product | Selected product was removed; remaining product stayed in cart. | PASS |
| TC_CART_006 | Continue shopping | Returned to Products page; remaining cart item was preserved. | PASS |
| TC_CART_007 | Verify cart count after removal | Badge disappeared after removing the last product. | PASS |
| TC_CART_008 | Continue shopping from empty cart | Returned to Products page successfully. | PASS |
| TC_CART_009 | Checkout with an empty cart | Checkout completed successfully and generated an invoice of $0.00. | FAIL |

## Defect Summary

**Bug ID:** BUG_CART_001

**Title:** Application allows checkout completion with an empty cart.

**Observation:** The application allowed the user to proceed through checkout and complete an order without adding any products. The invoice displayed a total of $0.00, followed by an order confirmation message.

**Expected Result:** The application should prevent order completion when the cart is empty.

**Actual Result:** The application completed the order with a $0.00 total.

## Overall Conclusion

A total of 9 shopping cart test cases were executed. 8 passed and 1 failed.

The main finding was that the application allowed an order to be completed with an empty shopping cart. This should be reviewed against the application's business requirements.
