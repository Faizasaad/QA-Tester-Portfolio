# Product Details & Add-to-Cart – Test Cases

**Application:** SauceDemo  
**Module:** Product Details & Add-to-Cart  
**Testing Type:** Functional Testing  
**Browser:** Google Chrome Version 159.0.8154.112 (Official Build) (64-bit)

## Preconditions
- User is logged in with valid credentials.
- Products page is accessible.
- Shopping cart is initially empty.

## Test Cases

| Test Case ID | Test Scenario | Expected Result |
|---|---|---|
| TC_DETAIL_001 | Verify product details page | Product details page should display the correct product information. |
| TC_DETAIL_002 | Add product from details page | Product should be added successfully and button should change to Remove. |
| TC_DETAIL_003 | Verify cart badge after adding | Cart badge should display 1 after adding one product. |
| TC_DETAIL_004 | Remove product from details page | Product should be removed and button should change to Add to cart. |
| TC_DETAIL_005 | Verify cart after removal | Shopping cart should be empty after removing the product. |
| TC_DETAIL_006 | Navigate back to Products page | User should return to Products page and removed product should display Add to cart. |

## Test Data

| Field | Value |
|---|---|
| Product | Sauce Labs Backpack |
| Product Price | $29.99 |
| Username | standard_user |

## Testing Notes
- Product details were verified using Sauce Labs Backpack.
- Add-to-cart functionality was tested from the product details page.
- Cart badge behavior was verified after adding and removing the product.
- Product removal was confirmed by checking the empty cart.
- Navigation back to the Products page was verified.

## Test Execution Summary

All six test cases were executed successfully. No functional issues were observed during this testing cycle.
