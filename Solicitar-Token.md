# `POST /token`
Para solicitar un token, debe hacer una solicitud `POST` con su usuario y contraseña al endpoint **https://api.fegora.com/token**

### HEADERS
|Header|Valor|Descipción|
|-----|-----|-----|
|Accept|application/json||
|Content-Type|application/x-www-form-urlencoded||

### BODY
|Header|Valor|Descipción|
|-----|-----|-----|
|`grant_type`|`password`|El método de autenticación|
|`username` |*{USUARIO}*|El usuario asignado. Por lo regular será el número de **NIT**|
|`password`|*{CONTRASEÑA}*|La constraseña asignada|
|`client_id`|`apiApp`|El tipo de client_id. Siempre va este valor|

Ejemplo:
```curl -X POST 
  https://api.fegora.com/token 
  -H 'Accept: application/json' 
  -H 'Content-Type: application/x-www-form-urlencoded' 
  -H 'Postman-Token: e5eb0e8e-c232-422d-8109-d3b1bf8121a0' 
  -H 'cache-control: no-cache' 
  -d 'grant_type=password&client_id=apiApp&username=25365421&password={contrasenia}'