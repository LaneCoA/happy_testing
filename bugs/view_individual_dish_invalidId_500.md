# An internal server error is displayed when the user tries to view a dish sending an invalid Id

**Description:**
An internal server error is displayed when the user sends the view request and uses an invalid Id.

**Steps to reproduce:**
- Go to Postman
- Use GET method
- in the url add: localhost:300/api/dishes/sdsf
- Send the request
- Validate an internal server error is displayed

**Expected Behavior:**
400 status code should be displayed since the id expected should be a number. 

**Priority:**
Medium

**Validated on:**
-local
-iOS
-Postman

**Screenshots/Video:**
[link](https://drive.google.com/file/d/1sChDbKcmA5h4xzX1bbh9rIv6DsjtJWgv/view?usp=drive_link)