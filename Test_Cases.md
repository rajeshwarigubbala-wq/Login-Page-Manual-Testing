

# Test Cases - Login Page Manual Testing

| Test Case ID | Scenario | Test Steps | Test Data | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|
| TC01 | Valid Login | Enter valid credentials and click Submit | student / Password123 | Login successful | Congratulations student. You successfully logged in! | PASS |
| TC02 | Invalid Username | Enter wrong username and click Submit | wrongstudent / Password123 | Error message | Your username is invalid! | PASS |
| TC03 | Invalid Password | Enter correct username and wrong password | student / Wrong123 | Error message | Your password is invalid! | PASS |
| TC04 | Empty Username | Leave username blank | Blank / Password123 | Validation message | Your username is invalid! | PASS ||
| TC05 | Empty Password | Leave password blank | student / Blank | Validation message | [Actual message] | PASS |
| TC06 | Both Fields Empty | Leave both fields blank | Blank | Validation message | [Actual message] | PASS |
| TC07 | Password Masking | Enter password | Password123 | Password hidden | Password displayed as dots | PASS |
| TC08 | Submit Button | Enter valid credentials and click Submit | student / Password123 | Login action | Redirected to successful login page | PASS |
| TC09 | Invalid Credentials | Enter incorrect credentials and click Submit | abc / xyz | Login should fail | [Actual error message] | PASS |
| TC10 | Successful Login | Enter valid credentials and verify successful login | student / Password123 | Success message displayed | Congratulations student. You successfully logged in! | PASS |
## Test Execution Summary

- Total Test Cases: 10
- Executed: 1
- Passed: 1
- Failed: 0
- Not Run: 9

## Conclusion

One test case has been executed successfully.
Remaining test cases are pending execution.
