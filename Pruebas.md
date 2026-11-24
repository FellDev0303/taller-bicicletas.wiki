### Pruebas de la coleccion Usuarios: 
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

### Prueba 1: Registrar bicicleta eléctrica correctamente
**Qué valida:** que el sistema permita registrar una bicicleta eléctrica cuando se proporcionan todos los datos obligatorios y las características específicas de este tipo de bicicleta, incluyendo la información de la batería y el motor.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "6b03a6a061db348cba15bdce",
  "marca": "Specialized",
  "modelo": "Turbo Vado",
  "tipo": "electrica",
  "color": "negro",
  "numeroSerie": "SN-12345",
  "caracteristicas": {
    "tamanoMarco": "M",
    "material": "aluminio",
    "tamanoRueda": "28",
    "tipoFrenos": "disco hidráulico",
    "transmision": "1x11",
    "bateria": { 
        "capacidadWh": 604.0,
        "voltajeV": 36.0 },
    "motor": { 
        "tipo": "central", 
        "potenciaW": 250 
    }
  }
}
```
**Resultado esperado:** 201 Created. La bicicleta debe registrarse correctamente y quedar asociada al propietario indicado.
**Resultado obtenido:** 201 Created. La bicicleta eléctrica se registró correctamente y la respuesta coincidió con el resultado esperado.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/63d8a2a8-ca37-4491-a286-19cb6348e2cc" />
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/7228b685-b104-46a0-b4d8-fc81c2c3c57a" />
**Estado:** ✅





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

### Pruebas de la colección Servicios:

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

### Pruebas de la colección Citas:

### Prueba 1: Solicitar cita válida (con servicios de interés)
**Qué valida:** que un cliente pueda solicitar una cita para su bicicleta, indicando los problemas observados y los servicios de su interés.
**Petición:** POST `http://localhost:8080/UAO/apirest/citas/`
**Body:**
```json
{
  "clienteId": "ID_CLIENTE",
  "bicicletaId": "ID_BICICLETA",
  "fechaHora": "2026-12-10T10:00:00",
  "motivo": "Mantenimiento preventivo",
  "problemasObservados": "Los frenos hacen ruido al frenar",
  "serviciosInteres": ["ID_SERVICIO"]
}
```
**Resultado esperado:** 201 Created y la cita con un `id` generado por MongoDB, en estado `solicitada` y con el servicio de interés indicado.
**Resultado obtenido:** 201 Created.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/7b244c27-f7e7-4222-80e1-2bf9aa57fc3d" />

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/ef86782f-5b16-4972-a180-c0d9d41687bb" />


**Estado:** ✅

### Prueba 2: Solicitar cita válida (sin servicios ni problemas observados)
**Qué valida:** que los campos opcionales (`problemasObservados` y `serviciosInteres`) puedan omitirse, y que la misma bicicleta pueda tener otra cita en un horario distinto.
**Petición:** POST `http://localhost:8080/UAO/apirest/citas/`
**Body:**
```json
{
  "clienteId": "ID_CLIENTE",
  "bicicletaId": "ID_BICICLETA",
  "fechaHora": "2026-12-11T09:00:00",
  "motivo": "Revisión general"
}
```
**Resultado esperado:** 201 Created y la cita en estado `solicitada`, con la lista de servicios de interés vacía.
**Resultado obtenido:** 201 Created.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/124642ae-ce0c-450e-8cbf-b1ff0069d293" />

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/f1de5a6f-9530-4a9c-912c-3a1c89061590" />



**Estado:** ✅

### Prueba 3: Listar citas
**Qué valida:** la consulta de todas las citas registradas.
**Petición:** GET `http://localhost:8080/UAO/apirest/citas/`
**Body:** ninguno
**Resultado esperado:** 200 OK y una lista con las citas creadas en las pruebas 31 y 32.
**Resultado obtenido:** 200 OK.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/f9c78d8e-e6e9-49c3-af88-2d3e9370fe89" />


**Estado:** ✅

### Prueba 4: Filtrar citas por cliente
**Qué valida:** la consulta de las citas de un cliente específico.
**Petición:** GET `http://localhost:8080/UAO/apirest/citas/?clienteId=ID_CLIENTE`
**Body:** ninguno
**Resultado esperado:** 200 OK y una lista con únicamente las citas del cliente indicado.
**Resultado obtenido:** 200 OK.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/1584be27-9ef6-493e-b39c-3ecf18bbf166" />


**Estado:** ✅

### Prueba 5: Filtrar citas por estado
**Qué valida:** la consulta de las citas según su estado.
**Petición:** GET `http://localhost:8080/UAO/apirest/citas/?estado=solicitada`
**Body:** ninguno
**Resultado esperado:** 200 OK y una lista con únicamente las citas en estado `solicitada`.
**Resultado obtenido:** 200 OK.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/31073651-b2d8-4dc1-b809-1e4d025bdfbf" />


**Estado:** ✅

### Prueba 6: Buscar cita por id
**Qué valida:** la consulta de una cita específica usando su identificador.
**Petición:** GET `http://localhost:8080/UAO/apirest/citas/{idCita31}` (con el id de una cita existente)
**Body:** ninguno
**Resultado esperado:** 200 OK y los datos de la cita cuyo id se envió.
**Resultado obtenido:** 200 OK.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/5152d0ff-acce-43af-adb7-05f5db87cd58" />


**Estado:** ✅

### Prueba 7: Solicitar cita sin motivo
**Qué valida:** que el sistema rechace una cita a la que le falta un dato obligatorio, antes de guardarla.
**Petición:** POST `http://localhost:8080/UAO/apirest/citas/`
**Body:**
```json
{
  "clienteId": "ID_CLIENTE",
  "bicicletaId": "ID_BICICLETA",
  "fechaHora": "2026-12-15T10:00:00"
}
```
**Resultado esperado:** 400 Bad Request, con un detalle que indica que el motivo de la visita es obligatorio. La cita no se guarda.
**Resultado obtenido:** 400 Bad Request.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/9fd0f016-d8ac-496f-9360-416885ab9182" />


**Estado:** ✅

### Prueba 8: Solicitar cita con fecha pasada
**Qué valida:** que no se puedan solicitar citas en una fecha que ya pasó.
**Petición:** POST `http://localhost:8080/UAO/apirest/citas/`
**Body:**
```json
{
  "clienteId": "ID_CLIENTE",
  "bicicletaId": "ID_BICICLETA",
  "fechaHora": "2025-01-10T10:00:00",
  "motivo": "Mantenimiento preventivo"
}
```
**Resultado esperado:** 400 Bad Request, con un detalle que indica que la fecha y hora deben ser futuras. La cita no se guarda.
**Resultado obtenido:** 400 Bad Request.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/618b2a83-9bec-4302-a3d7-9e166a252c16" />


**Estado:** ✅

### Prueba 9: Solicitar cita con un usuario que no es cliente
**Qué valida:** que solo los usuarios con rol cliente puedan solicitar citas.
**Petición:** POST `http://localhost:8080/UAO/apirest/citas/`
**Body:**
```json
{
  "clienteId": "ID_COORDINADOR",
  "bicicletaId": "ID_BICICLETA",
  "fechaHora": "2026-12-15T10:00:00",
  "motivo": "Mantenimiento preventivo"
}
```
**Resultado esperado:** 400 Bad Request, con un mensaje que indica que el usuario no tiene el rol cliente. La cita no se guarda.
**Resultado obtenido:** 400 Bad Request.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/cb18b086-598a-4f8f-9806-e9741e226aa8" />


