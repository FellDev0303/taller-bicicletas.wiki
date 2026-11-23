Pruebas de la coleccion Usuarios: 
### Prueba 1: Crear usuario válido
**Qué valida:** el registro de un usuario con todos sus datos y que quede guardado en MongoDB.
**Petición:** POST `http://localhost:8080/UAO/apirest/usuarios/`
**Body:**
{
  "nombreCompleto": "Ana Pérez",
  "documento": "1130123456",
  "correo": "ana.perez@example.com",
  "telefono": "3001234567",
  "rol": "cliente",
  "direccion": "Calle 5 # 10-20"
}
**Resultado esperado:** 201 Created y el usuario con un `id` generado por MongoDB.
**Resultado obtenido:** 201 Created. 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/7e113a55-16d9-4524-ab5a-8241e9539e06" />

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/dd7b6dfe-4580-4355-ad40-96d8a69885c0" />


**Estado:** ✅

### Prueba 2: Listar usuarios
**Qué valida:** la consulta de todos los usuarios registrados.
**Petición:** GET `http://localhost:8080/UAO/apirest/usuarios/`
**Body:** ninguno
**Resultado esperado:** 200 OK y una lista de usuarios; cada uno con su `id` en texto.
**Resultado obtenido:** 200 OK. 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/f1710da9-e8f2-4d15-9e50-2872ae2200dc" />


**Estado:** ✅

### Prueba 3: Buscar usuario por id
**Qué valida:** la consulta de un usuario específico usando su identificador.
**Petición:** GET `http://localhost:8080/UAO/apirest/usuarios/{id}` (con el id de un usuario existente)
**Body:** ninguno
**Resultado esperado:** 200 OK y los datos del usuario cuyo id se envió.
**Resultado obtenido:** 200 OK. 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/7abcb53d-1f44-4f41-a3bf-cfc74b97655b" />


**Estado:** ✅

### Prueba 4: Crear usuario sin correo
**Qué valida:** que el sistema rechace un usuario al que le falta un dato obligatorio, antes de guardarlo.
**Petición:** POST `http://localhost:8080/UAO/apirest/usuarios/`
**Body:**
{
  "nombreCompleto": "Carlos Gómez",
  "documento": "111",
  "telefono": "3109876543",
  "rol": "cliente",
  "direccion": "Carrera 10 # 20-30"
}
**Resultado esperado:** 400 Bad Request, con un detalle que indica que el correo es obligatorio. El usuario no se guarda.
**Resultado obtenido:** 400 Bad Request. 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/46c62ff1-e56d-4524-b459-90c7fe5ac50f" />

**Estado:** ✅

### Prueba 5: Crear usuario con correo mal formado
**Qué valida:** que el sistema rechace un correo que no tiene formato válido, antes de guardarlo.
**Petición:** POST `http://localhost:8080/UAO/apirest/usuarios/`
**Body:**
{
  "nombreCompleto": "Carlos Gómez",
  "documento": "112",
  "correo": "esto-no-es-correo",
  "telefono": "3109876543",
  "rol": "cliente",
  "direccion": "Carrera 10 # 20-30"
}
**Resultado esperado:** 400 Bad Request, con un detalle que indica que el correo no tiene un formato válido. El usuario no se guarda.
**Resultado obtenido:** 400 Bad Request. 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/db9c23a5-c55c-4830-a6c6-843d67b8b628" />

**Estado:** ✅

### Prueba 6: Crear usuario con rol inventado
**Qué valida:** que el sistema acepte solo los roles definidos (cliente, técnico y coordinador) y rechace cualquier otro.
**Petición:** POST `http://localhost:8080/UAO/apirest/usuarios/`
**Body:**
{
  "nombreCompleto": "Carlos Gómez",
  "documento": "113",
  "correo": "carlos.gomez@example.com",
  "telefono": "3109876543",
  "rol": "gerente",
  "direccion": "Carrera 10 # 20-30"
}
**Resultado esperado:** 400 Bad Request, con un detalle que indica los roles permitidos. El usuario no se guarda.
**Resultado obtenido:** 400 Bad Request. 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/a2e5d875-2b7a-4b4c-a48b-64dcf5e6dfc5" />

**Estado:** ✅

### Prueba 7: Crear usuario con documento repetido
**Qué valida:** la regla de negocio que impide registrar dos usuarios con el mismo documento de identificación.
**Petición:** POST `http://localhost:8080/UAO/apirest/usuarios/`
**Body:**
{
  "nombreCompleto": "Otra Persona",
  "documento": "1130123456",
  "correo": "otra.persona@example.com",
  "telefono": "3112223344",
  "rol": "cliente",
  "direccion": "Avenida 3 # 4-50"
}
**Resultado esperado:** 409 Conflict, con un mensaje que indica que ya existe un usuario con ese documento. El usuario no se guarda.
**Resultado obtenido:** 409 Conflict. 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/f392574c-e89d-4830-ac23-3c57e262cb5d" />

**Estado:** ✅

### Prueba 8: Crear usuario con correo repetido
**Qué valida:** la regla de negocio que impide registrar dos usuarios con el mismo correo electrónico.
**Petición:** POST `http://localhost:8080/UAO/apirest/usuarios/`
**Body:**
{
  "nombreCompleto": "Otra Persona",
  "documento": "99999999",
  "correo": "ana.perez@example.com",
  "telefono": "3112223344",
  "rol": "cliente",
  "direccion": "Avenida 3 # 4-50"
}
**Resultado esperado:** 409 Conflict, con un mensaje que indica que ya existe un usuario con ese correo. El usuario no se guarda.
**Resultado obtenido:** 409 Conflict. 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/37f402a0-16f6-4f42-b3f6-77dd5976c12b" />

**Estado:** ✅

### Prueba 9: Buscar usuario con id inválido
**Qué valida:** que el sistema rechace con un error claro un identificador que no tiene el formato de MongoDB, en vez de fallar sin explicación.
**Petición:** GET `http://localhost:8080/UAO/apirest/usuarios/abc`
**Body:** ninguno
**Resultado esperado:** 400 Bad Request, con un mensaje que indica que el id no tiene un formato válido.
**Resultado obtenido:** 400 Bad Request. 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/dce53117-84eb-4f3f-83cd-a3b517d51c75" />

**Estado:** ✅

### Prueba 10: Buscar usuario que no existe
**Qué valida:** que el sistema responda con un error claro cuando se consulta un usuario con un id válido que no está registrado.
**Petición:** GET `http://localhost:8080/UAO/apirest/usuarios/000000000000000000000000`
**Body:** ninguno
**Resultado esperado:** 404 Not Found, con un mensaje que indica que no existe un usuario con ese id.
**Resultado obtenido:** 404 Not Found. 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/bebe95fc-b338-4f7a-9676-e7bd9bc4123e" />

**Estado:** ✅

Pruebas de la coleccion Bicicletas: