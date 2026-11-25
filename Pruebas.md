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

### Prueba 2: Registrar bicicleta de montaña con suspensión
**Qué valida:** el registro de una bicicleta de montaña con sus características específicas, incluyendo la información de la suspensión.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
    "propietarioId": "6b03c21296da86b910fc8ead",
    "marca": "Rigo bikes",
    "modelo": "Manzana",
    "tipo":"montana",
    "color": "rosado",
    "numeroSerie": "TRK-MR7-22014",
    "caracteristicas": {
        "tamanoMarco": "L",
        "material": "titanio",
        "tamanoRueda": "29",
        "tipoFrenos": "disco hidráulico",
        "transmision": "1x12",
        "suspension":{
            "informacion":"Horquilla RockShox Judy 100 mm",
            "recorrido":"100"
        }
    }
}
```
**Resultado esperado:** 201 Created. La bicicleta queda registrada con sus características y la información de la suspensión.
**Resultado obtenido:** 201 Created. La bicicleta de montaña se registró correctamente, incluyendo los datos de la suspensión.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 112103" src="https://github.com/user-attachments/assets/f76faf92-7d22-4c28-bd7c-564f45862692" />
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 112202" src="https://github.com/user-attachments/assets/aafd2889-e5f1-4df6-a4a6-aef912c3de3a" />

**Estado:** ✅

### Prueba 3: Registrar bicicleta urbana
**Qué valida:** el registro de una bicicleta de tipo urbana con sus características correspondientes.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "6b03a6a061db348cba15bdce",
  "marca": "Giant",
  "modelo": "Escape 3",
  "tipo": "urbana",
  "color": "azul",
  "numeroSerie": "GNT-ES3-04571",
  "caracteristicas": {
    "tamanoMarco": "M",
    "material": "acero",
    "tamanoRueda": "700c",
    "tipoFrenos": "V-brake",
    "transmision": "3x7"
  }
}
```
**Resultado esperado:** 201 Created. La bicicleta queda registrada y los campos opcionales que no correspondan aparecen en `null`.
**Resultado obtenido:** 201 Created. La bicicleta urbana se registró correctamente y los campos opcionales se devolvieron como se esperaba.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 112544" src="https://github.com/user-attachments/assets/b36ee438-2618-4c35-a71c-b676e68d7020" />
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 112727" src="https://github.com/user-attachments/assets/290813db-8740-4b12-b340-2e1adff3aca4" />

**Estado:** ✅

### Prueba 4: Registrar bicicleta de ruta sin número de serie ni transmisión
**Qué valida:** el registro de una bicicleta de ruta sin los campos opcionales `numeroSerie` y `transmision`.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "6b03c21296da86b910fc8ead",
  "marca": "Scott",
  "modelo": "Speedster 20",
  "tipo": "ruta",
  "color": "blanco",
  "caracteristicas": {
    "tamanoMarco": "54 cm",
    "material": "carbono",
    "tamanoRueda": "700c",
    "tipoFrenos": "disco mecánico"
  }
}
```
**Resultado esperado:** 201 Created. La bicicleta queda registrada, con `numeroSerie` y `transmision` en `null`.
**Resultado obtenido:** 201 Created. La bicicleta se registró correctamente y los campos omitidos aparecieron en `null`.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 113125" src="https://github.com/user-attachments/assets/531aa2be-cfe5-4fdf-91d5-7b2655d54c79" />
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 113240" src="https://github.com/user-attachments/assets/220a822f-002a-42fa-b519-6049dc6f08df" />


**Estado:** ✅

### Prueba 5: Registrar bicicleta sin propietarioId
**Qué valida:** que no se pueda registrar una bicicleta sin el identificador del propietario.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "marca": "Orbea",
  "modelo": "Alma H30",
  "tipo": "montana",
  "color": "verde",
  "numeroSerie": "ORB-AH30-11803",
  "caracteristicas": {
    "tamanoMarco": "M",
    "material": "aluminio",
    "tamanoRueda": "29",
    "tipoFrenos": "disco hidráulico",
    "transmision": "1x9",
    "suspension": { "informacion": "Horquilla SR Suntour XCT 100 mm", "recorrido": 100 }
  }
}
```
**Resultado esperado:** 400 Bad Request, con el detalle `propietarioId: El propietario es obligatorio`.
**Resultado obtenido:** 400 Bad Request. El sistema detectó que faltaba el propietario y devolvió el mensaje esperado.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 113637" src="https://github.com/user-attachments/assets/459f43a3-7d2b-4653-bb1d-231dd2148b3d" />

**Estado:** ✅

### Prueba 6: Registrar bicicleta con propietarioId inválido
**Qué valida:** que se rechace un identificador de propietario con formato inválido.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "hola",
  "marca": "Merida",
  "modelo": "Crossway 20",
  "tipo": "urbana",
  "color": "gris",
  "numeroSerie": "MRD-CW20-33207",
  "caracteristicas": {
    "tamanoMarco": "L",
    "material": "aluminio",
    "tamanoRueda": "700c",
    "tipoFrenos": "disco mecánico",
    "transmision": "2x8"
  }
}
```
**Resultado esperado:** 400 Bad Request, con el detalle `propietarioId: El propietario debe ser un identificador válido`.
**Resultado obtenido:** 400 Bad Request. El sistema rechazó el identificador inválido y devolvió el detalle esperado.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 114021" src="https://github.com/user-attachments/assets/80362f3a-1c9a-4fc0-956b-3cb9d60aad63" />

**Estado:** ✅

### Prueba 7: Registrar bicicleta con propietarioId vacío
**Qué valida:** que un identificador de propietario vacío se detecte como dato obligatorio faltante y no válido.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "",
  "marca": "Cannondale",
  "modelo": "Synapse Carbon",
  "tipo": "ruta",
  "color": "rojo",
  "numeroSerie": "CND-SYN-77451",
  "caracteristicas": {
    "tamanoMarco": "56 cm",
    "material": "carbono",
    "tamanoRueda": "700c",
    "tipoFrenos": "disco hidráulico",
    "transmision": "2x11"
  }
}
```
**Resultado esperado:** 400 Bad Request, con los detalles de que el propietario es obligatorio y debe ser un identificador válido.
**Resultado obtenido:** 400 Bad Request. El sistema detectó ambas condiciones y devolvió los mensajes esperados.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 114211" src="https://github.com/user-attachments/assets/2d14fff6-8cd2-430c-9175-a4aabf334077" />

**Estado:** ✅

### Prueba 8: Registrar bicicleta sin marca
**Qué valida:** que no se pueda registrar una bicicleta sin el campo obligatorio `marca`.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "6b03a6a061db348cba15bdce",
  "modelo": "Aspect 950",
  "tipo": "montana",
  "color": "naranja",
  "numeroSerie": "ASP-950-55213",
  "caracteristicas": {
    "tamanoMarco": "S",
    "material": "aluminio",
    "tamanoRueda": "27.5",
    "tipoFrenos": "disco mecánico",
    "transmision": "3x8",
    "suspension": { "informacion": "Horquilla RockShox 30 Silver 100 mm", "recorrido": 100 }
  }
}
```
**Resultado esperado:** 400 Bad Request, con el detalle `marca: La marca es obligatoria`.
**Resultado obtenido:** 400 Bad Request. El sistema identificó la ausencia de la marca y devolvió el mensaje esperado.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 114423" src="https://github.com/user-attachments/assets/1cc1169c-0868-4acd-b599-5faacd1dfb4a" />

**Estado:** ✅

### Prueba 9: Registrar bicicleta sin modelo
**Qué valida:** que no se pueda registrar una bicicleta sin el campo obligatorio `modelo`.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "6b03a6a061db348cba15bdce",
  "marca": "Haibike",
  "tipo": "electrica",
  "color": "blanco",
  "numeroSerie": "HBK-TRK-90821",
  "caracteristicas": {
    "tamanoMarco": "L",
    "material": "aluminio",
    "tamanoRueda": "27.5",
    "tipoFrenos": "disco hidráulico",
    "transmision": "1x10",
    "bateria": { "capacidadWh": 500.0, "voltajeV": 36.0 },
    "motor": { "tipo": "trasero", "potenciaW": 250 }
  }
}
```
**Resultado esperado:** 400 Bad Request, con el detalle `modelo: El modelo es obligatorio`.
**Resultado obtenido:** 400 Bad Request. El sistema identificó la ausencia del modelo y devolvió el mensaje esperado.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 114623" src="https://github.com/user-attachments/assets/e6a4fae8-f5d8-4b74-8f67-a8ac8de84ff2" />