**Estado:** ✅

### Prueba 10: Solicitar cita con una bicicleta de otro cliente
**Qué valida:** que un cliente solo pueda solicitar citas para sus propias bicicletas.
**Petición:** POST `http://localhost:8080/UAO/apirest/citas/`
**Body:**
```json
{
  "clienteId": "ID_OTRO_CLIENTE",
  "bicicletaId": "ID_BICICLETA",
  "fechaHora": "2026-12-15T10:00:00",
  "motivo": "Mantenimiento preventivo"
}
```
**Resultado esperado:** 400 Bad Request, con un mensaje que indica que la bicicleta no pertenece al cliente indicado. La cita no se guarda.
**Resultado obtenido:** 400 Bad Request.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/331a33e2-27eb-42f1-8bcb-f00e890471eb" />


**Estado:** ✅

### Prueba 11: Solicitar cita con un servicio inexistente
**Qué valida:** que los servicios de interés indicados existan en el catálogo.
**Petición:** POST `http://localhost:8080/UAO/apirest/citas/`
**Body:**
```json
{
  "clienteId": "ID_CLIENTE",
  "bicicletaId": "ID_BICICLETA",
  "fechaHora": "2026-12-15T10:00:00",
  "motivo": "Mantenimiento preventivo",
  "serviciosInteres": ["000000000000000000000000"]
}
```
**Resultado esperado:** 404 Not Found, con un mensaje que indica que no existe un servicio con ese id. La cita no se guarda.
**Resultado obtenido:** 404 Not Found.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/a4587cdf-5811-4122-bff8-bf6ff82bbf14" />


**Estado:** ✅

### Prueba 12: Solicitar cita en un horario ya ocupado
**Qué valida:** la regla de negocio que impide tener citas activas duplicadas para una misma bicicleta en el mismo horario.
**Petición:** POST `http://localhost:8080/UAO/apirest/citas/`
**Body:**
```json
{
  "clienteId": "ID_CLIENTE",
  "bicicletaId": "ID_BICICLETA",
  "fechaHora": "2026-12-10T10:00:00",
  "motivo": "Otra revisión"
}
```
**Resultado esperado:** 409 Conflict, con un mensaje que indica que la bicicleta ya tiene una cita activa en ese horario. La cita no se guarda.
**Resultado obtenido:** 409 Conflict.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/d84ba623-1598-4c30-84b1-6572962d27a9" />


**Estado:** ✅

### Prueba 13: Buscar cita con id inválido
**Qué valida:** que el sistema rechace con un error claro un identificador que no tiene el formato de MongoDB.
**Petición:** GET `http://localhost:8080/UAO/apirest/citas/abc`
**Body:** ninguno
**Resultado esperado:** 400 Bad Request, con un mensaje que indica que el id no tiene un formato válido.
**Resultado obtenido:** 400 Bad Request.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/8153401b-a8c7-42ae-a58b-41487a0d8c94" />

**Estado:** ✅

### Prueba 14: Buscar cita que no existe
**Qué valida:** que el sistema responda con un error claro cuando se consulta una cita con un id válido que no está registrada.
**Petición:** GET `http://localhost:8080/UAO/apirest/citas/000000000000000000000000`
**Body:** ninguno
**Resultado esperado:** 404 Not Found, con un mensaje que indica que no existe una cita con ese id.
**Resultado obtenido:** 404 Not Found.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/19610951-3529-4549-9e02-ec7bb80dc86b" />


**Estado:** ✅

### Prueba 15: Confirmar cita
**Qué valida:** que el coordinador pueda confirmar la disponibilidad de una cita solicitada.
**Petición:** PUT `http://localhost:8080/UAO/apirest/citas/{idCita31}/confirmar`
**Body:**
```json
{
  "coordinadorId": "ID_COORDINADOR"
}
```
**Resultado esperado:** 200 OK y la cita con estado `confirmada`.
**Resultado obtenido:** 200 OK.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/6c3375db-e0de-4a48-be09-0082eadaff93" />


**Estado:** ✅

### Prueba 16: Confirmar una cita ya confirmada
**Qué valida:** que solo se pueda confirmar una cita que esté en estado solicitada.
**Petición:** PUT `http://localhost:8080/UAO/apirest/citas/{idCita31}/confirmar`
**Body:**
```json
{
  "coordinadorId": "ID_COORDINADOR"
}
```
**Resultado esperado:** 409 Conflict, con un mensaje que indica que solo se puede confirmar una cita en estado solicitada. La cita no cambia.
**Resultado obtenido:** 409 Conflict.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/b82b02cf-05ab-4170-b316-5227e8e747ad" />


**Estado:** ✅

### Prueba 17: Confirmar cita con un usuario que no es coordinador
**Qué valida:** que solo los usuarios con rol coordinador puedan confirmar citas.
**Petición:** PUT `http://localhost:8080/UAO/apirest/citas/{idCita32}/confirmar`
**Body:**
```json
{
  "coordinadorId": "ID_CLIENTE"
}
```
**Resultado esperado:** 400 Bad Request, con un mensaje que indica que el usuario no tiene el rol coordinador. La cita sigue en estado `solicitada`.
**Resultado obtenido:** 400 Bad Request.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/384018a0-21af-4ba0-8616-6ce1ef12a513" />


**Estado:** ✅

### Prueba 18: Reprogramar cita
**Qué valida:** que el coordinador pueda modificar el horario de una cita dejando una observación sobre el cambio.
**Petición:** PUT `http://localhost:8080/UAO/apirest/citas/{idCita31}/reprogramar`
**Body:**
```json
{
  "coordinadorId": "ID_COORDINADOR",
  "nuevaFechaHora": "2026-12-12T15:00:00",
  "observacion": "Se mueve la cita por disponibilidad del taller"
}
```
**Resultado esperado:** 200 OK y la cita con la nueva fecha y hora, la observación del cambio y el mismo estado (`confirmada`).
**Resultado obtenido:** 200 OK.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/f024d0a9-3a4a-41ae-88fc-bc001cd11835" />


**Estado:** ✅

### Prueba 19: Reprogramar cita a un horario ocupado
**Qué valida:** que al reprogramar tampoco se puedan generar citas activas duplicadas para la misma bicicleta en el mismo horario.
**Petición:** PUT `http://localhost:8080/UAO/apirest/citas/{idCita32}/reprogramar`
**Body:**
```json
{
  "coordinadorId": "ID_COORDINADOR",
  "nuevaFechaHora": "2026-12-12T15:00:00",
  "observacion": "Se intenta mover al horario de la otra cita"
}
```
**Resultado esperado:** 409 Conflict, con un mensaje que indica que la bicicleta ya tiene una cita activa en ese horario. La cita no cambia.
**Resultado obtenido:** 409 Conflict.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/0f1b9188-a97c-4628-b4f2-d0f0da9eb7b5" />


**Estado:** ✅

### Prueba 20: Cancelar cita
**Qué valida:** que el cliente de la cita pueda cancelarla, dejando el motivo.
**Petición:** PUT `http://localhost:8080/UAO/apirest/citas/{idCita32}/cancelar`
**Body:**
```json
{
  "usuarioId": "ID_CLIENTE",
  "observacion": "El cliente no puede asistir"
}
```
**Resultado esperado:** 200 OK y la cita con estado `cancelada` y el motivo en la observación del cambio.
**Resultado obtenido:** 200 OK.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/87c9dee2-d2e6-406f-9dfe-3ad66cf385b0" />


**Estado:** ✅

