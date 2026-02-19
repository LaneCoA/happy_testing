# A 403 error is displayed when the user tries to edit a nonexistent dish

**Description:**
Looks like there is a wrong validation when the user tries to edit a dish that doesn' exist.

**Steps to reproduce:**
- Go to Postman
- Use PUT method
- in the url add: localhost:300/api/dishes/8000
- Send the request
- Validate an internal server error is displayed

**Expected Behavior:**
404 status code should be displayed instead a "No authorizado" error since the credentials are correct

**Priority:**
Medium

**Validated on:**
-local
-iOS
-Postman

**Screenshots/Video:**
[link](https://drive.google.com/file/d/1BwV1MA0ezwiwPe1nFiDSZkZTZhkL8tGY/view?usp=sharing)