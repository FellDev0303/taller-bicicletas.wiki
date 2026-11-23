Pruebas de la coleccion Usuarios: 
### Prueba 1: Crear usuario válido
**Qué valida:** el registro de un usuario con todos sus datos y que quede guardado en MongoDB.
**Petición:** POST `http://localhost:8080/UAO/apirest/usuarios/`
**Body:**
```json
{
  "nombreCompleto": "Ana Pérez",
  "documento": "1130123456",
  "correo": "ana.perez@example.com",
  "telefono": "3001234567",
  "rol": "cliente",
  "direccion": "Calle 5 # 10-20"
}
```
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
```json
{
  "nombreCompleto": "Carlos Gómez",
  "documento": "111",
  "telefono": "3109876543",
  "rol": "cliente",
  "direccion": "Carrera 10 # 20-30"
}
```
**Resultado esperado:** 400 Bad Request, con un detalle que indica que el correo es obligatorio. El usuario no se guarda.
**Resultado obtenido:** 400 Bad Request. 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/46c62ff1-e56d-4524-b459-90c7fe5ac50f" />

**Estado:** ✅

### Prueba 5: Crear usuario con correo mal formado
**Qué valida:** que el sistema rechace un correo que no tiene formato válido, antes de guardarlo.
**Petición:** POST `http://localhost:8080/UAO/apirest/usuarios/`
**Body:**
```json
{
  "nombreCompleto": "Carlos Gómez",
  "documento": "112",
  "correo": "esto-no-es-correo",
  "telefono": "3109876543",
  "rol": "cliente",
  "direccion": "Carrera 10 # 20-30"
}
```
**Resultado esperado:** 400 Bad Request, con un detalle que indica que el correo no tiene un formato válido. El usuario no se guarda.
**Resultado obtenido:** 400 Bad Request. 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/db9c23a5-c55c-4830-a6c6-843d67b8b628" />

**Estado:** ✅

### Prueba 6: Crear usuario con rol inventado
**Qué valida:** que el sistema acepte solo los roles definidos (cliente, técnico y coordinador) y rechace cualquier otro.
**Petición:** POST `http://localhost:8080/UAO/apirest/usuarios/`
**Body:**
```json
{
  "nombreCompleto": "Carlos Gómez",
  "documento": "113",
  "correo": "carlos.gomez@example.com",
  "telefono": "3109876543",
  "rol": "gerente",
  "direccion": "Carrera 10 # 20-30"
}
```
**Resultado esperado:** 400 Bad Request, con un detalle que indica los roles permitidos. El usuario no se guarda.
**Resultado obtenido:** 400 Bad Request. 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/a2e5d875-2b7a-4b4c-a48b-64dcf5e6dfc5" />

**Estado:** ✅

### Prueba 7: Crear usuario con documento repetido
**Qué valida:** la regla de negocio que impide registrar dos usuarios con el mismo documento de identificación.
**Petición:** POST `http://localhost:8080/UAO/apirest/usuarios/`
**Body:**
```json
{
  "nombreCompleto": "Otra Persona",
  "documento": "1130123456",
  "correo": "otra.persona@example.com",
  "telefono": "3112223344",
  "rol": "cliente",
  "direccion": "Avenida 3 # 4-50"
}
```
**Resultado esperado:** 409 Conflict, con un mensaje que indica que ya existe un usuario con ese documento. El usuario no se guarda.
**Resultado obtenido:** 409 Conflict. 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/f392574c-e89d-4830-ac23-3c57e262cb5d" />

**Estado:** ✅

### Prueba 8: Crear usuario con correo repetido
**Qué valida:** la regla de negocio que impide registrar dos usuarios con el mismo correo electrónico.
**Petición:** POST `http://localhost:8080/UAO/apirest/usuarios/`
**Body:**
```json
{
  "nombreCompleto": "Otra Persona",
  "documento": "99999999",
  "correo": "ana.perez@example.com",
  "telefono": "3112223344",
  "rol": "cliente",
  "direccion": "Avenida 3 # 4-50"
}
```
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

### Pruebas de la colección Bicicletas:

### Pruebas de la colección Repuestos:
### Prueba 1: Crear repuesto válido
**Qué valida:** el registro de un repuesto con todos sus datos y que quede guardado en MongoDB.
**Petición:** POST `http://localhost:8080/UAO/apirest/repuestos/`
**Body:**
```json
{
  "nombre": "Cadena 11 velocidades",
  "especificaciones": "Compatible con transmisión Shimano 11v, 116 eslabones",
  "precio": 85000
}
```
**Resultado esperado:** 201 Created y el repuesto con un `id` generado por MongoDB.
**Resultado obtenido:** 201 Created.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/5c498a1f-3d32-4714-8130-06320fb03e4b" />

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/62f80b7e-29a5-43d3-9f77-cf953016dc5d" />


