# SauceDemo – Login Module Test Cases

## 1. Project Information

| Field | Details |
|---|---|
| Application | SauceDemo |
| URL | https://www.saucedemo.com |
| Module | Login |
| Testing Type | Functional Testing |
| Test Environment | Web Browser |
| Test Status | Not Executed |

## 2. Test Scenarios

- Verify login with valid credentials.
- Verify login with an invalid username.
- Verify login with an invalid password.
- Verify login with empty fields.
- Verify login with username only.
- Verify login with password only.
- Verify error messages for invalid credentials.
- Verify password masking.
- Verify successful navigation after login.

## 3. Detailed Test Cases

| Test Case ID | Test Scenario | Test Steps | Test Data | Expected Result | Priority |
|---|---|---|---|---|---|
| TC_LOGIN_001 | Login with valid credentials | Enter username and password; click Login | standard_user / secret_sauce | User should navigate to Products page | High |
| TC_LOGIN_002 | Login with invalid username | Enter invalid username and valid password; click Login | invalid_user / secret_sauce | Appropriate error message should appear | High |
| TC_LOGIN_003 | Login with invalid password | Enter valid username and invalid password; click Login | standard_user / wrong123 | Appropriate error message should appear | High |
| TC_LOGIN_004 | Login with both fields empty | Click Login without entering data | Empty fields | Required-field validation should appear | High |
| TC_LOGIN_005 | Login with username only | Enter username and click Login | standard_user / Empty | Password-required validation should appear | Medium |
| TC_LOGIN_006 | Login with password only | Enter password and click Login | Empty / secret_sauce | Username-required validation should appear | Medium |
| TC_LOGIN_007 | Verify password masking | Enter password in password field | secret_sauce | Password should be masked | Medium |
| TC_LOGIN_008 | Verify successful navigation | Login with valid credentials | standard_user / secret_sauce | Products page should be displayed | High |
| TC_LOGIN_009 | Login with locked user | Enter locked user credentials | locked_out_user / secret_sauce | Login should be blocked with an appropriate error message | High |

## 4. Test Execution Summary

| Metric | Result |
|---|---|
| Total Test Cases | 9 |
| Passed | Not Executed |
| Failed | Not Executed |
| Blocked | Not Executed |
| Not Executed | 9 |

## 5. Notes

- Test cases are designed for practice on the public SauceDemo demo application.
- Actual execution results will be updated after testing.
- No real customer or confidential company data is used.