**Estado:** ✅

### Prueba 10: Registrar bicicleta sin color
**Qué valida:** que no se pueda registrar una bicicleta sin el campo obligatorio `color`.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "6b03a6a061db348cba15bdce",
  "marca": "Cube",
  "modelo": "Nature",
  "tipo": "urbana",
  "numeroSerie": "CUB-NAT-61034",
  "caracteristicas": {
    "tamanoMarco": "S",
    "material": "aluminio",
    "tamanoRueda": "28",
    "tipoFrenos": "V-brake",
    "transmision": "1x8"
  }
}
```
**Resultado esperado:** 400 Bad Request, con el detalle `color: El color es obligatorio`.
**Resultado obtenido:** 400 Bad Request. El sistema identificó la ausencia del color y devolvió el mensaje esperado.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 114816" src="https://github.com/user-attachments/assets/1f628acc-7bfb-4b9b-b667-31b68d635379" />

**Estado:** ✅

### Prueba 11: Registrar bicicleta sin tipo
**Qué valida:** que no se pueda registrar una bicicleta sin el campo obligatorio `tipo`.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "6b03a6a061db348cba15bdce",
  "marca": "Bianchi",
  "modelo": "Via Nirone",
  "color": "celeste",
  "numeroSerie": "BNC-VN-20987",
  "caracteristicas": {
    "tamanoMarco": "52 cm",
    "material": "aluminio",
    "tamanoRueda": "700c",
    "tipoFrenos": "caliper",
    "transmision": "2x10"
  }
}
```
**Resultado esperado:** 400 Bad Request, con el detalle `tipo: El tipo es obligatorio`.
**Resultado obtenido:** 400 Bad Request. El sistema identificó la ausencia del tipo y devolvió el mensaje esperado.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 114951" src="https://github.com/user-attachments/assets/4f4a2853-afbe-4eb7-bd17-6c407fb85601" />

**Estado:** ✅

### Prueba 12: Registrar bicicleta con marca compuesta solo por espacios
**Qué valida:** que no se acepte una marca cuyo valor contiene únicamente espacios en blanco.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "6b03a6a061db348cba15bdce",
  "marca": "   ",
  "modelo": "Domane AL 2",
  "tipo": "ruta",
  "color": "azul oscuro",
  "numeroSerie": "DMN-AL2-48120",
  "caracteristicas": {
    "tamanoMarco": "58 cm",
    "material": "aluminio",
    "tamanoRueda": "700c",
    "tipoFrenos": "disco mecánico",
    "transmision": "2x8"
  }
}
```
**Resultado esperado:** 400 Bad Request, con el detalle `marca: La marca es obligatoria`.
**Resultado obtenido:** 400 Bad Request. El sistema rechazó el valor compuesto por espacios y devolvió el mensaje esperado.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 115435" src="https://github.com/user-attachments/assets/ef3e21e6-a841-47cc-b5ed-4cc156cfe91a" />

**Estado:** ✅

### Prueba 13: Registrar bicicleta con tipo no permitido
**Qué valida:** que se rechacen los tipos de bicicleta que no están entre los valores permitidos.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "6b03a6a061db348cba15bdce",
  "marca": "Xiaomi",
  "modelo": "Mi Electric Scooter 3",
  "tipo": "patineta",
  "color": "negro",
  "numeroSerie": "XMI-S3-70555",
  "caracteristicas": {
    "tamanoMarco": "unico",
    "material": "aluminio",
    "tamanoRueda": "8.5",
    "tipoFrenos": "tambor",
    "bateria": { "capacidadWh": 275.0, "voltajeV": 36.0 },
    "motor": { "tipo": "trasero", "potenciaW": 300 }
  }
}
```
**Resultado esperado:** 400 Bad Request, con el detalle `tipo: El tipo debe ser urbana, ruta, montana o electrica`.
**Resultado obtenido:** 400 Bad Request. El sistema rechazó el tipo no permitido y devolvió el mensaje esperado.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 120042" src="https://github.com/user-attachments/assets/aeecc089-ddf6-46a4-9d18-543b65da2c9b" />

**Estado:** ✅

### Prueba 14: Registrar bicicleta sin características
**Qué valida:** que no se pueda registrar una bicicleta sin el objeto `caracteristicas`.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "6b03a6a061db348cba15bdce",
  "marca": "Raleigh",
  "modelo": "Classic",
  "tipo": "urbana",
  "color": "beige",
  "numeroSerie": "RLG-CL-84402"
}
```
**Resultado esperado:** 400 Bad Request, con el detalle `caracteristicas: Las características son obligatorias`.
**Resultado obtenido:** 400 Bad Request. El sistema identificó que faltaban las características y devolvió el mensaje esperado.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 120707" src="https://github.com/user-attachments/assets/47f20070-fb2d-49cd-a987-90a7f21ce458" />

**Estado:** ✅

### Prueba 15: Registrar bicicleta con características vacías
**Qué valida:** que se identifiquen los campos obligatorios faltantes cuando el objeto `caracteristicas` está vacío.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "6b03a6a061db348cba15bdce",
  "marca": "BMC",
  "modelo": "Roadmachine",
  "tipo": "ruta",
  "color": "negro mate",
  "numeroSerie": "BMC-RM-15309",
  "caracteristicas": {
    
  }
}
```
**Resultado esperado:** 400 Bad Request, con cuatro detalles que indican que son obligatorios el tamaño del marco, el material, el tamaño de rueda y el tipo de frenos.
**Resultado obtenido:** 400 Bad Request. El sistema identificó los cuatro campos faltantes y devolvió los detalles esperados.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 120902" src="https://github.com/user-attachments/assets/50c7694b-beaf-41e2-b037-e096ffa72eac" />

**Estado:** ✅

### Prueba 16: Registrar bicicleta sin tamaño de marco
**Qué valida:** que no se pueda registrar una bicicleta sin el campo obligatorio `tamanoMarco`.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "6b03a6a061db348cba15bdce",
  "marca": "Venzo",
  "modelo": "Thorn",
  "tipo": "montana",
  "color": "amarillo",
  "numeroSerie": "VNZ-TH-90214",
  "caracteristicas": {
    "material": "aluminio",
    "tamanoRueda": "27.5",
    "tipoFrenos": "disco mecánico",
    "transmision": "3x7",
    "suspension": { "informacion": "Horquilla Suntour XCM 80 mm", "recorrido": 80 }
  }
}
```
**Resultado esperado:** 400 Bad Request, con el detalle `caracteristicas.tamanoMarco: El tamaño del marco es obligatorio`.
**Resultado obtenido:** 400 Bad Request. El sistema identificó la ausencia del tamaño del marco y devolvió el mensaje esperado.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 121058" src="https://github.com/user-attachments/assets/92bb1a71-9d48-46de-80ae-5681b6558194" />

**Estado:** ✅

### Prueba 17: Registrar bicicleta sin material
**Qué valida:** que no se pueda registrar una bicicleta sin el campo obligatorio `material`.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "6b03a6a061db348cba15bdce",
  "marca": "Felt",
  "modelo": "FR30",
  "tipo": "ruta",
  "color": "negro",
  "numeroSerie": "FLT-FR30-66731",
  "caracteristicas": {
    "tamanoMarco": "54 cm",
    "tamanoRueda": "700c",
    "tipoFrenos": "caliper",
    "transmision": "2x9"
  }
}
```
**Resultado esperado:** 400 Bad Request, con el detalle `caracteristicas.material: El material es obligatorio`.
**Resultado obtenido:** 400 Bad Request. El sistema identificó la ausencia del material y devolvió el mensaje esperado.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 121256" src="https://github.com/user-attachments/assets/68172501-fb31-4be2-84f7-8c1414d8e044" />