### Prueba 21: Cancelar una cita ya cancelada
**Qué valida:** que solo se puedan cancelar citas que estén solicitadas o confirmadas.
**Petición:** PUT `http://localhost:8080/UAO/apirest/citas/{idCita32}/cancelar`
**Body:**
```json
{
  "usuarioId": "ID_CLIENTE",
  "observacion": "Segundo intento de cancelación"
}
```
**Resultado esperado:** 409 Conflict, con un mensaje que indica que solo se puede cancelar una cita solicitada o confirmada.
**Resultado obtenido:** 409 Conflict.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/99a80cd9-f5c4-4e2c-a225-a6059fe15b3b" />


**Estado:** ✅

### Prueba 22: Cancelar cita con un usuario ajeno
**Qué valida:** que solo el cliente de la cita o un coordinador puedan cancelarla.
**Petición:** PUT `http://localhost:8080/UAO/apirest/citas/{idCita31}/cancelar`
**Body:**
```json
{
  "usuarioId": "ID_OTRO_CLIENTE",
  "observacion": "Intento de cancelación por otro cliente"
}
```
**Resultado esperado:** 409 Conflict, con un mensaje que indica que solo el cliente de la cita o un coordinador pueden cancelarla. La cita no cambia.
**Resultado obtenido:** 409 Conflict.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/53cbbe47-0c64-414d-804e-cf6e581e1ad0" />


**Estado:** ✅

### Prueba 23: Solicitar cita en un horario liberado por una cancelación
**Qué valida:** que una cita cancelada deje de ocupar el horario, y que ese horario pueda volver a solicitarse.
**Petición:** POST `http://localhost:8080/UAO/apirest/citas/`
**Body:**
```json
{
  "clienteId": "ID_CLIENTE",
  "bicicletaId": "ID_BICICLETA",
  "fechaHora": "2026-12-11T09:00:00",
  "motivo": "Revisión general"
}
```
**Resultado esperado:** 201 Created y la cita en estado `solicitada`, en el mismo horario de la cita cancelada en la prueba 50.
**Resultado obtenido:** 201 Created.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/e6f59e8c-bb18-479b-ba22-f18a2b209b41" />

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/bdd4003b-a79b-4cde-98f8-8a196e3bc0db" />



**Estado:** ✅


### Pruebas de la colección Ordenes de servicio:

### Prueba 1: Crear orden de servicio sin cita previa (recepción directa)
**Qué valida:** que se pueda registrar una orden de servicio directamente cuando el cliente llega sin cita previa, guardando los datos de recepción, los datos históricos de la bicicleta, el estado inicial "recibida" y el primer registro en historialEstados
**Petición:** POST `http://localhost:8080/UAO/apirest/ordenes/`
**Body:**
```json
{
  "clienteId": "ID_CLIENTE",
  "bicicletaId": "ID_BICICLETA",
  "coordinadorId": "ID_COORDINADOR",
  "tecnicosAsignados": ["ID_TECNICO"],
  "fechaEstimadaEntrega": "2026-12-20T17:00:00",
  "recepcion": {
    "problemaReportado": "Falla intermitente en la asistencia del motor eléctrico",
    "condicionesObservadas": "Marco con rayones leves en vaina derecha, batería al 80%",
    "accesorios": ["Cargador original", "Llave de batería", "Luz delantera"],
    "fotografias": [
      {
        "nombreArchivo": "ingreso_lateral.jpg",
        "ubicacion": "/uploads/ordenes/2026/11/ingreso_lateral.jpg",
        "descripcion": "Estado general al ingreso"
      }
    ]
  }
}
```
**Resultado esperado:** 201 Created, devolviendo la orden creada con citaId: null, estado "recibida" y el historial inicial de estados.
**Resultado obtenido:** 201 Created.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/5734e19b-7597-4ea4-8f57-978d37c10265" />
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/3e920a53-12db-4621-b717-5a94c0642342" />

**Estado:** ✅

### Prueba 2: Crear orden de servicio vinculada a una cita confirmada 
**Qué valida:** que se pueda crear una orden de servicio asociada a una cita en estado "confirmada" perteneciente al mismo cliente y bicicleta, cambiando automáticamente el estado de la cita a "atendida".

**Petición:** POST `http://localhost:8080/UAO/apirest/ordenes/`

**Body:**
```json
{
  "clienteId": "ID_CLIENTE",
  "bicicletaId": "ID_BICICLETA",
  "citaId": "ID_CITA_CONFIRMADA",
  "coordinadorId": "ID_COORDINADOR",
  "tecnicosAsignados": ["ID_TECNICO"],
  "fechaEstimadaEntrega": "2026-12-18T16:00:00",
  "recepcion": {
    "problemaReportado": "Los frenos hacen ruido al frenar",
    "condicionesObservadas": "Zapatas desgastadas y guaya trasera destensada",
    "accesorios": ["Caramañola"]
  }
}
```
**Resultado esperado:** 201 Created, devolviendo la orden creada con el citaId vinculado y actualizando la cita a "atendida".
**Resultado obtenido:** 201 Created.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/a34a418a-25e2-491c-a087-e26bc9258681" />

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/74ecd6a2-982e-4c95-8c05-9813180c467e" />


**Estado:** ✅

### Prueba 3: Crear segunda orden activa para la misma bicicleta 
**Qué valida:** que una bicicleta no pueda tener más de una orden de servicio activa simultáneamente (estados recibida, en_diagnostico, pendiente_autorizacion, en_ejecucion o lista_entrega).

**Petición:** POST `http://localhost:8080/UAO/apirest/ordenes/`

**Body:**
```json
{
  "clienteId": "ID_CLIENTE",
  "bicicletaId": "ID_BICICLETA_CON_ORDEN_ACTIVA",
  "coordinadorId": "ID_COORDINADOR",
  "tecnicosAsignados": ["ID_TECNICO"],
  "fechaEstimadaEntrega": "2026-12-22T17:00:00",
  "recepcion": {
    "problemaReportado": "Revisión adicional",
    "condicionesObservadas": "Sin novedad"
  }
}
```
**Resultado esperado:** 409 Conflict, con un mensaje que indica que la bicicleta ya tiene una orden de servicio activa. La orden no se guarda.
**Resultado obtenido:** 409 Conflict.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/eb38aa16-3d39-4fcc-85a7-aab77ec8fcdb" />



**Estado:** ✅

### Prueba 4: Crear orden de servicio con fecha estimada de entrega pasada
**Qué valida:** que la fecha estimada de entrega sea obligatoriamente una fecha futura.

**Petición:** POST `http://localhost:8080/UAO/apirest/ordenes/`

**Body:**
```json
{
  "clienteId": "ID_CLIENTE",
  "bicicletaId": "ID_BICICLETA",
  "coordinadorId": "ID_COORDINADOR",
  "tecnicosAsignados": ["ID_TECNICO"],
  "fechaEstimadaEntrega": "2025-01-10T10:00:00",
  "recepcion": {
    "problemaReportado": "Falla en frenos",
    "condicionesObservadas": "Sin novedad"
  }
}
```
**Resultado esperado:** 400 Bad Request, con un mensaje de validación indicando que la fecha estimada de entrega debe ser una fecha futura. La orden no se guarda.
**Resultado obtenido:** 400 Bad Request.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/dc68add1-ce3a-49c8-a189-b0f014e64bc5" />



**Estado:** ✅

### Prueba 5: Crear orden de servicio con una bicicleta de otro cliente
**Qué valida:** que la bicicleta asociada a la orden pertenezca realmente al cliente indicado.

**Petición:** POST `http://localhost:8080/UAO/apirest/ordenes/`

**Body:**
```json
{
  "clienteId": "ID_CLIENTE",
  "bicicletaId": "ID_BICICLETA_OTRO_CLIENTE",
  "coordinadorId": "ID_COORDINADOR",
  "tecnicosAsignados": ["ID_TECNICO"],
  "fechaEstimadaEntrega": "2026-12-20T17:00:00",
  "recepcion": {
    "problemaReportado": "Ajuste de suspensión",
    "condicionesObservadas": "Horquilla con pérdida de presión"
  }
}
```
**Resultado esperado:** 400 Bad Request, con un mensaje que indica que la bicicleta no pertenece al cliente indicado. La orden no se guarda.
**Resultado obtenido:** 400 Bad Request.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/d439d3fd-acca-48f0-baaf-46a86a21ca5b" />

**Estado:** ✅

### Prueba 6: Crear orden de servicio con un usuario que no tiene rol técnico 
**Qué valida:** que todos los usuarios incluidos en tecnicosAsignados existan y tengan el rol tecnico.

**Petición:** POST `http://localhost:8080/UAO/apirest/ordenes/`

**Body:**
```json
{
  "clienteId": "ID_CLIENTE",
  "bicicletaId": "ID_BICICLETA",
  "coordinadorId": "ID_COORDINADOR",
  "tecnicosAsignados": ["ID_CLIENTE"],
  "fechaEstimadaEntrega": "2026-12-20T17:00:00",
  "recepcion": {
    "problemaReportado": "Revisión general",
    "condicionesObservadas": "Buen estado"
  }
}
```
**Resultado esperado:** 400 Bad Request, con un mensaje que indica que el usuario no tiene el rol tecnico. La orden no se guarda.
**Resultado obtenido:** 400 Bad Request
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/c76af591-bb30-400e-b4ac-0655bdc5338f" />


**Estado:** ✅

### Prueba 7:Listar todas las órdenes de servicio 
**Qué valida:** que el endpoint retorne el listado completo de órdenes de servicio registradas en el taller.

**Petición:**GET `http://localhost:8080/UAO/apirest/ordenes/`

**Body:** No aplica
**Resultado esperado:** 200 OK, devolviendo un arreglo JSON con todas las órdenes de servicio.
**Resultado obtenido:** 200 OK.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/e4b56871-35ff-4868-930c-4833e374f287" />

**Estado:** ✅

### Prueba 8: Consultar historial de órdenes por bicicleta
**Qué valida:** que se pueda consultar el historial completo de órdenes de servicio de una bicicleta específica mediante el parámetro bicicletaId.

**Petición:** GET `http://localhost:8080/UAO/apirest/ordenes/?bicicletaId=ID_BICICLETA`

**Body:** No aplica
**Resultado esperado:**200 OK, devolviendo únicamente las órdenes asociadas a la bicicleta consultada. 
**Resultado obtenido:** 200 OK
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/62e23ac1-c519-4ab5-9950-9524fd8a5b6f" />

**Estado:** ✅

### Prueba 9: Filtrar órdenes de servicio por cliente 
**Qué valida:** que se puedan consultar todas las órdenes pertenecientes a un cliente mediante el parámetro clienteId.

**Petición:** GET `http://localhost:8080/UAO/apirest/ordenes/?clienteId=ID_CLIENTE`

**Body:** No aplica
**Resultado esperado:** 200 OK, devolviendo únicamente las órdenes del cliente indicado.
**Resultado obtenido:** 200 OK
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/6fe54232-cc46-44b7-86e4-944f2a0984a3" />


**Estado:** ✅

### Prueba 10: Filtrar órdenes de servicio por estado
**Qué valida:** que se puedan filtrar las órdenes de servicio según su estado actual mediante el parámetro estado.

**Petición:** GET `http://localhost:8080/UAO/apirest/ordenes/?estado=recibida`

**Body:** No aplica
**Resultado esperado:** 200 OK, devolviendo únicamente las órdenes que se encuentran en el estado solicitado.
**Resultado obtenido:** 200 OK
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/33f1bbcd-895b-4384-8fc3-b6415874aee5" />


**Estado:** ✅

### Prueba 11: Buscar orden de servicio por ID
**Qué valida:** que se pueda consultar el detalle completo de una orden de servicio existente mediante su identificador.

**Petición:** GET `http://localhost:8080/UAO/apirest/ordenes/ID_ORDEN`

**Body:** No aplica
**Resultado esperado:** 200 OK, devolviendo el objeto JSON completo de la orden de servicio.
**Resultado obtenido:** 200 OK
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/c89ecd1e-28e0-4b22-ac4e-7c4d02cd958c" />


**Estado:** ✅

### Prueba 12: Buscar orden de servicio con ID inválido
**Qué valida:** que el sistema valide el formato de ObjectId antes de consultar en la base de datos.

**Petición:** GET `http://localhost:8080/UAO/apirest/ordenes/abc`

**Body:** No aplica 
**Resultado esperado:** 400 Bad Request, con un mensaje que indica que el identificador no tiene un formato válido.
**Resultado obtenido:** 400 Bad Request.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/48ac8128-1692-44fa-a4a3-0f5cd2a05bfb" />

**Estado:** ✅

### Prueba 13: Buscar orden de servicio que no existe
**Qué valida:** que el sistema responda adecuadamente cuando el identificador tiene formato válido pero no existe en la colección.

**Petición:** GET `http://localhost:8080/UAO/apirest/ordenes/000000000000000000000000`

**Body:** No aplica
**Resultado esperado:** 404 Not Found, con un mensaje que indica que no existe una orden de servicio con ese identificador.
**Resultado obtenido:** 404 Not Found.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/a22d79fe-e3e0-411b-8935-8105cf6c4821" />

**Estado:** ✅

### Prueba 14: Registrar un hallazgo cuando la orden no está en diagnóstico
**Qué valida:** que solo se permitan agregar hallazgos técnicos cuando la orden se encuentra en estado "en_diagnostico".

**Petición:** POST `http://localhost:8080/UAO/apirest/ordenes/ID_ORDEN_RECIBIDA/hallazgos`

**Body:**
```json
{
  "tecnicoId": "ID_TECNICO",
  "componente": "Sensor de torque",
  "condicion": "Conector sulfatado",
  "descripcion": "Pérdida intermitente de señal bajo carga",
  "prioridad": "alta"
}
```
**Resultado esperado:** 409 Conflict, con un mensaje que indica que solo se pueden registrar hallazgos mientras la orden está en diagnóstico. El hallazgo no se guarda.
**Resultado obtenido:** 409 Conflict.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/9f09ec43-894f-4f23-8ead-a4a4fb084a02" />

**Estado:** ✅

### Prueba 15: Cambiar estado de la orden a en_diagnostico
**Qué valida:** que un técnico asignado o coordinador pueda avanzar una orden de "recibida" a "en_diagnostico", registrando el cambio en historialEstados con fecha, usuario y observación.

**Petición:** PUT `http://localhost:8080/UAO/apirest/ordenes/ID_ORDEN/estado`

**Body:**
```json
{
  "estado": "en_diagnostico",
  "usuarioId": "ID_TECNICO",
  "observacion": "Técnico inicia revisión del sistema eléctrico y transmisión"
}
```
**Resultado esperado:** 200 OK, devolviendo la orden con estado "en_diagnostico" y el nuevo registro agregado en historialEstados.
**Resultado obtenido:** 200 OK
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/259128c6-6f67-43f8-adb2-7ac2b8f30a61" />

**Estado:** ✅

### Prueba 16: Pasar a pendiente_autorizacion sin hallazgos registrados 
**Qué valida:** que no se pueda finalizar la etapa de diagnóstico hacia "pendiente_autorizacion" si la orden no tiene al menos un hallazgo registrado.

**Petición:** PUT `http://localhost:8080/UAO/apirest/ordenes/ID_ORDEN_EN_DIAGNOSTICO/estado`

**Body:**
```json
{
  "estado": "pendiente_autorizacion",
  "usuarioId": "ID_TECNICO",
  "observacion": "Intento finalizar diagnóstico sin registrar hallazgos"
}
```
**Resultado esperado:** 409 Conflict, con un mensaje que indica que no se puede pasar a pendiente de autorización sin hallazgos registrados en el diagnóstico.
**Resultado obtenido:** 409 Conflict
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/fb627870-f144-40d7-9079-40261228dd59" />


**Estado:** ✅

### Prueba 17: Registrar hallazgo en el diagnóstico con evidencias
**Qué valida:** que un técnico asignado a la orden pueda registrar hallazgos detallados (componente, condición, descripción, prioridad, observaciones, acciones recomendadas y evidencias adjuntas) mientras la orden está en "en_diagnostico".

**Petición:** POST `http://localhost:8080/UAO/apirest/ordenes/ID_ORDEN_EN_DIAGNOSTICO/hallazgos`

**Body:**
```json
{
  "tecnicoId": "ID_TECNICO",
  "componente": "Sensor de torque / cableado motor",
  "condicion": "Conector sulfatado con falso contacto",
  "descripcion": "Al probar bajo carga el sensor pierde señal intermitentemente",
  "prioridad": "alta",
  "observaciones": "Requiere limpieza dieléctrica y reemplazo de arnés",
  "accionesRecomendadas": "Cambio de arnés de sensor de pedalier y prueba en banco",
  "evidencias": [
    {
      "nombreArchivo": "conector_sulfatado.jpg",
      "ubicacion": "/uploads/diagnosticos/conector_sulfatado.jpg",
      "descripcion": "Detalle de sulfatación en pin 3"
    }
  ]
}
```
**Resultado esperado:** 201 Created, devolviendo la orden con el hallazgo y sus evidencias incorporados en la lista hallazgos.
**Resultado obtenido:** 201 Created
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/a9c71527-00ce-440b-afa1-210f9c3459b8" />

**Estado:** ✅

### Prueba 18: Registrar hallazgo con prioridad inválida
**Qué valida:** que el campo prioridad del hallazgo solo acepte los valores permitidos (alta, media o baja).

**Petición:** POST `http://localhost:8080/UAO/apirest/ordenes/ID_ORDEN_EN_DIAGNOSTICO/hallazgos`

**Body:**
```json
{
  "tecnicoId": "ID_TECNICO",
  "componente": "Cadena",
  "condicion": "Estiramiento superior al 0.75%",
  "descripcion": "Desgaste normal por uso",
  "prioridad": "urgente"
}
```
**Resultado esperado:** 400 Bad Request, con un mensaje de validación indicando que la prioridad debe ser alta, media o baja. El hallazgo no se guarda. 
**Resultado obtenido:** 400 Bad Request
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/5b21c759-ad33-4a77-8505-1d8446413826" />

**Estado:** ✅

### Prueba 19: Cambiar estado de la orden a pendiente_autorizacion con hallazgos registrados
**Qué valida:** que una vez registrados los hallazgos del diagnóstico, la orden pueda pasar a "pendiente_autorizacion" dejando trazabilidad en historialEstados.

**Petición:** PUT `http://localhost:8080/UAO/apirest/ordenes/ID_ORDEN_EN_DIAGNOSTICO/estado`

**Body:**
```json
{
  "estado": "pendiente_autorizacion",
  "usuarioId": "ID_TECNICO",
  "observacion": "Diagnóstico finalizado con hallazgos documentados; pendiente aprobación del cliente"
}
```
**Resultado esperado:** 200 OK, devolviendo la orden en estado "pendiente_autorizacion" y el nuevo registro en historialEstados. 
**Resultado obtenido:** 200 OK
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/6a9515e8-2731-4d51-b6a0-fe04fd736258" />

**Estado:** ✅

### Prueba 20: Cambiar estado de la orden con un usuario que no es coordinador ni técnico asignado
**Qué valida:** que solo un coordinador o un técnico asignado a esa orden pueda modificar su estado, bloqueando intentos de clientes o técnicos ajenos. 

**Petición:** PUT `http://localhost:8080/UAO/apirest/ordenes/ID_ORDEN/estado`

**Body:**
```json
{
  "estado": "cancelada",
  "usuarioId": "ID_CLIENTE",
  "observacion": "Intento de cambio de estado por el cliente"
}
```
**Resultado esperado:** 409 Conflict, con un mensaje que indica que solo un coordinador o un técnico asignado a la orden puede cambiar su estado.
**Resultado obtenido:** 409 Conflict
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/73b05a65-9e7f-42b9-a20b-3a42e772025f" />

**Estado:** ✅
### Pruebas de la colección TrabajosOrden:

### Prueba 1: Proponer trabajo válido con servicio y repuestos
**Qué valida:** Que la orden exista, tenga diagnóstico registrado, esté en pendiente_autorizacion, que técnico, servicio y repuesto existan en BD y que se calcule automáticamente valorEstimadoPropuesta sumando manoObraEstimada + subtotal de repuestosPrevistos.
**Petición:** POST `http://localhost:8080/UAO/apirest/trabajosOrden/`
**Body:**
```json
{
  "ordenId": "6b047119c1400963ddaa03a6",
  "tecnicoId": "6b03b55361db348cba15bdd1",
  "servicio": {
    "servicioId": "6b04b66764562cf079291f19"
  },
  "descripcionIntervencion": "Limpieza dieléctrica, cambio de arnés de sensor de torque y prueba en banco del motor eléctrico",
  "componente": "Sensor de torque / cableado motor",
  "manoObraEstimada": 80000,
  "repuestosPrevistos": [
    {
      "repuestoId": "6b04b5b964562cf079291f18",
      "cantidad": 1
    }
  ]
}
```
**Resultado esperado:** 201 Created y el trabajo creado en MongoDB con su `id` generado y `valorEstimadoPropuesta` calculado, autorizacion: null y ejecucion: null
**Resultado obtenido:** 201 Created.
```json
{
    "id": "6b04b73564562cf079291f1a",
    "ordenId": "6b047119c1400963ddaa03a6",
    "tecnicoId": "6b03b55361db348cba15bdd1",
    "servicio": {
        "servicioId": "6b04b66764562cf079291f19",
        "nombre": "Diagnóstico electrónico y reemplazo de arnés de motor e-Bike",
        "descripcion": "Limpieza dieléctrica de terminales, reemplazo de arnés del sensor de torque del pedalier y verificación de asistencia bajo carga"
    },
    "descripcionIntervencion": "Limpieza dieléctrica, cambio de arnés de sensor de torque y prueba en banco del motor eléctrico",
    "componente": "Sensor de torque / cableado motor",
    "manoObraEstimada": 80000,
    "repuestosPrevistos": [
        {
            "repuestoId": "6b04b5b964562cf079291f18",
            "nombre": "Arnés de cableado y conector sensor de torque Specialized Turbo",
            "especificaciones": "Cableado interno blindado de 4 pines con conector sellado IP67 para motor central Specialized Turbo Vado",
            "cantidad": 1,
            "precioUnitarioEstimado": 95000
        }
    ],
    "valorEstimadoPropuesta": 175000,
    "observaciones": null,
    "autorizacion": null,
    "ejecucion": null
}
```

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/61287dc1-54bd-4d1f-97e6-d81bb760847c" />
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/522e4855-ae9c-45db-b6fb-2d1c7382e5ce" />

