# Checkout Module – Test Cases

**Application:** SauceDemo  
**Module:** Checkout  
**Test Type:** Functional Testing  
**Test Environment:** Chrome Browser  

## Test Scenarios

| Test Case ID | Test Scenario | Expected Result |
|---|---|---|
| TC_CHECKOUT_001 | Checkout with one product | User should be able to proceed to checkout with one product in the cart. |
| TC_CHECKOUT_002 | Verify checkout information page | First Name, Last Name, Zip/Postal Code fields and Continue/Cancel buttons should be visible. |
| TC_CHECKOUT_003 | Submit checkout with all fields empty | Application should display a required-field validation message. |
| TC_CHECKOUT_004 | Submit checkout without First Name | Application should display "First Name is required". |
| TC_CHECKOUT_005 | Submit checkout without Last Name | Application should display "Last Name is required". |
| TC_CHECKOUT_006 | Submit checkout without Postal Code | Application should display "Postal Code is required". |
| TC_CHECKOUT_007 | Verify checkout overview | Correct product name, price, quantity, item total, tax, and total should be displayed. |
| TC_CHECKOUT_008 | Complete order successfully | User should be able to complete the order and see a success confirmation. |
| TC_CHECKOUT_009 | Verify order confirmation | "Thank you for your order!" message and available action buttons should be displayed. |
| TC_CHECKOUT_010 | Return to Products after order completion | User should return to the Products page and the cart badge should be cleared. |
| TC_CHECKOUT_011 | Generate and verify order PDF | PDF should be generated successfully and contain correct order details. |

## Additional QA Observation

**Observation:** Checkout information page does not contain a full delivery address field.

**Type:** Potential requirement gap / usability observation.

**Status:** Requires requirement confirmation. Not reported as a confirmed defect.

## Test Data

| Field | Test Value |
|---|---|
| First Name | Leena |
| Last Name | Khan |
| Zip/Postal Code | 54000 |
| Product | Sauce Labs Backpack |
| Product Price | $29.99 |
| Quantity | 1 |

## Test Execution Summary

Refer to `Test-Execution/Checkout-Test-Execution-Report.md` for actual execution results.