**Estado:** ✅

### Prueba 18: Registrar bicicleta sin tamaño de rueda
**Qué valida:** que no se pueda registrar una bicicleta sin el campo obligatorio `tamanoRueda`.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "6b03a6a061db348cba15bdce",
  "marca": "Lapierre",
  "modelo": "Overvolt Trekking 4.4",
  "tipo": "electrica",
  "color": "verde",
  "numeroSerie": "LPR-OV44-52390",
  "caracteristicas": {
    "tamanoMarco": "M",
    "material": "aluminio",
    "tipoFrenos": "disco hidráulico",
    "transmision": "1x11",
    "bateria": { "capacidadWh": 500.0, "voltajeV": 36.0 },
    "motor": { "tipo": "central", "potenciaW": 250 }
  }
}
```
**Resultado esperado:** 400 Bad Request, con el detalle `caracteristicas.tamanoRueda: El tamaño de rueda es obligatorio`.
**Resultado obtenido:** 400 Bad Request. El sistema identificó la ausencia del tamaño de rueda y devolvió el mensaje esperado.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 121510" src="https://github.com/user-attachments/assets/81bd1df2-6eae-40c0-8bba-42bb25da1994" />

**Estado:** ✅

### Prueba 19: Registrar bicicleta sin tipo de frenos
**Qué valida:** que no se pueda registrar una bicicleta sin el campo obligatorio `tipoFrenos`.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "6b03a6a061db348cba15bdce",
  "marca": "Schwinn",
  "modelo": "Searcher 3",
  "tipo": "urbana",
  "color": "morado",
  "numeroSerie": "SCH-SR3-40718",
  "caracteristicas": {
    "tamanoMarco": "M",
    "material": "acero",
    "tamanoRueda": "700c",
    "transmision": "7 velocidades"
  }
}
```
**Resultado esperado:** 400 Bad Request, con el detalle `caracteristicas.tipoFrenos: El tipo de frenos es obligatorio`.
**Resultado obtenido:** 400 Bad Request. El sistema identificó la ausencia del tipo de frenos y devolvió el mensaje esperado.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 121659" src="https://github.com/user-attachments/assets/89a62531-3474-416a-953d-183253ce5e87" />

**Estado:** ✅

### Prueba 20: Registrar bicicleta de montaña con suspensión vacía
**Qué valida:** que se validen los campos obligatorios de la suspensión al registrar una bicicleta de montaña.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "6b03a6a061db348cba15bdce",
  "marca": "Norco",
  "modelo": "Storm 3",
  "tipo": "montana",
  "color": "azul",
  "numeroSerie": "NRC-ST3-27655",
  "caracteristicas": {
    "tamanoMarco": "XL",
    "material": "aluminio",
    "tamanoRueda": "29",
    "tipoFrenos": "disco hidráulico",
    "transmision": "1x11",
    "suspension": {}
  }
}
```
**Resultado esperado:** 400 Bad Request, con dos detalles que indican que la información y el recorrido de la suspensión son obligatorios.
**Resultado obtenido:** 400 Bad Request. El sistema identificó los dos datos faltantes de la suspensión y devolvió los mensajes esperados.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 121849" src="https://github.com/user-attachments/assets/ebc5418f-debf-4db6-9904-613370db2c1a" />

**Estado:** ✅

### Prueba 21: Registrar bicicleta eléctrica con batería sin voltaje
**Qué valida:** que no se pueda registrar una bicicleta eléctrica cuando falta el voltaje obligatorio de la batería.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "6b03a6a061db348cba15bdce",
  "marca": "Moustache",
  "modelo": "Friday 28",
  "tipo": "electrica",
  "color": "rojo",
  "numeroSerie": "MST-FR28-93140",
  "caracteristicas": {
    "tamanoMarco": "L",
    "material": "aluminio",
    "tamanoRueda": "28",
    "tipoFrenos": "disco hidráulico",
    "transmision": "1x10",
    "bateria": { "capacidadWh": 625.0 },
    "motor": { "tipo": "central", "potenciaW": 250 }
  }
}
```
**Resultado esperado:** 400 Bad Request, con el detalle `caracteristicas.bateria.voltajeV: El voltaje de la batería es obligatorio`.
**Resultado obtenido:** 400 Bad Request. El sistema identificó la ausencia del voltaje de la batería y devolvió el mensaje esperado.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 122103" src="https://github.com/user-attachments/assets/be1fc17e-7812-4620-b7ae-6d960bb8c606" />

**Estado:** ✅

### Prueba 22: Registrar bicicleta eléctrica con motor sin potencia
**Qué valida:** que no se pueda registrar una bicicleta eléctrica cuando falta la potencia obligatoria del motor.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "6b03a6a061db348cba15bdce",
  "marca": "Rockrider",
  "modelo": "E-ST 500",
  "tipo": "electrica",
  "color": "negro",
  "numeroSerie": "RKR-E500-18827",
  "caracteristicas": {
    "tamanoMarco": "M",
    "material": "aluminio",
    "tamanoRueda": "27.5",
    "tipoFrenos": "disco hidráulico",
    "transmision": "1x9",
    "bateria": { "capacidadWh": 504.0, "voltajeV": 36.0 },
    "motor": { "tipo": "central" }
  }
}
```
**Resultado esperado:** 400 Bad Request, con el detalle `caracteristicas.motor.potenciaW: La potencia del motor es obligatoria`.
**Resultado obtenido:** 400 Bad Request. El sistema identificó la ausencia de la potencia del motor y devolvió el mensaje esperado.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 122352" src="https://github.com/user-attachments/assets/05ae99ee-e6b0-44e6-9621-337656fe5ff0" />

**Estado:** ✅

### Prueba 23: Registrar bicicleta con propietario de rol técnico
**Qué valida:** que no se pueda asociar una bicicleta a un usuario cuyo rol sea diferente al de cliente.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "6b03b55361db348cba15bdd1",
  "marca": "GW",
  "modelo": "Shark",
  "tipo": "montana",
  "color": "negro",
  "numeroSerie": "GW-SHK-44891",
  "caracteristicas": {
    "tamanoMarco": "M",
    "material": "aluminio",
    "tamanoRueda": "27.5",
    "tipoFrenos": "disco mecánico",
    "transmision": "3x7",
    "suspension": { "informacion": "Horquilla de resorte 80 mm", "recorrido": 80 }
  }
}
```
**Resultado esperado:** 400 Bad Request, con el mensaje `El propietario debe ser un usuario con rol cliente`.
**Resultado obtenido:** 400 Bad Request. El sistema rechazó el registro porque el propietario no tiene el rol requerido y devolvió el mensaje esperado.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 122851" src="https://github.com/user-attachments/assets/272ae8dd-f82e-4aee-a5a8-2077170bce9d" />

**Estado:** ✅

### Prueba 24: Registrar bicicleta con propietario inexistente
**Qué valida:** que no se pueda registrar una bicicleta cuando el identificador corresponde a un propietario que no existe.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "000000000000000000000000",
  "marca": "Trek",
  "modelo": "Powerfly 5",
  "tipo": "electrica",
  "color": "azul marino",
  "numeroSerie": "TRK-PF5-72056",
  "caracteristicas": {
    "tamanoMarco": "L",
    "material": "aluminio",
    "tamanoRueda": "29",
    "tipoFrenos": "disco hidráulico",
    "transmision": "1x10",
    "bateria": { "capacidadWh": 625.0, "voltajeV": 36.0 },
    "motor": { "tipo": "central", "potenciaW": 250 }
  }
}
```
**Resultado esperado:** 400 Bad Request, con el mensaje `El propietario no existe`.
**Resultado obtenido:** 400 Bad Request. El sistema rechazó el registro porque el propietario no existe y devolvió el mensaje esperado.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 122536" src="https://github.com/user-attachments/assets/67b1aa39-fd60-493a-b506-e406fe794a62" />

**Estado:** ✅

### Prueba 25: Registrar bicicleta con propietario de rol coordinador
**Qué valida:** que no se pueda asociar una bicicleta a un usuario con rol coordinador, es decir, diferente al de cliente.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "6b03b5f161db348cba15bdd2",
  "marca": "GW",
  "modelo": "Shark",
  "tipo": "montana",
  "color": "negro",
  "numeroSerie": "GW-SHK-44891",
  "caracteristicas": {
    "tamanoMarco": "M",
    "material": "aluminio",
    "tamanoRueda": "27.5",
    "tipoFrenos": "disco mecánico",
    "transmision": "3x7",
    "suspension": { "informacion": "Horquilla de resorte 80 mm", "recorrido": 80 }
  }
}
```
**Resultado esperado:** 400 Bad Request, con el mensaje `El propietario debe ser un usuario con rol cliente`.
**Resultado obtenido:** 400 Bad Request. El sistema rechazó el registro porque el propietario no tiene el rol requerido y devolvió el mensaje esperado.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 123200" src="https://github.com/user-attachments/assets/523ecec7-9a71-4bdb-9bce-e73dbeabf20e" />

