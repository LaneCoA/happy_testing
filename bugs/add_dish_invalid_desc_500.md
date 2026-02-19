# An internal server error is displayed when the user tries to add a dish sending an invalid description

**Description:**
An internal server error is displayed when the user sends the add request and uses an invalid description.

**Steps to reproduce:**
- Go to Postman
- Use POST method
- in the url add: localhost:300/api/dishes
- in the body add the following:
    {
  "name": "Fresas con Crema",
  "description": 123,
  "quickPrep": "",
  "prepTime": 10,
  "cookTime": 0,
  "calories": 1200,
  "steps": [
    "Lavar y picar las fresas en rebanadas pequeñas",
    "Agregar en un recipiente las fresas y una media crema Lala (bote estándar)",
    "Agregar un bote de crema suiza",
    "Agregar un bote de leche condensada (La Lechera)",
    "Mezclar todos los ingredientes",
    "Servir en un vaso y acompañar con crema batida"
  ]
}
- Send the request
- Validate an internal server error is displayed

**Expected Behavior:**
400 status code should be displayed instead an internal server error.

**Priority:**
Medium

**Validated on:**
-local
-iOS
-Postman

**Screenshots/Video:**
[link](https://drive.google.com/file/d/19TAIvGnSCj0n57ff19LdRz8Vuj8bSJUo/view?usp=drive_link)