**Estado:** ✅

### Prueba 2: Listar repuestos
**Qué valida:** la consulta de todos los repuestos registrados.
**Petición:** GET `http://localhost:8080/UAO/apirest/repuestos/`
**Body:** ninguno
**Resultado esperado:** 200 OK y una lista de repuestos; cada uno con su `id` en texto.
**Resultado obtenido:** 200 OK.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/d196add6-a601-4a93-b376-55c650ad05e7" />


**Estado:** ✅

### Prueba 3: Buscar repuesto por id
**Qué valida:** la consulta de un repuesto específico usando su identificador.
**Petición:** GET `http://localhost:8080/UAO/apirest/repuestos/{id}` (con el id de un repuesto existente)
**Body:** ninguno
**Resultado esperado:** 200 OK y los datos del repuesto cuyo id se envió.
**Resultado obtenido:** 200 OK.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/5960eb1d-74f7-4a30-807f-a1012b6be94d" />

### Prueba 4: Crear repuesto sin nombre
**Qué valida:** que el sistema rechace un repuesto al que le falta un dato obligatorio, antes de guardarlo.
**Petición:** POST `http://localhost:8080/UAO/apirest/repuestos/`
**Body:**
```json
{
  "especificaciones": "Compatible con transmisión Shimano 11v, 116 eslabones",
  "precio": 85000
}
```
**Resultado esperado:** 400 Bad Request, con un detalle que indica que el nombre es obligatorio. El repuesto no se guarda.
**Resultado obtenido:** 400 Bad Request.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/550cb686-9648-45fc-9661-e6c1ae68af08" />


**Estado:** ✅

### Prueba 5: Crear repuesto con precio negativo
**Qué valida:** que el sistema rechace un precio que no sea mayor que cero.
**Petición:** POST `http://localhost:8080/UAO/apirest/repuestos/`
**Body:**
```json
{
  "nombre": "Cadena 11 velocidades",
  "especificaciones": "Compatible con transmisión Shimano 11v, 116 eslabones",
  "precio": -500
}
```
**Resultado esperado:** 400 Bad Request, con un detalle que indica que el precio debe ser mayor que cero. El repuesto no se guarda.
**Resultado obtenido:** 400 Bad Request.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/c5170fb1-2198-457d-818d-cad61d4b8e51" />


**Estado:** ✅

### Prueba 6: Actualizar repuesto
**Qué valida:** la modificación de los datos de un repuesto existente (cambios del catálogo).
**Petición:** PUT `http://localhost:8080/UAO/apirest/repuestos/{id}` (con el id de un repuesto existente)
**Body:**
```json
{
  "nombre": "Cadena 11 velocidades reforzada",
  "especificaciones": "Compatible con transmisión Shimano 11v, 116 eslabones, tratamiento anticorrosión",
  "precio": 95000
}
```
**Resultado esperado:** 200 OK y el repuesto con los datos nuevos y el mismo `id`. Al consultarlo de nuevo con GET, se ven los cambios.
**Resultado obtenido:** 200 OK.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/e1be6011-b2aa-4af3-959d-83d6e351faed" />


**Estado:** ✅

### Prueba 7: Buscar repuesto con id inválido
**Qué valida:** que el sistema rechace con un error claro un identificador que no tiene el formato de MongoDB.
**Petición:** GET `http://localhost:8080/UAO/apirest/repuestos/abc`
**Body:** ninguno
**Resultado esperado:** 400 Bad Request, con un mensaje que indica que el id no tiene un formato válido.
**Resultado obtenido:** 400 Bad Request.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/f729e1a4-f43a-4dc1-ad6d-cc03b82f1b7e" />


**Estado:** ✅

### Prueba 8: Buscar repuesto que no existe
**Qué valida:** que el sistema responda con un error claro cuando se consulta un repuesto con un id válido que no está registrado.
**Petición:** GET `http://localhost:8080/UAO/apirest/repuestos/000000000000000000000000`
**Body:** ninguno
**Resultado esperado:** 404 Not Found, con un mensaje que indica que no existe un repuesto con ese id.
**Resultado obtenido:** 404 Not Found.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/58ee7cb2-e0e6-4e3d-aa5a-3716c26748db" />

