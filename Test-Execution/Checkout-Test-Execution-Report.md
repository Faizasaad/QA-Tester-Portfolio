# Checkout Module – Test Execution Report

**Application:** SauceDemo  
**Module:** Checkout  
**Test Type:** Functional Testing  
**Browser:** Google Chrome  
**Test Execution Status:** Completed  

## Test Execution Results

| Test Case ID | Test Scenario | Actual Result | Status |
|---|---|---|---|
| TC_CHECKOUT_001 | Checkout with one product | Successfully proceeded to checkout with Sauce Labs Backpack in the cart. | PASS |
| TC_CHECKOUT_002 | Verify checkout information page | First Name, Last Name, Zip/Postal Code fields and Continue/Cancel buttons were visible. | PASS |
| TC_CHECKOUT_003 | Submit checkout with all fields empty | Application displayed "First Name is required". | PASS |
| TC_CHECKOUT_004 | Submit checkout without First Name | Application displayed "First Name is required". | PASS |
| TC_CHECKOUT_005 | Submit checkout without Last Name | Application displayed "Last Name is required". | PASS |
| TC_CHECKOUT_006 | Submit checkout without Postal Code | Application displayed "Postal Code is required". | PASS |
| TC_CHECKOUT_007 | Verify checkout overview | Correct product, price ($29.99), quantity (1), item total, tax, and total were displayed. | PASS |
| TC_CHECKOUT_008 | Complete order successfully | Order completed and success confirmation was displayed. | PASS |
| TC_CHECKOUT_009 | Verify order confirmation | "Thank you for your order!" message and two action buttons were displayed. | PASS |
| TC_CHECKOUT_010 | Return to Products after order completion | Returned to Products page and cart badge was cleared. | PASS |
| TC_CHECKOUT_011 | Generate and verify order PDF | PDF generated successfully and displayed correct product and order details. | PASS |

## Test Execution Summary

| Metric | Result |
|---|---:|
| Total Test Cases | 11 |
| Passed | 11 |
| Failed | 0 |
| Blocked | 0 |
| Pass Rate | 100% |

## Additional QA Observation

**Observation:** Checkout information page does not contain a full delivery address field.

**Classification:** Potential requirement gap / usability observation.

**Status:** Requires requirement confirmation. Not reported as a confirmed defect.

## Conclusion

All 11 checkout test cases passed successfully.

The checkout flow was verified, including required-field validation, order completion, confirmation message, cart reset, PDF generation, and PDF content accuracy.
