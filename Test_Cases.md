Test_Cases.md
Ecommerce Website - Manual Testing

Test Case 1: Verify Login Functionality

Test Case ID: TC_LOGIN_001

Module: Login

Test Scenario: Verify login with valid credentials.

Precondition: User must be registered.

Test Steps:

1. Open the ecommerce website.
2. Click on Login.
3. Enter valid email.
4. Enter valid password.
5. Click on Login button.

Expected Result: User should successfully log in.

Status: Not Executed

Test Case 2: Verify Login with Invalid Password

Test Case ID: TC_LOGIN_002

Module: Login

Test Scenario: Verify login with an invalid password.

Precondition: User must be registered.

Test Steps:

1. Open the ecommerce website.
2. Click on Login.
3. Enter a valid email.
4. Enter an invalid password.
5. Click on Login button.

Expected Result: An appropriate error message should be displayed, and the user should not be logged in.

Status: Not Executed

Test Case 3: Verify Login with Empty Fields

Test Case ID: TC_LOGIN_003

Module: Login

Test Scenario: Verify login without entering email and password.

Precondition: User is on the Login page.

Test Steps:

1. Open the ecommerce website.
2. Click on Login.
3. Leave the email field empty.
4. Leave the password field empty.
5. Click on Login button.

Expected Result: Validation messages should be displayed, and the user should not be logged in.

Status: Not Executed

Test Case 4: Verify Login with Invalid Email Format

Test Case ID: TC_LOGIN_004

Module: Login

Test Scenario: Verify login using an invalid email format.

Precondition: User is on the Login page.

Test Steps:

1. Open the ecommerce website.
2. Click on Login.
3. Enter an invalid email (e.g. arbaz@gmail).
4. Enter a valid password.
5. Click on Login button.

Expected Result: The system should display an invalid email validation message and should not log in the user.

Status: Not Executed

Test Case 5: Verify Login with Unregistered Email

Test Case ID: TC_LOGIN_005

Module: Login

Test Scenario: Verify login using an email that is not registered.

Precondition: User is on the Login page.

Test Steps:

1. Open the ecommerce website.
2. Click on Login.
3. Enter an unregistered email address.
4. Enter a valid password.
5. Click on Login button.

Expected Result: The system should display an appropriate error message and should not allow login.

Status: Not Executed

Test Case 6: Verify Password Masking

Test Case ID: TC_LOGIN_006

Module: Login

Test Scenario: Verify that the password is hidden while entering it.

Precondition: User is on the Login page.

Test Steps:

1. Open the ecommerce website.
2. Click on Login.
3. Enter a valid email address.
4. Enter a password.
5. Observe the password field.

Expected Result: The password should be displayed as masked characters (dots or bullets), not as plain text.

Status: Not Executed

Test Case 7: Verify Show/Hide Password Functionality

Test Case ID: TC_LOGIN_007

Module: Login

Test Scenario: Verify that the user can show and hide the entered password.

Precondition: User is on the Login page.

Test Steps:

1. Open the ecommerce website.
2. Click on Login.
3. Enter a password.
4. Click on the eye icon.
5. Observe the password.
6. Click on the eye icon again.

Expected Result: Password should become visible when Show is selected and hidden when Hide is selected.

Status: Not Executed

Test Case 8: Verify Login Button Functionality

Test Case ID: TC_LOGIN_008

Module: Login

Test Scenario: Verify login button behavior after entering valid credentials.

Precondition: User must have a registered account.

Test Steps:

1. Open the ecommerce website.
2. Click on Login.
3. Enter a valid email address.
4. Enter a valid password.
5. Click on Login button.

Expected Result: The Login button should submit the credentials and redirect the user to the account dashboard after successful authentication.

Status: Not Executed

Test Case 9: Verify Forgot Password Functionality

Test Case ID: TC_LOGIN_009

Module: Login

Test Scenario: Verify Forgot Password functionality.

Precondition: User must have a registered email address.

Test Steps:

1. Open the ecommerce website.
2. Click on Login.
3. Click on Forgot Password.
4. Enter the registered email address.
5. Click on Submit button.

