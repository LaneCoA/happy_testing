# An internal server error is displayed when the user tries to delete a nonexistent dish

**Description:**
Looks like there is a wrong validation when the user tries to delete a dish that doesn' exist.

**Steps to reproduce:**
- Go to Postman
- Use DELETE method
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
[link](https://drive.google.com/file/d/1rvuzWA2v2sQlf7Tl4aLWSVlbLhSvmlh0/view?usp=sharing)