**Estado:** ✅

### Prueba 2: Proponer trabajo personalizado sin servicio de catálogo ni repuestos
**Qué valida:** Que servicio y repuestosPrevistos sean opcionales, y que valorEstimadoPropuesta sea igual a manoObraEstimada (30000).
**Petición:** POST `http://localhost:8080/UAO/apirest/trabajosOrden/`
**Body:**
```json
{
  "ordenId": "6b047119c1400963ddaa03a6",
  "tecnicoId": "6b03b55361db348cba15bdd1",
  "descripcionIntervencion": "Sellado preventivo de carcasa lateral del motor y ajuste de tornillería",
  "componente": "Carcasa motor eléctrico",
  "manoObraEstimada": 30000
}
```
**Resultado esperado:** 201 Created y el trabajo guardado con servicio: null, repuestosPrevistos vacío o nulo y valorEstimadoPropuesta: 30000
**Resultado obtenido:** 201 Created y el valorEstimadoPropuesta: 30000.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/2ddbac6c-0cea-4d46-8d3d-ab856aa8142d" />
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/d89ba75c-68dd-49ac-b0e3-0e2d94b439d9" />


**Estado:** ✅

### Prueba 3: 
**Qué valida:** la regla de negocio que impide proponer intervenciones cuando la ordenServicio aún está en estado recibida y no cuenta con hallazgos de diagnóstico registrados.
**Petición:** POST `http://localhost:8080/UAO/apirest/trabajosOrden/`
**Body:**
```json
{
  "ordenId": "6b047333c1400963ddaa03a7",
  "tecnicoId": "6b03b55361db348cba15bdd1",
  "descripcionIntervencion": "Ajuste general de frenos",
  "componente": "Frenos",
  "manoObraEstimada": 25000
}
```
**Resultado esperado:** 409 Conflict indicando que la orden debe tener diagnóstico registrado antes de proponer trabajos.
**Resultado obtenido:** 409 Conflict.
<img width="987" height="547" alt="image" src="https://github.com/user-attachments/assets/247becfe-451d-4bd0-a287-dc6563aab807" />

**Estado:** ✅


### Prueba 4: Validar campos obligatorios al proponer trabajo
**Qué valida:** el rechazo de peticiones incompletas que omitan campos obligatorios como descripcionIntervencion o manoObraEstimada sobre una orden en pendiente_autorizacion.
**Petición:** POST `http://localhost:8080/UAO/apirest/trabajosOrden/`
**Body:**
```json
{
  "ordenId": "6b047119c1400963ddaa03a6",
  "tecnicoId": "6b03b55361db348cba15bdd1"
}
```
**Resultado esperado:** 400 Bad Request con el detalle de los campos obligatorios faltantes.
**Resultado obtenido:** 400 Bad Request.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/6068188f-468c-41b7-b6ce-0c0abbf9576f" />

**Estado:** ✅

### Prueba 5: Consultar trabajos asociados a una orden de servicio
**Qué valida:** la consulta de todos los trabajos propuestos pertenecientes a una ordenServicio específica
**Petición:** GET `http://localhost:8080/UAO/apirest/trabajosOrden/?ordenId=6b047119c1400963ddaa03a6`
**Body:** No aplica
**Resultado esperado:** 200 OK y el listado de trabajos asociados al ordenId enviado con sus subdocumentos (servicio, repuestosPrevistos, autorizacion, ejecucion).
**Resultado obtenido:** 200 OK.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/8aac4c3d-3d82-4508-8aea-807f44048a0b" />

**Estado:** ✅

### Prueba 6: Buscar trabajo por id
**Qué valida:** la consulta individual de un trabajo específico utilizando su identificador en MongoDB.
**Petición:** GET `http://localhost:8080/UAO/apirest/trabajosOrden/6b04b73564562cf079291f1a`
**Body:** No aplica
**Resultado esperado:** 200 OK y los datos completos del trabajo cuyo id se envió (id, ordenId, tecnicoId, servicio, repuestosPrevistos, valorEstimadoPropuesta, observaciones, autorizacion y ejecucion).
**Resultado obtenido:** 200 OK.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/121b9c02-ca7b-47cd-a014-87d709d244f7" />

**Estado:** ✅

### Prueba 7: Autorizar trabajo propuesto por el cliente 
**Qué valida:** que el cliente dueño de la ordenServicio (en estado pendiente_autorizacion) pueda aprobar un trabajo propuesto, poblando el subdocumento autorizacion (que previamente estaba en null).
**Petición:** PUT `http://localhost:8080/UAO/apirest/trabajosOrden/6b04b73564562cf079291f1a/autorizacion`
**Body:**
```json
{
  "usuarioId": "6b03a6a061db348cba15bdce",
  "decision": "autorizado",
  "comentarios": "Autorizo el cambio del arnés y la revisión eléctrica"
}
```
**Resultado esperado:** 200 OK y el trabajo actualizado con autorizacion.decision: "autorizado", fecha y comentarios. 
**Resultado obtenido:** 200 OK y actualización de autorizacion.decision en el documento de la base de datos.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/be1fa5c4-b774-4223-a675-2cba65ddad5c" />
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/83e40000-7ddd-4e63-bbf3-5bc76f8844bd" />

**Estado:** ✅

### Prueba 8: Rechazar trabajo propuesto por el cliente
**Qué valida:** que el cliente dueño de la ordenServicio (en estado pendiente_autorizacion) pueda rechazar un trabajo propuesto, dejando constancia en autorizacion para bloquear su futura ejecución.
**Petición:** PUT `http://localhost:8080/UAO/apirest/trabajosOrden/6b04bfa4e39afd33b805243c/autorizacion`
**Body:**
```json
{
  "usuarioId": "6b03a6a061db348cba15bdce",
  "decision": "rechazado",
  "comentarios": "No autorizo esta intervención adicional por ahora"
}
```
**Resultado esperado:** 200 OK y el trabajo actualizado con autorizacion.decision: "rechazado".
**Resultado obtenido:** 200 OK y cambio del documento en la base de datos
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/5db647c7-bc74-4dbd-85ea-2ae3e0b08f75" />
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/a0afbe7c-5156-490f-be9a-564b2d0cb7f4" />

**Estado:** ✅

### Prueba 9: Proponer intervención adicional durante la reparación
**Qué valida:** que si durante la reparación se identifica una intervención adicional mientras la ordenServicio está en estado en_ejecucion, pueda incorporarse como un nuevo trabajo pendiente de autorización (autorizacion: null, ejecucion: null).
**Petición:** POST `http://localhost:8080/UAO/apirest/trabajosOrden/`
**Body:**
```json
{
  "ordenId": "6b04b173b3bb99279ed86344",
  "tecnicoId": "6b03b55361db348cba15bdd1",
  "descripcionIntervencion": "Reemplazo de tornillería de soporte de cadena detectada con desgaste durante la reparación",
  "componente": "Soporte cadena",
  "manoObraEstimada": 10000
}
```
**Resultado esperado:** 201 Created con autorizacion: null y ejecucion: null, quedando sujeto a autorización del cliente antes de poder ejecutarse.
**Resultado obtenido:** 201 Created.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/ce9ea9db-87a0-4e97-86b1-268b1c748009" />
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/382238c5-113d-4ebf-862a-0dbd9a0b0762" />