**Estado:** ✅

### Prueba 9: Actualizar repuesto que no existe
**Qué valida:** que no se pueda modificar un repuesto que no está registrado.
**Petición:** PUT `http://localhost:8080/UAO/apirest/repuestos/000000000000000000000000`
**Body:**
```json
{
  "nombre": "Cadena 11 velocidades reforzada",
  "especificaciones": "Compatible con transmisión Shimano 11v, 116 eslabones, tratamiento anticorrosión",
  "precio": 95000
}
```
**Resultado esperado:** 404 Not Found, con un mensaje que indica que no existe un repuesto con ese id.
**Resultado obtenido:** 404 Not Found.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/47704a4f-9df8-4e44-9a70-13f6226e68fe" />


**Estado:** ✅

###Pruebas de la colección Servicios:

### Prueba 1: Crear servicio válido (con tareas habituales)
**Qué valida:** el registro de un servicio del catálogo con su documento embebido de tareas habituales.
**Petición:** POST `http://localhost:8080/UAO/apirest/servicios/`
**Body:**
```json
{
  "nombre": "Ajuste de frenos",
  "categoria": "frenos",
  "descripcion": "Revisión y ajuste del sistema de frenos",
  "duracionEstimada": 1.5,
  "precioReferencia": 35000,
  "tareasHabituales": [
    {
      "nombre": "Revisar pastillas",
      "descripcion": "Verificar el desgaste de las pastillas"
    },
    {
      "nombre": "Ajustar calibres",
      "descripcion": "Alinear y ajustar los calibres"
    }
  ],
  "recomendacionesGenerales": "Revisar los frenos cada 3 meses"
}
```
**Resultado esperado:** 201 Created y el servicio con un `id` generado por MongoDB y su lista de tareas.
**Resultado obtenido:** 201 Created.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/637d5597-368d-4510-96e5-2fb018ac61dc" />

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/f7fb68cb-0a86-4235-8ccf-91ae562c420f" />


### Prueba 2: Crear servicio válido (sin tareas ni recomendaciones)
**Qué valida:** que los campos opcionales (`tareasHabituales` y `recomendacionesGenerales`) puedan omitirse.
**Petición:** POST `http://localhost:8080/UAO/apirest/servicios/`
**Body:**
```json
{
  "nombre": "Mantenimiento de transmisión",
  "categoria": "transmision",
  "descripcion": "Limpieza y lubricación de la transmisión",
  "duracionEstimada": 2,
  "precioReferencia": 45000
}
```
**Resultado esperado:** 201 Created y el servicio con una lista de tareas vacía.
**Resultado obtenido:** 201 Created.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/727fb749-049c-4ea9-97d1-281cef61a197" />
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/9f739885-6eff-472a-bc21-5e068a6a0976" />

**Estado:** ✅

### Prueba 3: Listar servicios
**Qué valida:** la consulta de todo el catálogo de servicios.
**Petición:** GET `http://localhost:8080/UAO/apirest/servicios/`
**Body:** ninguno
**Resultado esperado:** 200 OK y una lista con los servicios creados en las pruebas 20 y 21.
**Resultado obtenido:** 200 OK.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/941cdee2-ac34-4bed-83f9-bfc939616567" />


**Estado:** ✅

### Prueba 4: Filtrar servicios por categoría
**Qué valida:** la consulta del catálogo por categoría.
**Petición:** GET `http://localhost:8080/UAO/apirest/servicios/?categoria=frenos`
**Body:** ninguno
**Resultado esperado:** 200 OK y una lista con únicamente los servicios de la categoría `frenos` (el de la prueba 20, y no el de la 21).
**Resultado obtenido:** 200 OK.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/1e24d38d-b259-4ca0-b1cb-4fda53de4944" />


**Estado:** ✅

### Prueba 5: Buscar servicio por id
**Qué valida:** la consulta de un servicio específico usando su identificador.
**Petición:** GET `http://localhost:8080/UAO/apirest/servicios/{id}` (con el id de un servicio existente)
**Body:** ninguno
**Resultado esperado:** 200 OK y los datos del servicio cuyo id se envió, con sus tareas habituales.
**Resultado obtenido:** 200 OK.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/31b01f1f-029f-4067-81a5-b0bbadb89ad5" />


**Estado:** ✅