**Estado:** ✅

### Prueba 26: Registrar bicicleta de montaña sin suspensión
**Qué valida:** que se exija la información de suspensión para registrar una bicicleta de montaña.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "6b03a6a061db348cba15bdce",
  "marca": "Kona",
  "modelo": "Fire Mountain",
  "tipo": "montana",
  "color": "morado",
  "numeroSerie": "KON-FM-35162",
  "caracteristicas": {
    "tamanoMarco": "M",
    "material": "cromoly",
    "tamanoRueda": "26",
    "tipoFrenos": "V-brake",
    "transmision": "1x8"
  }
}
```
**Resultado esperado:** 400 Bad Request, con el mensaje `Una bicicleta de montaña requiere suspension`.
**Resultado obtenido:** 400 Bad Request. El sistema rechazó el registro porque la bicicleta de montaña no incluye suspensión y devolvió el mensaje esperado.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 123436" src="https://github.com/user-attachments/assets/a26ddcb1-7f2b-4b02-9a8c-c6bd74395996" />

**Estado:** ✅

### Prueba 27: Registrar bicicleta eléctrica sin batería ni motor
**Qué valida:** que no se pueda registrar una bicicleta eléctrica cuando faltan tanto la batería como el motor.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "6b03a6a061db348cba15bdce",
  "marca": "Cube",
  "modelo": "Kathmandu Hybrid One",
  "tipo": "electrica",
  "color": "gris",
  "numeroSerie": "CUB-KHO-60213",
  "caracteristicas": {
    "tamanoMarco": "XL",
    "material": "aluminio",
    "tamanoRueda": "28",
    "tipoFrenos": "disco hidráulico",
    "transmision": "1x10"
  }
}
```
**Resultado esperado:** 400 Bad Request, con el mensaje `Una bicicleta eléctrica requiere bateria y motor`.
**Resultado obtenido:** 400 Bad Request. El sistema rechazó el registro por la ausencia de la batería y el motor, y devolvió el mensaje esperado.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 123657" src="https://github.com/user-attachments/assets/23eca4c9-6d81-4ded-bdab-03cdb000ffda" />

**Estado:** ✅

### Prueba 28: Enviar texto en un campo que requiere un número
**Qué valida:** que se rechacen valores de texto cuando se espera un dato numérico en el campo `recorrido` de la suspensión.
**Petición:** POST `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:**
```json
{
  "propietarioId": "6b03a6a061db348cba15bdce",
  "marca": "Cannondale",
  "modelo": "Trail 5",
  "tipo": "montana",
  "color": "verde lima",
  "numeroSerie": "CND-TR5-56023",
  "caracteristicas": {
    "tamanoMarco": "L",
    "material": "aluminio",
    "tamanoRueda": "29",
    "tipoFrenos": "disco hidráulico",
    "transmision": "1x9",
    "suspension": { "informacion": "Horquilla SR Suntour XCT 100 mm", "recorrido": "abc" }
  }
}
```
**Resultado esperado:** 400 Bad Request, con el formato de error predeterminado de Spring.
**Resultado obtenido:** 400 Bad Request. El sistema rechazó el valor de texto enviado en el campo numérico y devolvió la respuesta de error esperada.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 124115" src="https://github.com/user-attachments/assets/15daa5e6-b59f-45f9-ad66-406967efe8ac" />

**Estado:** ✅

### Prueba 29: Consultar todas las bicicletas creadas exitosamente
**Qué valida:** que el sistema devuelva todas las bicicletas registradas.
**Petición:** GET `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:** No aplica.
**Resultado esperado:** 200 OK, con la lista de las bicicletas registradas.
**Resultado obtenido:** 200 OK. El sistema devolvió un arreglo JSON con las bicicletas creadas, incluyendo la Specialized Turbo Vado.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 124701" src="https://github.com/user-attachments/assets/eb673625-b212-4669-98c2-ddc9461320e4" />

**Estado:** ✅

### Prueba 30: Consultar bicicletas de Ana por su propietarioId
**Qué valida:** que el sistema devuelva las bicicletas asociadas a un propietario al consultar por su `propietarioId`.
**Petición:** GET `http://localhost:8080/UAO/apirest/bicicletas/?propietarioId=6b03a6a061db348cba15bdce`
**Body:** No aplica.
**Resultado esperado:** 200 OK, con la lista de las bicicletas asociadas al propietario indicado.
**Resultado obtenido:** 200 OK. El sistema devolvió las bicicletas del propietario, entre ellas la Specialized Turbo Vado y la Giant, asociadas al `propietarioId` consultado.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 125131" src="https://github.com/user-attachments/assets/c82452bc-ac38-4f05-8c94-46a4add2653f" />

**Estado:** ✅

### Prueba 31: Consultar bicicleta por su id
**Qué valida:** que el sistema devuelva una bicicleta específica al consultarla por su `id`.
**Petición:** GET `http://localhost:8080/UAO/apirest/bicicletas/6b03c1f896da86b910fc8eac`
**Body:** No aplica.
**Resultado esperado:** 200 OK, con la bicicleta correspondiente al `id` indicado.
**Resultado obtenido:** 200 OK. El sistema devolvió un único objeto con la bicicleta Specialized Turbo Vado y el `id` consultado.
<img width="500" height="500" alt="Captura de pantalla 2026-11-23 125502" src="https://github.com/user-attachments/assets/f9f10578-4290-4bca-9e9c-d5107c982264" />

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

### Pruebas del flujo Revisión de Entrega y Entrega (OrdenesServicio):
### Prueba 1: Intentar registrar revisión de entrega cuando la orden no está en `en_ejecucion`
**Qué valida:** que no se pueda realizar la revisión técnica de salida si la orden aún se encuentra en estados previos (`recibida`, `en_diagnostico`, `pendiente_autorizacion`) o cancelada.
**Petición:** PUT `http://localhost:8080/UAO/apirest/ordenes/6b047119c1400963ddaa03a6/revisionEntrega`
**Body:**
```json
{
  "usuarioId": "6b03b55361db348cba15bdd1",
  "puntosVerificados": [
    {
      "punto": "Prueba de asistencia del motor en banco",
      "resultado": "OK"
    }
  ],
  "aprobada": true,
  "recomendaciones": "Sin observaciones"
}
```
**Resultado esperado:** 409 Conflict indicando que solo se puede registrar la revisión de entrega cuando la orden está en estado `'en_ejecucion'`.
**Resultado obtenido:** 409 Conflict.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/2ee78c3f-8221-4ec3-a24d-41ee2aada08e" />

**Estado:** ✅

### Prueba 2: Intentar registrar revisión de entrega con trabajos pendientes de autorización
**Qué valida:** que el sistema bloquee la revisión de entrega mientras existan trabajos propuestos cuyo subdocumento `autorizacion` siga en `null` (sin decisión del cliente).
**Petición:** PUT `http://localhost:8080/UAO/apirest/ordenes/6b04b173b3bb99279ed86344/revisionEntrega`
**Body:**
```json
{
  "usuarioId": "6b03b55361db348cba15bdd1",
  "puntosVerificados": [
    {
      "punto": "Verificación final de los frenos nuevos",
      "resultado": "OK"
    }
  ],
  "aprobada": true,
  "recomendaciones": "Pendiente decisión del cliente sobre intervención adicional"
}
```
**Resultado esperado:** 409 Conflict indicando que no se puede realizar la revisión de entrega porque existen trabajos pendientes de autorización por el cliente.
**Resultado obtenido:** 409 Conflict.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/afe2f69b-cc56-4854-8244-cde18fafba92" />

