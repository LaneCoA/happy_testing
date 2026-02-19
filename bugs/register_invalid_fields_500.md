# An internal server error is displayed when the user tries to add a new user using invalid fields

**Description:**
An internal server error is displayed when the user sends the register request and sends the fields in number format.

**Steps to reproduce:**
- Go to Postman
- Use POST method
- in the url add: localhost:300/api/register
- in the body add the following:
    {
    "firstName":"test",
    "lastName":"test",
    "email":"123@test.com",
    "nationality":"Mexicana",
    "phone":"6461234567",
    "password":123
    }
- Send the request
- Validate an internal server error is displayed
- same error is displayed if all fields are sent as number

**Expected Behavior:**
400 status code should be displayed since the password field should be in correct format 

**Priority:**
Medium

**Validated on:**
-local
-iOS
-Postman

**Screenshots/Video:**
[link](https://drive.google.com/file/d/1zdVwkC7MXe22JPxfpahmHeNBYS1NNv74/view?usp=sharing)