### Prueba 6: Crear servicio con categoría inventada
**Qué valida:** que el sistema acepte solo las categorías del catálogo (mantenimiento preventivo, frenos, transmisión, ruedas, suspensión y componentes eléctricos).
**Petición:** POST `http://localhost:8080/UAO/apirest/servicios/`
**Body:**
```json
{
  "nombre": "Pintura de cuadro",
  "categoria": "pintura",
  "descripcion": "Pintura completa del cuadro",
  "duracionEstimada": 3,
  "precioReferencia": 120000
}
```
**Resultado esperado:** 400 Bad Request, con un detalle que indica las categorías permitidas. El servicio no se guarda.
**Resultado obtenido:** 400 Bad Request.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/c203b186-ecc7-4602-8eef-2a3ce98a0e1a" />


**Estado:** ✅

### Prueba 7: Crear servicio con una tarea sin nombre
**Qué valida:** que también se validen los datos del documento embebido (cada tarea habitual).
**Petición:** POST `http://localhost:8080/UAO/apirest/servicios/`
**Body:**
```json
{
  "nombre": "Ajuste de frenos",
  "categoria": "frenos",
  "descripcion": "Revisión y ajuste del sistema de frenos",
  "duracionEstimada": 1.5,
  "precioReferencia": 35000,
  "tareasHabituales": [
    {
      "descripcion": "Verificar el desgaste de las pastillas"
    }
  ]
}
```
**Resultado esperado:** 400 Bad Request, con un detalle que indica que el nombre de la tarea es obligatorio (el campo aparece como `tareasHabituales[0].nombre`). El servicio no se guarda.
**Resultado obtenido:** 400 Bad Request.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/037769c8-0511-455b-9641-4489f4e004dc" />


**Estado:** ✅

### Prueba 8: Crear servicio con duración en cero
**Qué valida:** que la duración estimada deba ser mayor que cero.
**Petición:** POST `http://localhost:8080/UAO/apirest/servicios/`
**Body:**
```json
{
  "nombre": "Ajuste de frenos",
  "categoria": "frenos",
  "descripcion": "Revisión y ajuste del sistema de frenos",
  "duracionEstimada": 0,
  "precioReferencia": 35000
}
```
**Resultado esperado:** 400 Bad Request, con un detalle que indica que la duración estimada debe ser mayor que cero. El servicio no se guarda.
**Resultado obtenido:** 400 Bad Request.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/adaa60b4-1aa7-470a-ba6c-7a61e3af3de1" />


**Estado:** ✅

### Prueba 9: Actualizar servicio
**Qué valida:** la modificación de un servicio del catálogo (los valores del catálogo son de referencia y pueden cambiar).
**Petición:** PUT `http://localhost:8080/UAO/apirest/servicios/{id}` (con el id de un servicio existente)
**Body:**
```json
{
  "nombre": "Ajuste completo de frenos",
  "categoria": "frenos",
  "descripcion": "Revisión, ajuste y purga del sistema de frenos",
  "duracionEstimada": 2,
  "precioReferencia": 45000,
  "tareasHabituales": [
    {
      "nombre": "Purgar líquido",
      "descripcion": "Cambiar el líquido de frenos"
    }
  ],
  "recomendacionesGenerales": "Revisar los frenos cada 3 meses"
}
```
**Resultado esperado:** 200 OK y el servicio con los datos nuevos y el mismo `id`. Al consultarlo de nuevo con GET, se ven los cambios.
**Resultado obtenido:** 200 OK.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/ed8cbd13-4f80-4275-bf25-091a5e8d074a" />
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/f2348886-b22b-433c-b12b-f1938d0e1c05" />

**Estado:** ✅

### Prueba 10: Buscar servicio con id inválido
**Qué valida:** que el sistema rechace con un error claro un identificador que no tiene el formato de MongoDB.
**Petición:** GET `http://localhost:8080/UAO/apirest/servicios/abc`
**Body:** ninguno
**Resultado esperado:** 400 Bad Request, con un mensaje que indica que el id no tiene un formato válido.
**Resultado obtenido:** 400 Bad Request.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/4b14d866-c814-4e56-a369-fe6be1f58f97" />


**Estado:** ✅

### Prueba 11: Buscar servicio que no existe
**Qué valida:** que el sistema responda con un error claro cuando se consulta un servicio con un id válido que no está registrado.
**Petición:** GET `http://localhost:8080/UAO/apirest/servicios/000000000000000000000000`
**Body:** ninguno
**Resultado esperado:** 404 Not Found, con un mensaje que indica que no existe un servicio con ese id.
**Resultado obtenido:** 404 Not Found.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/6a84783a-0ccd-471e-883b-f5521ce4d819" />


**Estado:** ✅