**Estado:** ✅

### Prueba 3: Intentar registrar revisión de entrega con trabajos autorizados sin finalizar
**Qué valida:** la regla de negocio de que una orden no puede pasar a `lista_entrega` ni aprobar su revisión mientras exista algún trabajo con `autorizacion.decision: "autorizado"` cuya ejecución no esté en estado `finalizado`.
**Petición:** PUT `http://localhost:8080/UAO/apirest/ordenes/6b04b173b3bb99279ed86344/revisionEntrega`
**Body:**
```json
{
  "usuarioId": "6b03b55361db348cba15bdd1",
  "puntosVerificados": [
    {
      "punto": "Pedales",
      "resultado": "OK"
    }
  ],
  "aprobada": true,
  "recomendaciones": "Mantener limpieza constante para evitar deterioro temprano"
}
```
**Resultado esperado:** 409 Conflict indicando que no se puede realizar la revisión de entrega porque existen trabajos autorizados sin finalizar.
**Resultado obtenido:** 409 Conflict.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/fca49a99-d483-4c64-adf3-c7691b5d6456" />

**Estado:** ✅

### Prueba 4: Intentar registrar revisión de entrega con un usuario sin permisos (cliente o técnico no asignado)
**Qué valida:** que únicamente el coordinador o un técnico asignado a la orden puedan registrar la revisión de entrega.
**Petición:** PUT `http://localhost:8080/UAO/apirest/ordenes/6b04b173b3bb99279ed86344/revisionEntrega`
**Body:**
```json

```
**Resultado esperado:** 409 Conflict indicando que solo un coordinador o un técnico asignado a la orden puede registrar la revisión de entrega.
**Resultado obtenido:** 409 Conflict.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/73276c26-bb5f-4722-a0fb-3ce1f01912c7" />

**Estado:** ✅

### Prueba 5: Registrar revisión de entrega NO aprobada (`aprobada: false`)
**Qué valida:** que cuando la revisión de calidad detecta fallos (`aprobada: false`), se guarde el subdocumento `revisionEntrega` con los puntos verificados y observaciones, pero la orden permanezca en estado `en_ejecucion` sin pasar a `lista_entrega`.
**Petición:** PUT `http://localhost:8080/UAO/apirest/ordenes/6b04b173b3bb99279ed86344/revisionEntrega` 
**Body:**
```json
{
  "usuarioId": "6b03b55361db348cba15bdd1",
  "puntosVerificados": [
    {
      "punto": "Prueba general",
      "resultado": "cumple"
    }
  ],
  "aprobada": "false",
  "recomendaciones": "Ajustar recorrido de maneta de freno trasero antes de liberar para entrega"
}
```
**Resultado esperado:** 200 OK con `revisionEntrega.aprobada: false` y la orden manteniéndose en `estado: "en_ejecucion"`.
**Resultado obtenido:** 200 OK.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/3502aad5-0ce7-4405-a647-477a942270c8" />
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/e02ddf9f-570d-42e4-abfb-2bb303236614" />

**Estado:** ✅

### Prueba 6: Intentar registrar la entrega final cuando la orden aún no está en `lista_entrega`
**Qué valida:** que no se pueda entregar la bicicleta al cliente mientras la orden siga en `en_ejecucion` o sin una revisión de entrega aprobada.
**Petición:** PUT `http://localhost:8080/UAO/apirest/ordenes/6b04b173b3bb99279ed86344/entrega`
**Body:**
```json
{
  "usuarioId":"6b03b5f161db348cba15bdd2",
  "confirmacionRecepcionCliente": true
}
```
**Resultado esperado:** 409 Conflict indicando que solo se puede registrar la entrega cuando la orden está en estado `'lista_entrega'`.
**Resultado obtenido:** 409 Conflict.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/9f459ad6-2d70-4d72-8605-3ec2265c3b07" />

**Estado:** ✅

### Prueba 7: Registrar revisión de entrega APROBADA (`aprobada: true`)
**Qué valida:** que una vez todos los trabajos autorizados están en `finalizado` (ignorando los rechazados) y la revisión de salida es aprobada (`aprobada: true`), el sistema guarde `revisionEntrega` y cambie automáticamente el estado de la orden a `lista_entrega`, registrándolo en `historialEstados`.
**Petición:** PUT `http://localhost:8080/UAO/apirest/ordenes/6b04b173b3bb99279ed86344/revisionEntrega` 
**Body:**
```json
{
  "usuarioId": "6b03b55361db348cba15bdd1",
  "puntosVerificados": [
    {
      "punto": "Cadena nueva",
      "resultado": "cumple"
    },
    {
      "punto": "Cambio de pedales",
      "resultado": "cumple"
    }
  ],
  "aprobada": true,
  "recomendaciones": "Realizar revisiones periódicas a la cadena y a los pedales"
}
```
**Resultado esperado:** 200 OK con `revisionEntrega.aprobada: true`, cambio automático a `estado: "lista_entrega"` y nueva entrada en `historialEstados`.
**Resultado obtenido:** 200 OK.
```json
{
    "id": "6b04b173b3bb99279ed86344",
    "clienteId": "6b03c21296da86b910fc8ead",
    "bicicleta": {
        "bicicletaId": "6b03c26196da86b910fc8eb0",
        "marca": "Scott",
        "modelo": "Speedster 20"
    },
    "citaId": null,
    "fechaRecepcion": "2026-11-23T16:34:43.04",
    "fechaEstimadaEntrega": "2026-12-26T16:00:00",
    "coordinadorId": "6b03b5f161db348cba15bdd2",
    "tecnicosAsignados": [
        "6b03b55361db348cba15bdd1"
    ],
    "estado": "lista_entrega",
    "recepcion": {
        "problemaReportado": "Desajuste en cambios traseros y ruido al pedalear con fuerza",
        "condicionesObservadas": "Cadena con desgaste visible y pastillas de freno al 30%",
        "accesorios": [
            "Portacaramañola",
            "Luz trasera"
        ],
        "fotografias": [
            {
                "nombreArchivo": "ingreso_transmision.jpg",
                "ubicacion": "/uploads/ordenes/2026/11/ingreso_transmision.jpg",
                "descripcion": "Estado de la transmisión al ingreso"
            }
        ]
    },
    "hallazgos": [
        {
            "tecnicoId": "6b03b55361db348cba15bdd1",
            "componente": "Transmisión trasera y cadena",
            "condicion": "Cadena elongada y tensor descalibrado",
            "descripcion": "Al pedalear con fuerza la cadena salta entre piñones y genera ruido por desgaste excesivo",
            "prioridad": "alta",
            "observaciones": "Las pastillas de freno también presentan desgaste del 70%",
            "accionesRecomendadas": "Reemplazo de cadena, cambio de pastillas de freno y calibración de tensor trasero",
            "evidencias": [
                {
                    "nombreArchivo": "desgaste_cadena_transmision.jpg",
                    "ubicacion": "/uploads/diagnosticos/desgaste_cadena_transmision.jpg",
                    "descripcion": "Medición de elongación de cadena superior al límite recomendado"
                }
            ]
        }
    ],
    "historialEstados": [
        {
            "estado": "recibida",
            "fecha": "2026-11-23T16:34:43.04",
            "usuarioId": "6b03b5f161db348cba15bdd2",
            "observacion": "Orden creada al recibir la bicicleta"
        },
        {
            "estado": "en_diagnostico",
            "fecha": "2026-11-23T16:39:22.347",
            "usuarioId": "6b03b55361db348cba15bdd1",
            "observacion": "Técnico inicia revisión de la transmisión, cambios traseros y desgaste de cadena y frenos"
        },
        {
            "estado": "pendiente_autorizacion",
            "fecha": "2026-11-23T16:47:09.566",
            "usuarioId": "6b03b5f161db348cba15bdd2",
            "observacion": "Diagnóstico completado. Se envía presupuesto al cliente para autorizar cambio de cadena, pastillas de freno y ajuste de transmisión"
        },
        {
            "estado": "en_ejecucion",
            "fecha": "2026-11-23T16:47:25.483",
            "usuarioId": "6b03b55361db348cba15bdd1",
            "observacion": "Cliente autorizó los trabajos. Técnico inicia reemplazo de cadena, pastillas de freno y calibración de cambios traseros"
        },
        {
            "estado": "lista_entrega",
            "fecha": "2026-11-24T01:39:18.0926979",
            "usuarioId": "6b03b55361db348cba15bdd1",
            "observacion": "Realizar revisiones periódicas a la cadena y a los pedales"
        }
    ],
    "revisionEntrega": {
        "fecha": "2026-11-24T01:39:18.0926979",
        "puntosVerificados": [
            {
                "punto": "Cadena nueva",
                "resultado": "cumple"
            },
            {
                "punto": "Cambio de pedales",
                "resultado": "cumple"
            }
        ],
        "aprobada": true,
        "recomendaciones": "Realizar revisiones periódicas a la cadena y a los pedales"
    },
    "entrega": null
}
```

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/4bcc77b9-cb60-4673-b575-e281616b1981" />
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/6efeb43b-597c-474d-b0ef-c1950b02b251" />

