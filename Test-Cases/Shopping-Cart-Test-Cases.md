# Shopping Cart – Test Cases

**Application:** SauceDemo  
**Module:** Shopping Cart  
**Testing Type:** Functional Testing  
**Test Environment:** Chrome Browser

## Preconditions
- User is logged in with valid credentials.
- Products are available on the Products page.

## Test Cases

| Test Case ID | Test Scenario | Expected Result |
|---|---|---|
| TC_CART_001 | Add a product to the cart | Product should be added successfully and button should change to Remove. |
| TC_CART_002 | Add multiple products to the cart | Cart badge should display the correct product count. |
| TC_CART_003 | Open the shopping cart | Shopping cart page should open successfully. |
| TC_CART_004 | Verify product details in cart | Product name, description, price, and quantity should be displayed correctly. |
| TC_CART_005 | Remove a product from cart | Selected product should be removed successfully. |
| TC_CART_006 | Continue shopping from cart | User should return to the Products page and cart contents should remain unchanged. |
| TC_CART_007 | Verify cart count after removing the last product | Cart badge should disappear when the cart becomes empty. |
| TC_CART_008 | Continue shopping from an empty cart | User should return to the Products page successfully. |
| TC_CART_009 | Attempt checkout with an empty cart | Application should prevent checkout and order creation when no products are present. |

## Testing Notes

- Verify cart badge count after adding and removing products.
- Verify that product information remains correct in the cart.
- Verify that removing a product updates the cart correctly.
- Verify that an empty cart cannot proceed to order completion.

## Important Observation

During testing, the application allowed checkout to be completed with an empty cart and generated an invoice with a total of $0.00. This behavior was recorded as a potential functional defect against the expected business rule.
