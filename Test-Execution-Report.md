
# Test Execution Report

## Project Name
E-Commerce Website Manual Testing

## Testing Type
Manual Testing

## Modules Tested
1. Login
2. Registration
3. Product Search
4. Shopping Cart

## Test Execution Summary

| Total Test Cases | 26 |
| Passed | 0 |
| Failed | 0 |
| Not Executed | 26 |

## Test Environment
Android Mobile Browser

## Testing Status
Not Executed

## Remarks
Test cases are documented. Actual execution is pending.

## Prepared By
Arbaz Tamboli



## Additional Test Execution Results

| Test Case ID | Test Scenario | Actual Result | Status |
|---|---|---|---|
| TC_REG_005 | Registration with Weak Password | Website accepted weak password 123 | FAIL |

**Observation:** The website allows registration with a weak password.

**Potential Bug:** Weak password validation is missing or insufficient.



## Actual Test Execution Results

| Test Case ID | Test Scenario | Actual Result | Status |
|---|---|---|---|
| TC_LOGIN_001 | Valid Login | Login successful | PASS |
| TC_LOGIN_002 | Invalid Password | Wrong password rejected | PASS |
| TC_LOGIN_003 | Empty Login Fields | Validation message displayed | PASS |
| TC_LOGIN_006 | Password Masking | Password displayed as dots | PASS |
| TC_LOGIN_007 | Show/Hide Password | Eye icon unavailable | N/A |
| TC_LOGIN_008 | Login Button | Redirected to homepage | PASS |
| TC_LOGIN_009 | Forgot Password | Option unavailable | N/A |
| TC_REG_001 | New User Registration | Registration successful | PASS |
| TC_REG_002 | Existing Username | User already exists message | PASS |
| TC_REG_004 | Empty Registration Fields | Validation message displayed | PASS |
| TC_REG_005 | Weak Password | Weak password accepted | FAIL |
| TC_CART_001 | Add Product to Cart | Product added successfully | PASS |
| TC_CART_002 | Remove Product | Product removed successfully | PASS |
| TC_CART_003 | Update Quantity | Quantity option unavailable | N/A |
| TC_CART_004 | Cart Total Price | Product price and total matched | PASS |
| TC_CART_005 | Multiple Products | Both products displayed | PASS |
| TC_CART_006 | Cart After Refresh | Products remained in cart | PASS |

## Additional Observations

- Product Search: Search option unavailable.
- Product Categories: Phones, Laptops and Monitors displayed successfully.
- Weak Password: Potential bug identified.