**Estado:** ✅

### Prueba 8: Intentar registrar entrega sin confirmación de recepción del cliente (`confirmacionRecepcionCliente: false`)
**Qué valida:** que el cierre de la entrega exija explícitamente la confirmación afirmativa de recepción por parte del cliente.
**Petición:** PUT `http://localhost:8080/UAO/apirest/ordenes/6b04b173b3bb99279ed86344/entrega`
**Body:**
```json
{
  "usuarioId": "6b03b5f161db348cba15bdd2",
  "confirmacionRecepcionCliente": false
}
```
**Resultado esperado:** 400 Bad Request indicando que se requiere la confirmación de recepción del cliente para completar la entrega.
**Resultado obtenido:** 400 Bad Request.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/1392c569-7106-4e4f-9b99-460726d26639" />

**Estado:** ✅

### Prueba 9: Registrar entrega final exitosa (`entregada`)
**Qué valida:** el cierre formal de la orden de servicio en estado `lista_entrega` por parte del coordinador con confirmación del cliente, poblando el subdocumento `entrega` con la fecha actual y pasando la orden a estado `entregada`.
**Petición:** PUT `http://localhost:8080/UAO/apirest/ordenes/6b04b173b3bb99279ed86344/entrega`
**Body:**
```json
{
  "usuarioId": "6b03b5f161db348cba15bdd2",
  "confirmacionRecepcionCliente": true
}
```
**Resultado esperado:** 200 OK con `entrega.confirmacionRecepcionCliente: true`, `entrega.fecha` generada, `estado: "entregada"` y registro final en `historialEstados`.
**Resultado obtenido:** 200 OK.
```json
{
    "id": "6b04b173b3bb99279ed86344",
    "clienteId": "6b03c21296da86b910fc8ead",
    "bicicleta": {
        "bicicletaId": "6b03c26196da86b910fc8eb0",
        "marca": "Scott",
        "modelo": "Speedster 20"
    },
    "citaId": null,
    "fechaRecepcion": "2026-11-23T16:34:43.04",
    "fechaEstimadaEntrega": "2026-12-26T16:00:00",
    "coordinadorId": "6b03b5f161db348cba15bdd2",
    "tecnicosAsignados": [
        "6b03b55361db348cba15bdd1"
    ],
    "estado": "entregada",
    "recepcion": {
        "problemaReportado": "Desajuste en cambios traseros y ruido al pedalear con fuerza",
        "condicionesObservadas": "Cadena con desgaste visible y pastillas de freno al 30%",
        "accesorios": [
            "Portacaramañola",
            "Luz trasera"
        ],
        "fotografias": [
            {
                "nombreArchivo": "ingreso_transmision.jpg",
                "ubicacion": "/uploads/ordenes/2026/11/ingreso_transmision.jpg",
                "descripcion": "Estado de la transmisión al ingreso"
            }
        ]
    },
    "hallazgos": [
        {
            "tecnicoId": "6b03b55361db348cba15bdd1",
            "componente": "Transmisión trasera y cadena",
            "condicion": "Cadena elongada y tensor descalibrado",
            "descripcion": "Al pedalear con fuerza la cadena salta entre piñones y genera ruido por desgaste excesivo",
            "prioridad": "alta",
            "observaciones": "Las pastillas de freno también presentan desgaste del 70%",
            "accionesRecomendadas": "Reemplazo de cadena, cambio de pastillas de freno y calibración de tensor trasero",
            "evidencias": [
                {
                    "nombreArchivo": "desgaste_cadena_transmision.jpg",
                    "ubicacion": "/uploads/diagnosticos/desgaste_cadena_transmision.jpg",
                    "descripcion": "Medición de elongación de cadena superior al límite recomendado"
                }
            ]
        }
    ],
    "historialEstados": [
        {
            "estado": "recibida",
            "fecha": "2026-11-23T16:34:43.04",
            "usuarioId": "6b03b5f161db348cba15bdd2",
            "observacion": "Orden creada al recibir la bicicleta"
        },
        {
            "estado": "en_diagnostico",
            "fecha": "2026-11-23T16:39:22.347",
            "usuarioId": "6b03b55361db348cba15bdd1",
            "observacion": "Técnico inicia revisión de la transmisión, cambios traseros y desgaste de cadena y frenos"
        },
        {
            "estado": "pendiente_autorizacion",
            "fecha": "2026-11-23T16:47:09.566",
            "usuarioId": "6b03b5f161db348cba15bdd2",
            "observacion": "Diagnóstico completado. Se envía presupuesto al cliente para autorizar cambio de cadena, pastillas de freno y ajuste de transmisión"
        },
        {
            "estado": "en_ejecucion",
            "fecha": "2026-11-23T16:47:25.483",
            "usuarioId": "6b03b55361db348cba15bdd1",
            "observacion": "Cliente autorizó los trabajos. Técnico inicia reemplazo de cadena, pastillas de freno y calibración de cambios traseros"
        },
        {
            "estado": "lista_entrega",
            "fecha": "2026-11-24T01:39:18.092",
            "usuarioId": "6b03b55361db348cba15bdd1",
            "observacion": "Realizar revisiones periódicas a la cadena y a los pedales"
        },
        {
            "estado": "entregada",
            "fecha": "2026-11-24T01:49:37.3147778",
            "usuarioId": "6b03b5f161db348cba15bdd2",
            "observacion": "Bicicleta entregada al cliente"
        }
    ],
    "revisionEntrega": {
        "fecha": "2026-11-24T01:39:18.092",
        "puntosVerificados": [
            {
                "punto": "Cadena nueva",
                "resultado": "cumple"
            },
            {
                "punto": "Cambio de pedales",
                "resultado": "cumple"
            }
        ],
        "aprobada": true,
        "recomendaciones": "Realizar revisiones periódicas a la cadena y a los pedales"
    },
    "entrega": {
        "fecha": "2026-11-24T01:49:37.3147778",
        "confirmacionRecepcionCliente": true
    }
}
```
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/6a1bbffc-3b96-41d3-bb08-eb254360614a" />
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/df801f36-21cb-4852-aa02-46e0ddc0aac6" />

**Estado:** ✅

### Prueba 10: Intentar entregar nuevamente una orden que ya está en estado `entregada`
**Qué valida:** que una orden ya entregada no pueda volver a procesarse en el flujo de entrega.
**Petición:** PUT `http://localhost:8080/UAO/apirest/ordenes/6b04b173b3bb99279ed86344/entrega` 
**Body:**
```json
{
  "usuarioId": "6b03b5f161db348cba15bdd2",
  "confirmacionRecepcionCliente": false
}
```
**Resultado esperado:** 409 Conflict indicando que solo se puede registrar la entrega cuando la orden está en estado `'lista_entrega'`.
**Resultado obtenido:** 409 Conflict.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/fa7f7126-bcbf-4ecf-9d4c-55dda5dbc80e" />

