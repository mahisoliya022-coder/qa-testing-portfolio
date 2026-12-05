
# SauceDemo Manual Testing

Application: https://www.saucedemo.com/

Testing Type: Manual Testing

## Test Case 1: Valid Login

- ID: TC_LOGIN_001
- Scenario: Login using valid credentials
- Test Data: standard_user / secret_sauce
- Expected Result: Products page opens
- Actual Result: Products page opened successfully
- Status: PASS

## Test Case 2: Add Product to Cart

- ID: TC_CART_001
- Scenario: Add a product to cart
- Steps:
  1. Login
  2. Select a product
  3. Click Add to Cart
  4. Open the cart
- Expected Result: Product appears in cart
- Actual Result: Product appeared in cart
- Status: PASS

## Test Case 3: Complete Checkout

- ID: TC_CHECKOUT_001
- Scenario: Complete checkout
- Steps:
  1. Open cart
  2. Click Checkout
  3. Enter customer details
  4. Continue
  5. Finish order
- Expected Result: Order confirmation appears
- Actual Result: Order confirmation appeared
- Status: PASS

## Testing Summary

- Total Test Cases: 3
- Passed: 3
- Failed: 0

