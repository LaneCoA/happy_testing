# An internal server error is displayed when the user doesn't send the body

**Description:**
Looks like there is a mising validation when the user doesn't send the email and password in the login request

**Steps to reproduce:**
- Go to Postman
- Use POST method
- in the url add: localhost:300/api/login
- Don't send body
- Send the request
- Validate an internal server error is displayed

**Expected Behavior:**
400 status code should be displayed since there is not clear message to the user

**Priority:**
Medium

**Validated on:**
-local
-iOS
-Postman

**Screenshots/Video:**
[link](https://drive.google.com/file/d/1JYDKeTyMQaVn03LwLPS04vjqviVmiVOp/view?usp=drive_link)