**Estado:** ✅

### Prueba 10: Intentar proponer trabajo cuando la orden está cancelada
**Qué valida:** que no se permitan nuevas propuestas de trabajo cuando la ordenServicio ya salió del flujo activo en estado cancelada (con diagnóstico previo).
**Petición:** POST `http://localhost:8080/UAO/apirest/trabajosOrden/`
**Body:**
```json
{
  "ordenId": "6b04e354974f7a5443c13e1e",
  "tecnicoId": "6b03b55361db348cba15bdd1",
  "descripcionIntervencion": "Intervención en orden cancelada",
  "componente": "Frenos",
  "manoObraEstimada": 25000
}
```
**Resultado esperado:** 409 Conflict indicando que solo se pueden proponer trabajos cuando la orden está en estado 'pendiente_autorizacion' o 'en_ejecucion'.
**Resultado obtenido:** 409 Conflict.
<img width="1212" height="642" alt="image" src="https://github.com/user-attachments/assets/47ffecf8-d8c4-4f6b-87e9-010f19a13586" />

**Estado:** ✅

### Prueba 11: Intentar autorizar o rechazar un trabajo que ya tiene decisión
**Qué valida:** que el endpoint bloquee la sobrescritura de una decisión ya registrada en autorizacion cuando el subdocumento ya no es null, garantizando la trazabilidad de la respuesta del cliente.
**Petición:** PUT `http://localhost:8080/UAO/apirest/trabajosOrden/6b04b73564562cf079291f1a/autorizacion`
**Body:**
```json
{
  "usuarioId": "6b03a6a061db348cba15bdce",
  "decision": "rechazado",
  "comentarios": "Intento de sobrescribir decisión previa"
}
```
**Resultado esperado:** 409 Conflict indicando que el trabajo ya tiene una decisión de autorización registrada.
**Resultado obtenido:** 409 Conflict.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/85f137d0-0cf3-4797-8f41-29120bdef1c4" />

**Estado:** ✅

### Prueba 12: Intentar autorizar trabajo con un usuario que no es el cliente de la orden
**Qué valida:** que únicamente el cliente propietario de la orden pueda autorizar o rechazar trabajos, bloqueando al coordinador, al técnico o a otro cliente. 
**Petición:** PUT `http://localhost:8080/UAO/apirest/trabajosOrden/6b04db5376c7711aa3eaaf64/autorizacion`
**Body:**
```json
{
  "usuarioId": "6b0404b6d9c9024c3ff7452d",
  "decision": "autorizado",
  "comentarios": "Intento de aprobación desde un rol distinto al cliente dueño"
}
```
**Resultado esperado:** 409 Conflict indicando que solo el cliente propietario de la orden puede autorizar o rechazar trabajos.
**Resultado obtenido:** 409 Conflict.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/5970c351-f8ba-4078-8476-61d65ca8cd6a" />

**Estado:** ✅

### Prueba 13: Intentar ejecutar un trabajo autorizado antes de iniciar la orden
**Qué valida:** que un trabajo con autorizacion.decision: "autorizado" no pueda iniciar su ejecucion mientras su ordenServicio siga en estado pendiente_autorizacion.
**Petición:** PUT `http://localhost:8080/UAO/apirest/trabajosOrden/6b04b73564562cf079291f1a/ejecucion`
**Body:**
```json
{
  "tecnicoId": "6b03b55361db348cba15bdd1",
  "fechaInicio": "2026-11-23T19:00:00",
  "estado": "en_curso",
  "descripcionRealizada": "Intento de iniciar ejecución antes de pasar la orden a en_ejecucion"
}
```
**Resultado esperado:** 409 Conflict indicando que solo se pueden ejecutar trabajos cuando la orden está en estado 'en_ejecucion'.
**Resultado obtenido:** 409 Conflict.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/3463dde6-981b-45fa-aa0d-a192e8fa2c93" />

**Estado:** ✅

### Prueba 14: Intentar ejecutar un trabajo rechazado
**Qué valida:** la regla de negocio principal de que únicamente los trabajos autorizados pueden ejecutarse, bloqueando trabajos con autorizacion.decision: "rechazado" aunque la orden esté en en_ejecucion.
**Petición:** PUT `http://localhost:8080/UAO/apirest/trabajosOrden/6b04db5376c7711aa3eaaf64/ejecucion`
**Body:**
```json
{
  "tecnicoId": "6b03b55361db348cba15bdd1",
  "fechaInicio": "2026-11-23T19:05:00",
  "estado": "en_curso",
  "descripcionRealizada": "Intento de ejecutar trabajo rechazado por el cliente"
}
```
**Resultado esperado:** 409 Conflict indicando que solo los trabajos autorizados pueden ejecutarse.
**Resultado obtenido:** 409 Conflict.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/d277076f-4706-4c27-a8e8-eb600135ed30" />

**Estado:** ✅

### Prueba 15: Intentar ejecutar un trabajo sin decisión del cliente
**Qué valida:** que un trabajo propuesto (incluyendo intervenciones adicionales en en_ejecucion) cuyo subdocumento autorizacion es null no pueda ejecutarse sin aprobación previa.
**Petición:** PUT `http://localhost:8080/UAO/apirest/trabajosOrden/6b04ecf976c7711aa3eaaf65/ejecucion`
**Body:**
```json
{
  "tecnicoId": "6b03b55361db348cba15bdd1",
  "fechaInicio": "2026-11-23T19:10:00",
  "estado": "en_curso",
  "descripcionRealizada": "Intento de ejecutar trabajo pendiente de autorización"
}
```
**Resultado esperado:** 409 Conflict indicando que solo los trabajos autorizados pueden ejecutarse.
**Resultado obtenido:** 409 Conflict indicando que solo los trabajos autorizados pueden ejecutarse.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/3db7d7e9-24c3-477a-afd8-7444365f7290" />

**Estado:** ✅

### Prueba 16: Iniciar ejecución de un trabajo autorizado con su ordenServicio en_curso
**Qué valida:** que el técnico asignado pueda iniciar un trabajo autorizado cuando la ordenServicio está en estado en_ejecucion, poblando el subdocumento ejecucion.
**Petición:** PUT `http://localhost:8080/UAO/apirest/trabajosOrden/6b04ecf976c7711aa3eaaf65/ejecucion`
**Body:**
```json
{
  "tecnicoId": "6b03b55361db348cba15bdd1",
  "fechaInicio": "2026-11-23T19:15:00",
  "estado": "en_curso",
  "descripcionRealizada": "lubricación adicional de la cadena"
}
```
**Resultado esperado:** 200 OK con ejecucion.estado: "en_curso" y fechaInicio registrada.
**Resultado obtenido:** 200 OK. 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/4dd42da9-4509-484c-931e-120932e5cea7" />
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/25bf7ac4-fed4-4537-b5b5-78b08df757d8" />

**Estado:** ✅

