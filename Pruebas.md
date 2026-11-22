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
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/43045df4-d179-4656-a96f-dae901c8fc0d" />

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/68b950f2-b7c2-4c6d-93b0-c3ad691efbd3" />

**Estado:** ✅

### Prueba 2: Listar usuarios
**Qué valida:** la consulta de todos los usuarios registrados.
**Petición:** GET `http://localhost:8080/UAO/apirest/usuarios/`
**Body:** ninguno
**Resultado esperado:** 200 OK y una lista de usuarios; cada uno con su `id` en texto.
**Resultado obtenido:** 200 OK. 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/e6d3fe05-361f-4a4d-b1f6-135868f7c8c9" />

**Estado:** ✅

### Prueba 3: Buscar usuario por id
**Qué valida:** la consulta de un usuario específico usando su identificador.
**Petición:** GET `http://localhost:8080/UAO/apirest/usuarios/{id}` (con el id de un usuario existente)
**Body:** ninguno
**Resultado esperado:** 200 OK y los datos del usuario cuyo id se envió.
**Resultado obtenido:** 200 OK. 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/ee91fc6e-87b9-4434-87cd-d69d02c580ca" />

**Estado:** ✅

