# How to run the API tests
cd tests/api_tests

# Run the happy path:
newman run nutri_app_collection.postman_collection.json -e local.postman_environment.json

# Run sad path
newman run nutriapp_edge_cases.postman_collection.json -e local.postman_environment.json

# run collection for register flow
newman run register_collection.postman_collection.json -e local.postman_environment.json

# Generate the report
newman run nutri_app_collection.postman_collection.json -e local.postman_environment.json -r htmlextra --reporter-htmlextra-export reporte.html