Expected Result: The system should send a password reset link or instructions to the registered email address.

Status: Not Executed

Test Case 10: Verify Login with Spaces in Email

Test Case ID: TC_LOGIN_010

Module: Login

Test Scenario: Verify login when email contains leading or trailing spaces.

Precondition: User must have a registered account.

Test Steps:

1. Open the ecommerce website.
2. Click on Login.
3. Enter a registered email with spaces before or after it.
4. Enter a valid password.
5. Click on Login button.

Expected Result: The system should handle extra spaces according to the email validation requirements and display the appropriate result.

Status: Not Executed

Test Case 11: Verify New User Registration

Test Case ID: TC_REG_001

Module: Registration

Test Scenario: Verify registration with valid user details.

Precondition: User must have a valid email address and must not already be registered.

Test Steps:

1. Open the ecommerce website.
2. Click on Sign Up or Register.
3. Enter valid name.
4. Enter valid email address.
5. Enter a valid password.
6. Click on Register button.

Expected Result: The user account should be created successfully and a confirmation message should be displayed.

Status: Not Executed

Test Case 12: Verify Registration with Existing Email

Test Case ID: TC_REG_002

Module: Registration

Test Scenario: Verify registration using an email that is already registered.

Precondition: An account must already exist with the email address.

Test Steps:

1. Open the ecommerce website.
2. Click on Register.
3. Enter a valid name.
4. Enter an already registered email address.
5. Enter a valid password.
6. Click on Register button.

Expected Result: The system should prevent duplicate registration and display an appropriate error message.

Status: Not Executed

Test Case 13: Verify Registration with Invalid Email

Test Case ID: TC_REG_003

Module: Registration

Test Scenario: Verify registration using an invalid email format.

Precondition: User is on the Registration page.

Test Steps:

1. Open the ecommerce website.
2. Click on Register.
3. Enter a valid name.
4. Enter an invalid email (e.g. arbaz@gmail).
5. Enter a valid password.
6. Click on Register button.

Expected Result: The system should display an email validation message and should not create the account.

Status: Not Executed

Test Case 14: Verify Registration with Empty Fields

Test Case ID: TC_REG_004

Module: Registration

Test Scenario: Verify registration without entering any details.

Precondition: User is on the Registration page.

Test Steps:

1. Open the ecommerce website.
2. Click on Register.
3. Leave all required fields empty.
4. Click on Register button.

Expected Result: The system should display validation messages for required fields and should not create an account.

Status: Not Executed

Test Case 15: Verify Registration with Weak Password

Test Case ID: TC_REG_005

Module: Registration

Test Scenario: Verify registration using a weak password.

Precondition: User is on the Registration page.

Test Steps:

1. Open the ecommerce website.
2. Click on Register.
3. Enter a valid name.
4. Enter a valid email address.
5. Enter a weak password (e.g. 123).
6. Click on Register button.

Expected Result: The system should display a password strength validation message and should not create the account if the password does not meet the required policy.

Status: Not Executed

TC_SEARCH_001 – Verify Search with Valid Product Name

Module: Search Product

Test Scenario: Verify that a user can search for a product using a valid product name.

Preconditions:

- User is on the e-commerce website.
- Search bar is visible.

Test Steps:

1. Open the e-commerce website.
2. Click on the search bar.
3. Enter a valid product name (e.g., Mobile).
4. Click on the Search button.

Test Data: Mobile

Expected Result: Relevant products related to the searched product should be displayed.


TC_SEARCH_002 – Verify Search with Invalid Product Name

Module: Search Product

Test Scenario: Verify that the website handles an invalid product search correctly.

Preconditions:

- User is on the e-commerce website.
- Search bar is visible.

Test Steps:

1. Open the e-commerce website.
2. Click on the search bar.
3. Enter an invalid product name (e.g., XYZ12345).
4. Click on the Search button.

Test Data: XYZ12345

Expected Result: A message such as "No products found" should be displayed.


TC_SEARCH_003 – Verify Search with Empty Search Field

Module: Search Product

