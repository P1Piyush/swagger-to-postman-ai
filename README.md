# ⚡ Swagger-to-Postman AI

Convert mundane Swagger/OpenAPI schemas into weaponized Postman Test Collections. 

This tool parses your API definitions and automatically generates boundary value tests, security probes (SQLi/XSS), and load test scripts within the Postman format.

## 🚀 Usage
```bash
python3 convert.py swagger.json
```
This generates a `postman_collection.json` file ready to be imported directly into Postman.

## 🛡️ Security Testing Included
- **Fuzzing Strings**: Automatically injects extremely long string payloads.
- **SQLi Checks**: Adds basic `' OR 1=1 --` probes to authentication endpoints.
