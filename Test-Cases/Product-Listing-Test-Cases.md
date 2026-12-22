# Product Listing – Test Cases

**Application:** SauceDemo  
**Module:** Product Listing  
**Testing Type:** Functional Testing  
**Browser:** Google Chrome

## Preconditions
- User is logged in with valid credentials.
- Products page is accessible.
- Products are available in the inventory.

## Test Cases

| Test Case ID | Test Scenario | Expected Result |
|---|---|---|
| TC_PRODUCT_001 | Verify Products page loads successfully | Products page should load with the Products heading, product names, and prices visible. |
| TC_PRODUCT_002 | Verify product names and descriptions | All product names and descriptions should be displayed correctly. |
| TC_PRODUCT_003 | Verify product prices | All product prices should be visible and correctly formatted. |
| TC_PRODUCT_004 | Verify product images | All product images should load successfully and match their respective products. |
| TC_PRODUCT_005 | Sort products by Name (A to Z) | Products should appear in alphabetical ascending order. |
| TC_PRODUCT_006 | Sort products by Name (Z to A) | Products should appear in alphabetical descending order. |
| TC_PRODUCT_007 | Sort products by Price (Low to High) | Products should appear in ascending price order. |
| TC_PRODUCT_008 | Sort products by Price (High to Low) | Products should appear in descending price order. |
| TC_PRODUCT_009 | Open product details page | Clicking a product image or name should open its details page. |
| TC_PRODUCT_010 | Verify product details page information | Product name, description, image, price, and Add to Cart button should be displayed correctly. |

## Test Data

| Product Name | Price |
|---|---:|
| Sauce Labs Backpack | $29.99 |
| Sauce Labs Bike Light | $9.99 |
| Sauce Labs Bolt T-Shirt | $15.99 |
| Sauce Labs Fleece Jacket | $49.99 |
| Sauce Labs Onesie | $7.99 |
| Test.allTheThings() T-Shirt (Red) | $15.99 |

## Testing Notes
- All six products were checked.
- All four sorting options were verified.
- Product details navigation was tested using Sauce Labs Backpack.
- No issues were observed during the executed test scenarios.