**Estado:** ✅

## Pruebas Funcionales — Parte 1 (Revisión y Entrega) y Parte 2 (Garantías y Valoración)

### Prueba 1: Asociar garantía de servicio al finalizar la ejecución de un trabajo
**Qué valida:** Verifica que al registrar o actualizar la ejecución de un trabajo autorizado en estado `finalizado` (mientras la orden sigue en `en_ejecucion`), el sistema asocie correctamente el subdocumento `garantia` con su duración en días, fecha de inicio automática, condiciones y exclusiones[cite: 18, 21, 24].

**Petición:** `PUT http://localhost:8080/UAO/apirest/trabajosOrden/{{trabajoId}}/ejecucion`[cite: 23]

**Body:**
```json
{
  "tecnicoId": "{{tecnicoId}}",
  "fechaInicio": "2026-11-24T09:00:00",
  "fechaFinalizacion": "2026-11-24T10:30:00",
  "estado": "finalizado",
  "descripcionRealizada": "Cadena Shimano 12v instalada y cambios calibrados",
  "repuestosUtilizados": [
    {
      "repuestoId": "{{repuestoId}}",
      "cantidad": 1
    }
  ],
  "garantia": {
    "duracion": 30,
    "condiciones": "Cubre desajustes de indexado o defectos de montaje en la transmisión",
    "exclusiones": "No cubre desgaste normal, golpes por caída ni falta de lubricación"
  }
}
```
**Resultado esperado:** Código HTTP `200 OK`[cite: 23]. El objeto `TrabajoOrdenResponseDTO` retorna `ejecucion.estado` en `"finalizado"` y el objeto `garantia` poblado con `duracion: 30`, `fechaInicio` igual a `fechaFinalizacion` (`2026-11-24T10:30:00`), `condiciones` y `exclusiones`[cite: 24].

**Resultado obtenido:** 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/7bfc8c6f-f641-4dbb-b6e9-02e93d5b96df" />


**Estado:** ✅

### Prueba 2: Registrar revisión de entrega aprobada
**Qué valida:** Verifica que un técnico asignado o coordinador pueda registrar los puntos verificados (`cumple` o `no_cumple`) al finalizar todos los trabajos autorizados de una orden en `en_ejecucion`, cambiando automáticamente el estado de la orden a `lista_entrega` y dejando trazabilidad en `historialEstados`[cite: 3, 10, 17].

**Petición:** `PUT http://localhost:8080/UAO/apirest/ordenes/{{ordenId}}/revisionEntrega`[cite: 2]

**Body:**
```json
{
  "usuarioId": "{{tecnicoId}}",
  "puntosVerificados": [
    {
      "punto": "Sincronización de cambios en los 12 piñones",
      "resultado": "cumple"
    },
    {
      "punto": "Presión y purga de freno hidráulico trasero",
      "resultado": "cumple"
    }
  ],
  "aprobada": true,
  "recomendaciones": "Lubricar cadena cada 150 km en seco y revisar presión de llantas"
}
```
**Resultado esperado:** Código HTTP `200 OK`[cite: 2]. La orden cambia su campo `estado` a `"lista_entrega"`, incluye el objeto `revisionEntrega` con `aprobada: true` y registra el nuevo evento en `historialEstados`[cite: 7, 10].

**Resultado obtenido:** 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/4d455c6d-81fc-41b2-bd18-0e9767fc7269" />

**Estado:** ✅

### Prueba 3: Registrar entrega final de la bicicleta al cliente
**Qué valida:** Verifica que únicamente un usuario con rol `coordinador` pueda registrar la entrega física de una orden en estado `lista_entrega` con confirmación de recepción del cliente (`true`), cerrando el ciclo de la orden en estado `entregada`[cite: 6, 11, 18].

**Petición:** `PUT http://localhost:8080/UAO/apirest/ordenes/{{ordenId}}/entrega`[cite: 3]

**Body:**
```json
{
  "usuarioId": "{{coordinadorId}}",
  "confirmacionRecepcionCliente": true
}
```
**Resultado esperado:** Código HTTP `200 OK`[cite: 3]. La orden actualiza su `estado` a `"entregada"`, almacena el subdocumento `entrega` con fecha actual y `confirmacionRecepcionCliente: true`, y agrega el cierre en `historialEstados`[cite: 8, 11].

**Resultado obtenido:** 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/ef4c82fa-0c8f-4eea-a5d4-104699cd80db" />


**Estado:** ✅

### Prueba 4: Registrar valoración del servicio por parte del cliente
**Qué valida:** Verifica que el cliente propietario de una orden en estado `entregada` pueda calificar el servicio recibido (escala de 1 a 5) junto con comentarios y sugerencias[cite: 18].

**Petición:** `PUT http://localhost:8080/UAO/apirest/ordenes/{{ordenId}}/valoracion`

**Body:**
```json
{
  "usuarioId": "{{clienteId}}",
  "calificacion": 5,
  "comentarios": "Excelente atención y entrega puntual, la transmisión quedó muy suave",
  "sugerencias": "Enviar recordatorio por WhatsApp para el próximo mantenimiento preventivo"
}
```
**Resultado esperado:** Código HTTP `200 OK`. La respuesta incluye el objeto `valoracionServicio` con `calificacion: 5`, `comentarios`, `sugerencias` y la `fecha` de registro.

**Resultado obtenido:** 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/8714dfa2-da21-4dbc-a879-d06b8b417992" />


**Estado:** ✅

### Prueba 5: Validar restricción de única valoración por orden y cliente
**Qué valida:** Verifica la regla de negocio que impide registrar más de una valoración sobre una misma orden de servicio ya calificada[cite: 18].

**Petición:** `PUT http://localhost:8080/UAO/apirest/ordenes/{{ordenId}}/valoracion`

**Body:**
```json
{
  "usuarioId": "{{clienteId}}",
  "calificacion": 4,
  "comentarios": "Intento de segunda valoración sobre la misma orden",
  "sugerencias": "Ninguna"
}
```
**Resultado esperado:** Código HTTP `409 Conflict` con el mensaje `"Esta orden de servicio ya cuenta con una valoración registrada"`.

**Resultado obtenido:** 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/8c08141d-356d-4113-9a88-c7b2bc2048e8" />


**Estado:** ✅

### Prueba 6: Registrar solicitud de garantía vinculada a un trabajo finalizado
**Qué valida:** Verifica que se pueda crear una reclamación de garantía asociada a un `trabajoId` finalizado cuya garantía se encuentre vigente, adjuntando la descripción de la falla y sus evidencias[cite: 14, 18].

**Petición:** `POST http://localhost:8080/UAO/apirest/solicitudesGarantia/`[cite: 12]

**Body:**
```json
{
  "trabajoId": "{{trabajoId}}",
  "descripcion": "Se escucha un leve roce en el piñón 11 al pedalear con fuerza",
  "evidencias": [
    {
      "nombreArchivo": "roce_cadena.mp4",
      "descripcion": "Video corto mostrando el ruido en el piñón pequeño",
      "ubicacion": "/uploads/garantias/2026/11/roce_cadena.mp4"
    }
  ]
}
```
**Resultado esperado:** Código HTTP `201 Created`[cite: 12]. Retorna la solicitud creada con su `id` (guardar como `{{solicitudId}}`), `estado: "registrada"`, `fecha` automática y la lista de `evidencias`[cite: 13].

**Resultado obtenido:** 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/df041843-bfca-4bce-9a5f-9c6bd67005cc" />


**Estado:** ✅

### Prueba 7: Consultar solicitudes de garantía por trabajo
**Qué valida:** Verifica que el sistema permita consultar el historial de reclamaciones de garantía vinculadas a un trabajo específico sin alterar la información del trabajo original[cite: 12, 18].

**Petición:** `GET http://localhost:8080/UAO/apirest/solicitudesGarantia/?trabajoId={{trabajoId}}`[cite: 12]