### Prueba 17: Finalizar ejecución de un trabajo autorizado
**Qué valida:** el cierre de la ejecución de un trabajo autorizado sobre una orden en en_ejecucion, registrando fechaFinalizacion.
**Petición:** PUT `http://localhost:8080/UAO/apirest/trabajosOrden/6b04ecf976c7711aa3eaaf65/ejecucion`
**Body:**
```json
{
  "tecnicoId": "6b03b55361db348cba15bdd1",
  "fechaInicio": "2026-11-24T00:15:00",
  "fechaFinalizacion": "2026-11-24T00:15:30",
  "estado": "finalizado",
  "descripcionRealizada": "lubricación exitosa de la cadena para mejor rendimiento y duración"
}
```
**Resultado esperado:** 200 OK con ejecucion.estado: "finalizado" y fechaFinalizacion registrada
**Resultado obtenido:** 200 OK
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/91967d43-e57d-4da2-b339-e80d01dc9eb1" />
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/14fcfcc3-1792-4692-893f-14d90d09993a" />

**Estado:** ✅


### Pruebas de manejo de excepciones: 

### Prueba 1 : Recurso no encontrado
**Qué valida:** Envía un ObjectId válido de 24 caracteres que no existe en la base de datos.

**Petición:** GET `http://localhost:8080/UAO/apirest/trabajosOrden/000000000000000000000000`

**Body:** No aplica 
**Resultado esperado:** (404 Not Found): 
mensaje: "No existe un trabajo con el id 00000000000000000000000"
**Resultado obtenido:** (404 Not Found):
mensaje: "No existe un trabajo con el id 00000000000000000000000"
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/da74bddf-8f60-4eb7-b6e4-0f1f2ea9b85b" />

**Estado:** ✅

### Prueba 2: ID o dato inválido 
**Qué valida:** Envía un ID que no cumple el formato hexadecimal de ObjectId.

**Petición:** GET `http://localhost:8080/UAO/apirest/trabajosOrden/id-mal-formado-123`

**Body:** No aplica
**Resultado esperado:** (400 Bad Request):
mensaje: "El valor de 'id' no tiene un formato de id válido"
**Resultado obtenido:** (400 Bad Request):
mensaje: "El valor de 'id' no tiene un formato de id válido"
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/50b006c5-5242-4d25-ba2b-9e022f405752" />


**Estado:** ✅

### Prueba 3: Regla de negocio violada 
**Qué valida:** Intenta autorizar un trabajo usando el ID de un técnico en lugar del cliente propietario de la orden.

**Petición:** PUT `http://localhost:8080/UAO/apirest/trabajosOrden/{idTrabajo}/autorizacion`

**Body:**
```json
{
  "usuarioId": "6b03b55361db348cba15bdd1",
  "decision": "autorizado",
  "comentarios": "Intento de autorización por un técnico en vez del cliente"
}
```
**Resultado esperado:** (409 Conflict):
mensaje: "Solo el cliente propietario de la orden puede autorizar o rechazar trabajos"
**Resultado obtenido:** (409 Conflict):
mensaje: "Solo el cliente propietario de la orden puede autorizar o rechazar trabajos"
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/900ab445-24c6-47c3-b2ff-7c2a2a72e4a4" />

**Estado:** ✅

### Prueba 4: Validación @Valid en DTO 
**Qué valida:** Dispara las anotaciones @NotBlank y @PositiveOrZero definidas en ProponerTrabajoRequestDTO

**Petición:** POST `http://localhost:8080/UAO/apirest/trabajosOrden/`

**Body:**
```json
{
  "ordenId": "",
  "tecnicoId": "",
  "componente": "",
  "manoObraEstimada": -10000
}
```
**Resultado esperado:** (400 Bad Request):mensaje: "Los datos enviados no son válidos"   detalles: Lista con cada campo inválido y su mensaje (ordenId, tecnicoId, componente, manoObraEstimada
**Resultado obtenido:** (400 Bad Request):mensaje: "Los datos enviados no son válidos"   detalles: Lista con cada campo inválido y su mensaje (ordenId, tecnicoId, componente, manoObraEstimada
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/4afb9ed7-9a08-4f19-9e2a-cc845181d89d" />


**Estado:** ✅

### Prueba 5: JSON mal formado o tipo incompatible 
**Qué valida:** Envía una cadena que Jackson no puede convertir al LocalDateTime esperado en EjecutarTrabajoRequestDTO.

**Petición:** PUT `http://localhost:8080/UAO/apirest/trabajosOrden/{idTrabajo}/ejecucion`

**Body:**
```json
{
  "tecnicoId": "6b03b55361db348cba15bdd1",
  "fechaInicio": "fecha-invalida-2026",
  "estado": "en_curso",
  "descripcionRealizada": "Prueba de deserialización de fecha"
}
```
**Resultado esperado:** (400 Bad Request):
mensaje: "El formato del JSON enviado es inválido o contiene tipos de datos incorrectos"
**Resultado obtenido:** (400 Bad Request):
mensaje: "El formato del JSON enviado es inválido o contiene tipos de datos incorrectos"
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/2696c4ba-bec4-4974-aba6-efa79b3e5416" />


**Estado:** ✅

### Prueba 6: 
**Qué valida:** Llama a un endpoint que exige @RequestParam String ordenId omitiendo el parámetro.

**Petición:** GET `http://localhost:8080/UAO/apirest/trabajosOrden/ (sin agregar ?ordenId=...)`

**Body:** No aplica
**Resultado esperado:** (400 Bad Request):
mensaje: "Falta el parámetro obligatorio 'ordenId'"
**Resultado obtenido:** (400 Bad Request):
mensaje: "Falta el parámetro obligatorio 'ordenId'"
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/d0d9ba7e-1d29-4841-bd88-98d5ffd2de54" />


**Estado:** ✅

### Prueba 7: Índice único duplicado en MongoDB 
**Qué valida:** Intenta registrar un usuario con un documento o correo que ya existe en MongoDB.

**Petición:** POST `http://localhost:8080/UAO/apirest/usuarios/`

**Body:**
```json
{
  "nombreCompleto": "Mateo Duplicado",
  "documento": "1144098712",
  "correo": "mateo.valderrama@correo.com",
  "telefono": "3150000000",
  "rol": "cliente",
  "direccion": "Calle 5 # 45-20, Cali"
}
```
**Resultado esperado:** (409 Conflict):mensaje: "Ya existe un registro con esos datos únicos"   detalles: El mensaje técnico E11000 duplicate key error de MongoDB. 
**Resultado obtenido:** (409 Conflict):mensaje: "Ya existe un registro con esos datos únicos"   detalles: El mensaje técnico E11000 duplicate key error de MongoDB. 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/9a74e86d-76b7-46c7-ac49-f93067163fe5" />


**Estado:** ✅

### Prueba 8: Documento rechazado por $jsonSchema de MongoDB 
**Qué valida:** Si el DTO de usuario no tiene @Pattern en rol, la petición pasa la capa de Spring y MongoDB la rechaza directamente porque "administrador" no está dentro del enum permitido por el $jsonSchema (cliente, tecnico, coordinador).

**Petición:** POST `http://localhost:8080/UAO/apirest/usuarios/`

**Body:**
```json
{
  "nombreCompleto": "Usuario Rol Inválido",
  "documento": "9988776655",
  "correo": "rol.invalido@correo.com",
  "telefono": "3151112233",
  "rol": "administrador",
  "direccion": "Cali"
}
```
**Resultado esperado:** (400 Bad Request):mensaje: "El documento no cumple el esquema de la base de datos"   detalles: El detalle Document failed validation devuelto por el motor de MongoDB. 
**Resultado obtenido:** (400 Bad Request):mensaje: "El documento no cumple el esquema de la base de datos"   detalles: El detalle Document failed validation devuelto por el motor de MongoDB. 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/3c7f5d9b-2202-43ee-8c60-277b4c915e72" />


**Estado:** ✅