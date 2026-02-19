# User is able to register a new user using an invalid email

**Description:**
A status 200 is displayed when the user sends the register request and uses an invalid email.

**Steps to reproduce:**
- Go to Postman
- Use POST method
- in the url add: localhost:300/api/register
- in the body add the following:
    {
    "firstName":"test",
    "lastName":"test",
    "email":"123",
    "nationality":"Mexicana",
    "phone":"6461234567",
    "password":"test"
    }
- Send the request
- Validate user is successfully registered

**Expected Behavior:**
400 status code should be displayed since the email should be in correct format 

**Priority:**
Medium

**Validated on:**
-local
-iOS
-Postman

**Screenshots/Video:**
[link](https://drive.google.com/file/d/1CT2QnEAZGByzMDVfqxYTrE8r2UtQ_Lpy/view?usp=drive_link)