**Body:**
```json
{}
```
**Resultado esperado:** Código HTTP `200 OK`[cite: 12]. Retorna un arreglo JSON con las solicitudes registradas para `{{trabajoId}}`[cite: 12, 13].

**Resultado obtenido:** 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/4a916177-b0f5-4ba0-8588-229ae4305b16" />


**Estado:** ✅

### Prueba 8: Resolver solicitud de garantía
**Qué valida:** Verifica que el taller/coordinador pueda documentar la resolución de una solicitud de garantía, indicando si procede (`true`) y la solución aplicada, pasando su estado a `resuelta`[cite: 12, 15, 18].

**Petición:** `PUT http://localhost:8080/UAO/apirest/solicitudesGarantia/{{solicitudId}}/resolucion`[cite: 12]

**Body:**
```json
{
  "estado": "resuelta",
  "procede": true,
  "solucionAplicada": "Se recalibró el tornillo de tensión B-tension y se ajustó la guaya del tensor trasero sin costo"
}
```
**Resultado esperado:** Código HTTP `200 OK`[cite: 12]. Retorna el documento actualizado con `estado: "resuelta"`, `procede: true` y `solucionAplicada` registrada[cite: 13].

**Resultado obtenido:** 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/be0bd260-0ab5-436e-9c45-0a7ba2878804" />


**Estado:** ✅


### Pruebas de estadísticas:

### Prueba 1: Consultar ranking de servicios más solicitados
**Qué valida:** que la agregación agrupe los trabajos asociados a servicios del catálogo, cuente tanto el total de solicitudes como los autorizados, y los ordene de mayor a menor demanda.
**Petición:** GET `http://localhost:8080/UAO/apirest/estadisticas/serviciosMasSolicitados`
**Body:** No aplica.
**Resultado esperado:** 200 OK con el arreglo de servicios ordenado descendentemente por cantidadSolicitudes, incluyendo servicioId, nombreServicio y cantidadAutorizados, en este caso solo se muestran 2 de los 4 servicios que hay en la base de datos ya que son los únicos que se han pedido hasta el momento.
**Resultado obtenido:** 200 OK.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/9b6b67fd-f50b-4f03-a27e-97597bca9b4d" />
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/15c5c9ba-af51-4aa3-8cfd-436265f59dad" />

**Estado:** ✅

### Prueba 2: Consultar conteo de órdenes agrupadas por estado
**Qué valida:** que la agregación agrupe todas las órdenes de servicio según su `estado` actual y las ordene descendentemente por cantidad.
**Petición:** GET `http://localhost:8080/UAO/apirest/estadisticas/ordenesPorEstado`
**Body:** No aplica.
**Resultado esperado:** 200 OK con el listado de estados (`entregada`, `en_ejecucion`, `recibida`, etc.) y su respectivo conteo (`cantidad`).
**Resultado obtenido:** 200 OK.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/2403fa25-0290-41e4-bc18-1d2ddf328549" />

**Estado:** ✅

### Prueba 3: Consultar métricas de tiempos de atención
**Qué valida:** que la agregación calcule correctamente la diferencia de tiempo entre `fechaRecepcion` y `entrega.fecha` en las órdenes en estado `entregada`, obteniendo total, promedio en horas y días, mínimo y máximo.
**Petición:** GET `http://localhost:8080/UAO/apirest/estadisticas/tiemposAtencion`
**Body:** No aplica.
**Resultado esperado:** 200 OK con el objeto JSON conteniendo `totalOrdenesEntregadas`, `promedioHorasAtencion`, `promedioDiasAtencion`, `minimoHorasAtencion` y `maximoHorasAtencion`.
**Resultado obtenido:** 200 OK.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/757709cd-3d9c-4c3b-b71e-ed03f6fb05c5" />

**Estado:** ✅

### Prueba 4: Consultar resumen y distribución de valoraciones
**Qué valida:** que la agregación procese las calificaciones registradas en `valoracionServicio` sobre las órdenes entregadas, calculando el total, promedio, calificación mínima, máxima y el desglose por estrellas (de 5 a 1).
**Petición:** GET `http://localhost:8080/UAO/apirest/estadisticas/valoraciones`
**Body:** No aplica.
**Resultado esperado:** 200 OK con el objeto JSON conteniendo `totalValoraciones`, `promedioCalificacion`, `calificacionMinima`, `calificacionMaxima` y el arreglo `distribucion`.
**Resultado obtenido:** 200 OK.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/4a858bb0-0cef-4e64-ab7a-3ff3f5ff2c77" />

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

### Prueba 9: Consultar estadísticas de servicios más solicitados y autorizados
**Qué valida:** Verifica que el endpoint `GET /UAO/apirest/estadisticas/serviciosMasSolicitados` agregue los trabajos en `trabajosOrden` con servicio de catálogo asociado, contabilizando el total de solicitudes (`cantidadSolicitudes`), los autorizados (`cantidadAutorizados`) y ordenando de mayor a menor demanda.

**Petición:** `GET http://localhost:8080/UAO/apirest/estadisticas/serviciosMasSolicitados`

**Body:** No aplica
**Resultado esperado:** Código HTTP `200 OK`. Retorna un arreglo JSON con objetos que incluyen `servicioId`, `nombreServicio`, `cantidadSolicitudes` y `cantidadAutorizados`, ordenados de mayor a menor `cantidadSolicitudes`.

**Resultado obtenido:** 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/b3aaa150-9e08-4a52-aec3-82c64ffcee00" />

**Estado:** ✅

### Prueba 10: Consultar distribución de órdenes de servicio por estado
**Qué valida:** Verifica que el endpoint `GET /UAO/apirest/estadisticas/ordenesPorEstado` agrupe las órdenes de `ordenesServicio` según su `estado` actual y retorne la cantidad de órdenes por cada estado, ordenada de mayor a menor.

**Petición:** `GET http://localhost:8080/UAO/apirest/estadisticas/ordenesPorEstado`

**Body:** No aplica
**Resultado esperado:** Código HTTP `200 OK`. Retorna un arreglo JSON con pares `estado` y `cantidad` (por ejemplo `entregada`, `en_ejecucion`, `lista_entrega`, etc.) ordenados de mayor a menor cantidad.

**Resultado obtenido:** 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/b0d8763d-fcf5-42fc-964f-3cd7c924d981" />


**Estado:** ✅

### Prueba 11: Consultar tiempos promedio, mínimo y máximo de atención en órdenes entregadas
**Qué valida:** Verifica que el endpoint `GET /UAO/apirest/estadisticas/tiemposAtencion` calcule sobre las órdenes en estado `entregada` (con `fechaRecepcion` y `entrega.fecha`) el total de órdenes entregadas, el promedio en horas y días, y los valores mínimo y máximo en horas.

**Petición:** `GET http://localhost:8080/UAO/apirest/estadisticas/tiemposAtencion`

**Body:** No aplica
**Resultado esperado:** Código HTTP `200 OK`. Retorna el objeto con `totalOrdenesEntregadas`, `promedioHorasAtencion`, `promedioDiasAtencion`, `minimoHorasAtencion` y `maximoHorasAtencion` (o ceros si aún no hay órdenes entregadas con ambas fechas).

**Resultado obtenido:** 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/1574e920-1e4d-4d88-b1a1-b4130d889b3f" />


**Estado:** ✅

### Prueba 12: Consultar estadísticas y distribución de valoraciones del servicio
**Qué valida:** Verifica que el endpoint `GET /UAO/apirest/estadisticas/valoraciones` consolide el resumen de calificaciones registradas en `valoracionServicio` (`totalValoraciones`, `promedioCalificacion`, `calificacionMinima`, `calificacionMaxima`) junto con la `distribucion` por puntaje.

**Petición:** `GET http://localhost:8080/UAO/apirest/estadisticas/valoraciones`

**Body:** No aplica
**Resultado esperado:** Código HTTP `200 OK`. Retorna el objeto de estadísticas de valoraciones con el resumen general y la lista `distribucion` ordenada por `calificacion` descendente.

**Resultado obtenido:** 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/bbb918d2-ccc5-452d-ab99-65782144598b" />


**Estado:** ✅