Test Scenario: Verify that the website handles an empty search field.

Preconditions:

- User is on the e-commerce website.
- Search bar is visible.

Test Steps:

1. Open the e-commerce website.
2. Click on the search bar.
3. Keep the search field empty.
4. Click on the Search button.

Test Data: Blank

Expected Result: The website should display a validation message or should not perform the search.


TC_SEARCH_004 – Verify Search with Partial Product Name

Module: Search Product

Test Scenario: Verify that a user can search for a product using a partial product name.

Preconditions:

- User is on the e-commerce website.
- Search bar is visible.

Test Steps:

1. Open the e-commerce website.
2. Click on the search bar.
3. Enter a partial product name (e.g., Mob).
4. Click on the Search button.

Test Data: Mob

Expected Result: Relevant products matching the partial search keyword should be displayed.


TC_CART_001 – Verify Add Product to Cart

Module: Add to Cart

Test Scenario: Verify that a user can successfully add a product to the shopping cart.

Preconditions:

- User is on the e-commerce website.
- At least one product is available.

Test Steps:

1. Open the e-commerce website.
2. Search for a product (e.g., Mobile).
3. Open the product details page.
4. Click on the Add to Cart button.
5. Open the shopping cart.

Test Data: Mobile

Expected Result: The selected product should be successfully added to the shopping cart and displayed in the cart.


TC_CART_002 – Verify Remove Product from Cart

Module: Add to Cart

Test Scenario: Verify that a user can remove a product from the shopping cart.

Preconditions:

- User is on the e-commerce website.
- At least one product is already added to the cart.

Test Steps:

1. Open the e-commerce website.
2. Open the shopping cart.
3. Select the added product.
4. Click on the Remove button.
5. Check the shopping cart.

Test Data: Added Mobile Product

Expected Result: The selected product should be removed from the shopping cart.


TC_CART_003 – Verify Update Product Quantity in Cart

Module: Add to Cart

Test Scenario: Verify that a user can increase or decrease the quantity of a product in the cart.

Preconditions:

- User is on the e-commerce website.
- A product is already added to the cart.

Test Steps:

1. Open the e-commerce website.
2. Open the shopping cart.
3. Locate the product quantity option.
4. Increase the quantity from 1 to 2.
5. Check the updated quantity and total price.

Test Data: Quantity = 2

Expected Result: The product quantity and total price should be updated correctly.


TC_CART_004 – Verify Cart Total Price

Module: Add to Cart

Test Scenario: Verify that the cart displays the correct total price of added products.

Preconditions:

- User is on the e-commerce website.
- At least one product is added to the cart.

Test Steps:

1. Open the e-commerce website.
2. Add a product to the cart.
3. Open the shopping cart.
4. Check the product price.
5. Check the cart total price.

Test Data: Product Price = ₹1,000, Quantity = 2

Expected Result: The cart total should be ₹2,000 (excluding any additional charges or discounts).



### TC_CART_005 – Verify Multiple Products in Cart

**Module:** Add to Cart

**Test Scenario:** Verify that a user can add multiple products to the shopping cart.

**Preconditions:**
- User is on the e-commerce website.
- Multiple products are available.

**Test Steps:**
1. Open the e-commerce website.
2. Search for the first product.
3. Click on Add to Cart.
4. Search for the second product.
5. Click on Add to Cart.
6. Open the shopping cart.
7. Verify both products.

**Test Data:** Mobile and Laptop

**Expected Result:** Both selected products should be displayed correctly in the shopping cart.

**Status:** Not Executed



### TC_CART_006 – Verify Cart After Page Refresh

**Module:** Shopping Cart

**Test Scenario:** Verify that cart products remain available after refreshing the page.

**Preconditions:**
- User is on the e-commerce website.
- At least one product is added to the cart.

**Test Steps:**
1. Open the e-commerce website.
2. Add a product to the cart.
3. Open the shopping cart.
4. Refresh the page.
5. Check the shopping cart.

**Test Data:** Mobile

**Expected Result:** The previously added product should remain in the shopping cart after page refresh.

**Status:** Not Executed

