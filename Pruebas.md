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
**Qué valida:** que el sistema permita registrar una bicicleta de montaña con sus características específicas, incluyendo la información de la suspensión.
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
**Resultado esperado:** 201 Created. La bicicleta debe registrarse correctamente con sus características y la información de la suspensión.
**Resultado obtenido:** 201 Created. La bicicleta de montaña se registró correctamente, incluyendo los datos de la suspensión.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/cee7fb75-635a-4f4f-a324-a1dc16c48711" />
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/003826c9-3108-4c03-856f-c5eb1f7f3681" />

**Estado:** ✅

### Prueba 3: Registrar bicicleta urbana
**Qué valida:** que el sistema permita registrar una bicicleta de tipo urbana con sus características correspondientes.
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
**Resultado esperado:** 201 Created. La bicicleta debe registrarse correctamente y los campos opcionales que no correspondan deben aparecer en null.
**Resultado obtenido:** 201 Created. La bicicleta urbana se registró correctamente y los campos opcionales se devolvieron como se esperaba.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/02a51c42-807f-4603-90d5-3c8b5aef58bb" />
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/49b9112a-d1e0-405a-96ec-81a50e41b61f" />

**Estado:** ✅

### Prueba 4: Registrar bicicleta de ruta sin número de serie ni transmisión
**Qué valida:** que el sistema permita registrar una bicicleta de ruta sin proporcionar los campos opcionales numeroSerie y transmision.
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
**Resultado esperado:** 201 Created. La bicicleta debe registrarse correctamente, con numeroSerie y transmision en null.
**Resultado obtenido:** 201 Created. La bicicleta se registró correctamente y los campos omitidos aparecieron en null.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/ab5ca360-5c76-49b6-b11b-adaca9a9cb53" />
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/8b149981-97e7-4dd3-ac89-a1094388e653" />

**Estado:** ✅

### Prueba 5: Registrar bicicleta sin propietarioId
**Qué valida:** que el sistema no permita registrar una bicicleta cuando no se proporciona el identificador del propietario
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
**Resultado esperado:** 400 Bad Request, con el detalle propietarioId: El propietario es obligatorio.
**Resultado obtenido:** 400 Bad Request. El sistema identificó que faltaba el propietario y devolvió el mensaje de validación esperado.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/f58abcc3-2fea-4488-94f7-8f2bc9eea08a" />

**Estado:** ✅

### Prueba 6: Registrar bicicleta con propietarioId inválido
**Qué valida:** que el sistema rechace un identificador de propietario que no tenga un formato válido.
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
**Resultado esperado:** 400 Bad Request, con el detalle propietarioId: El propietario debe ser un identificador válido.
**Resultado obtenido:** 400 Bad Request. El sistema rechazó el identificador inválido y devolvió el detalle esperado.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/97389bdf-54e8-49e3-ab77-ba75c08f9246" />

**Estado:** ✅

### Prueba 7: Registrar bicicleta con propietarioId vacío
**Qué valida:** que el sistema identifique un identificador de propietario vacío como un dato obligatorio faltante y no válido.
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
**Resultado esperado:** 400 Bad Request, con los detalles correspondientes a que el propietario es obligatorio y debe ser un identificador válido.
**Resultado obtenido:** 400 Bad Request. El sistema detectó ambas condiciones y devolvió los mensajes de validación esperados.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/6387968e-f60a-4baa-8874-9e39aff4026c" />

**Estado:** ✅

### Prueba 8: Registrar bicicleta sin marca
**Qué valida:** que el sistema no permita registrar una bicicleta cuando falta el campo obligatorio marca.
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
**Resultado esperado:** 400 Bad Request, con el detalle marca: La marca es obligatoria.
**Resultado obtenido:** 400 Bad Request. El sistema identificó la ausencia de la marca y devolvió el mensaje esperado.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/262c90d4-c712-4c67-961b-a992137aada4" />

**Estado:** ✅

### Prueba 9: Registrar bicicleta sin modelo 
**Qué valida:** que el sistema no permita registrar una bicicleta cuando falta el campo obligatorio modelo.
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
**Resultado esperado:** 400 Bad Request, con el detalle modelo: El modelo es obligatorio.
**Resultado obtenido:** 400 Bad Request. El sistema identificó la ausencia del modelo y devolvió el mensaje esperado.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/a9316808-e933-46bf-86f1-323bd83a40fa" />

**Estado:** ✅

### Prueba 10: Registrar bicicleta sin color
**Qué valida:** que el sistema no permita registrar una bicicleta cuando falta el campo obligatorio color.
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
**Resultado esperado:** 400 Bad Request, con el detalle color: El color es obligatorio.
**Resultado obtenido:** 400 Bad Request. El sistema identificó la ausencia del color y devolvió el mensaje esperado.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/f9024cba-6403-4c0d-bf39-40154b4ac376" />

**Estado:** ✅

### Prueba 11: Registrar bicicleta sin tipo
**Qué valida:** que el sistema no permita registrar una bicicleta cuando falta el campo obligatorio tipo.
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
**Resultado esperado:** 400 Bad Request, con el detalle tipo: El tipo es obligatorio.
**Resultado obtenido:** 400 Bad Request. El sistema identificó la ausencia del tipo y devolvió el mensaje esperado.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/43eb8b7d-5b49-4679-b4c1-f271f2d189c5" />

**Estado:** ✅

### Prueba 12: Registrar bicicleta con marca compuesta solo por espacios
**Qué valida:** que el sistema no acepte una marca cuyo valor contiene únicamente espacios en blanco.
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
**Resultado esperado:** 400 Bad Request, con el detalle marca: La marca es obligatoria.
**Resultado obtenido:** 400 Bad Request. El sistema rechazó el valor compuesto por espacios y devolvió el mensaje esperado.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/bd772eed-ef84-4d78-99b7-cb1f63dd48c9" />

**Estado:** ✅

### Prueba 13: Registrar bicicleta con tipo no permitido
**Qué valida:** que el sistema rechace los tipos de bicicleta que no se encuentran entre los valores permitidos.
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
**Resultado esperado:** 400 Bad Request, con el detalle tipo: El tipo debe ser urbana, ruta, montana o electrica.
**Resultado obtenido:** 400 Bad Request. El sistema rechazó el tipo no permitido y devolvió el mensaje esperado.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/fb0d1146-10e4-46a4-ad72-cb56d4b5a48d" />

**Estado:** ✅

### Prueba 14: Registrar bicicleta sin características
**Qué valida:** que el sistema no permita registrar una bicicleta cuando no se proporciona el objeto caracteristicas.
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
**Resultado esperado:** 400 Bad Request, con el detalle caracteristicas: Las características son obligatorias.
**Resultado obtenido:** 400 Bad Request. El sistema identificó que faltaban las características y devolvió el mensaje esperado.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/41a02fd3-0ccb-4ad7-a05e-ca49b89c4a4e" />

**Estado:** ✅

### Prueba 15: Registrar bicicleta con características vacías
**Qué valida:** que el sistema identifique los campos obligatorios faltantes cuando el objeto caracteristicas se encuentra vacío.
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
**Resultado obtenido:** 400 Bad Request. El sistema identificó los cuatro campos obligatorios faltantes y devolvió los detalles esperados.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/59b98b69-2a29-4a3a-8d41-38880ef3b8b5" />

**Estado:** ✅

### Prueba 16: Registrar bicicleta sin tamaño de marco 
**Qué valida:** que el sistema no permita registrar una bicicleta cuando falta el campo obligatorio tamanoMarco.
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
**Resultado esperado:** 400 Bad Request, con el detalle caracteristicas.tamanoMarco: El tamaño del marco es obligatorio.
**Resultado obtenido:** 400 Bad Request. El sistema identificó la ausencia del tamaño del marco y devolvió el mensaje esperado.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/a5252946-158d-4637-a178-2daa9bc1096c" />

**Estado:** ✅

### Prueba 17: Registrar bicicleta sin material 
**Qué valida:** que el sistema no permita registrar una bicicleta cuando falta el campo obligatorio material.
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
**Resultado esperado:** 400 Bad Request, con el detalle caracteristicas.material: El material es obligatorio. 
**Resultado obtenido:** 400 Bad Request. El sistema identificó la ausencia del material y devolvió el mensaje esperado.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/81f92744-208f-4ee2-a4a0-f3964cd965af" />

**Estado:** ✅

### Prueba 18: Registrar bicicleta sin tamaño de rueda
**Qué valida:** que el sistema no permita registrar una bicicleta cuando falta el campo obligatorio tamanoRueda.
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
**Resultado esperado:** 400 Bad Request, con el detalle caracteristicas.tamanoRueda: El tamaño de rueda es obligatorio.
**Resultado obtenido:** 400 Bad Request. El sistema identificó la ausencia del tamaño de rueda y devolvió el mensaje esperado. 
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/c8876a79-843c-4550-9e8b-69c1902f74be" />

**Estado:** ✅

### Prueba 19: Registrar bicicleta sin tipo de frenos
**Qué valida:** que el sistema no permita registrar una bicicleta cuando falta el campo obligatorio tipoFrenos.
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
**Resultado esperado:** 400 Bad Request, con el detalle caracteristicas.tipoFrenos: El tipo de frenos es obligatorio.
**Resultado obtenido:** 400 Bad Request. El sistema identificó la ausencia del tipo de frenos y devolvió el mensaje esperado.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/99212d1f-5528-40c9-a5e1-f3e0d12c0ba0" />

**Estado:** ✅

### Prueba 20: Registrar bicicleta de montaña con suspensión vacía
**Qué valida:** que el sistema valide los campos obligatorios de la suspensión cuando se registra una bicicleta de montaña. 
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
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/0073e31b-383d-4f4e-ad1d-3e511d542a4d" />

**Estado:** ✅

### Prueba 21: Registrar bicicleta eléctrica con batería sin voltaje
**Qué valida:** que el sistema no permita registrar una bicicleta eléctrica cuando falta el voltaje obligatorio de la batería.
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
**Resultado esperado:** 400 Bad Request, con el detalle caracteristicas.bateria.voltajeV: El voltaje de la batería es obligatorio.
**Resultado obtenido:** 400 Bad Request. El sistema identificó la ausencia del voltaje de la batería y devolvió el mensaje esperado.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/856adafb-7e7a-4556-ae30-667416548d82" />

**Estado:** ✅

### Prueba 22: Registrar bicicleta eléctrica con motor sin potencia 
**Qué valida:** que el sistema no permita registrar una bicicleta eléctrica cuando falta la potencia obligatoria del motor.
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
**Resultado esperado:** 400 Bad Request, con el detalle caracteristicas.motor.potenciaW: La potencia del motor es obligatoria.
**Resultado obtenido:** 400 Bad Request. El sistema identificó la ausencia de la potencia del motor y devolvió el mensaje esperado.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/dd286be6-ad17-45c4-af6d-36c01faeee95" />

**Estado:** ✅

### Prueba 23: Registrar bicicleta con propietario inexistente
**Qué valida:** que el sistema no permita registrar una bicicleta cuando el identificador proporcionado corresponde a un propietario que no existe.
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
**Resultado esperado:** 400 Bad Request, con el mensaje El propietario no existe.
**Resultado obtenido:** 400 Bad Request. El sistema rechazó el registro porque el propietario no existe y devolvió el mensaje esperado.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/da478ec8-2a66-4add-adc1-7bd4abb551d7" />

**Estado:** ✅

### Prueba 24: Registrar bicicleta con propietario de rol técnico
**Qué valida:** que el sistema no permita asociar una bicicleta a un usuario que tenga un rol diferente al de cliente.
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
**Resultado esperado:** 400 Bad Request, con el mensaje El propietario debe ser un usuario con rol cliente.
**Resultado obtenido:** 400 Bad Request. El sistema rechazó el registro porque el propietario no tiene el rol requerido y devolvió el mensaje esperado.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/52396789-dced-42a8-af4b-a72b34f9fb98" />

**Estado:** ✅

### Prueba 25: Registrar bicicleta con propietario de rol coordinador
**Qué valida:** que el sistema no permita asociar una bicicleta a un usuario que tenga un rol diferente al de cliente.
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
**Resultado esperado:** 400 Bad Request, con el mensaje El propietario debe ser un usuario con rol cliente. 
**Resultado obtenido:** 400 Bad Request. El sistema rechazó el registro porque el propietario no tiene el rol requerido y devolvió el mensaje esperado.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/780f91f9-6315-4cee-a786-5592fd7dc526" />

**Estado:** ✅

### Prueba 25: Registrar bicicleta de montaña sin suspensión
**Qué valida:** que el sistema exija la información de suspensión para registrar una bicicleta de montaña.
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
**Resultado esperado:** 400 Bad Request, con el mensaje Una bicicleta de montaña requiere suspension.
**Resultado obtenido:** 400 Bad Request. El sistema rechazó el registro porque la bicicleta de montaña no incluye suspensión y devolvió el mensaje esperado.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/28aaf196-efd2-485e-b32d-02dfa26f0934" />

**Estado:** ✅

### Prueba 26: Registrar bicicleta eléctrica sin batería ni motor
**Qué valida:** que el sistema no permita registrar una bicicleta eléctrica cuando faltan tanto la batería como el motor.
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
**Resultado esperado:** 400 Bad Request, con el mensaje Una bicicleta eléctrica requiere bateria y motor.
**Resultado obtenido:** 400 Bad Request. El sistema rechazó el registro por la ausencia de la batería y devolvió el mensaje esperado.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/fce7556a-a16b-4681-ad18-515c4b7de9c5" />

**Estado:** ✅

### Prueba 27: Enviar texto en un campo que requiere un número
**Qué valida:** 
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
    "suspension": { "informacion": "Horquilla SR Suntour XCT 100 mm", "recorrido": "abc"
    }
  }
}
```
**Resultado esperado:** 400 Bad Request, con el formato de error predeterminado de Spring.
**Resultado obtenido:** 400 Bad Request. El sistema rechazó el valor de texto enviado en el campo numérico y devolvió la respuesta de error esperada.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/c78cb45a-950f-4e44-a71e-fca318c33c0e" />

**Estado:** ✅

### Prueba 28: Consulta GET sin cuerpo
**Qué valida:** que al hacer la consulta se listen todas las bicicletas creadas hasta el momento (4)
**Petición:** GET `http://localhost:8080/UAO/apirest/bicicletas/`
**Body:** No aplica
**Resultado esperado:** 200 OK, una lista [ { ... }, { ... } ] con todas las bicicletas creadas 
**Resultado obtenido:** Listado de las bicicletas creadas
```json
[
    {
        "id": "6b03c1f896da86b910fc8eac",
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
            "suspension": null,
            "bateria": {
                "capacidadWh": 604.0,
                "voltajeV": 36.0
            },
            "motor": {
                "tipo": "central",
                "potenciaW": 250
            }
        }
    },
    {
        "id": "6b03c23b96da86b910fc8eae",
        "propietarioId": "6b03c21296da86b910fc8ead",
        "marca": "Rigo bikes",
        "modelo": "Manzana",
        "tipo": "montana",
        "color": "rosado",
        "numeroSerie": "TRK-MR7-22014",
        "caracteristicas": {
            "tamanoMarco": "L",
            "material": "titanio",
            "tamanoRueda": "29",
            "tipoFrenos": "disco hidráulico",
            "transmision": "1x12",
            "suspension": {
                "informacion": "Horquilla RockShox Judy 100 mm",
                "recorrido": 100
            },
            "bateria": null,
            "motor": null
        }
    },
    {
        "id": "6b03c24d96da86b910fc8eaf",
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
            "transmision": "3x7",
            "suspension": null,
            "bateria": null,
            "motor": null
        }
    },
    {
        "id": "6b03c26196da86b910fc8eb0",
        "propietarioId": "6b03c21296da86b910fc8ead",
        "marca": "Scott",
        "modelo": "Speedster 20",
        "tipo": "ruta",
        "color": "blanco",
        "numeroSerie": null,
        "caracteristicas": {
            "tamanoMarco": "54 cm",
            "material": "carbono",
            "tamanoRueda": "700c",
            "tipoFrenos": "disco mecánico",
            "transmision": null,
            "suspension": null,
            "bateria": null,
            "motor": null
        }
    }
]
```
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/b65aa42d-492c-4405-a21f-1e062a757ea2" />

**Estado:** ✅

### Prueba 29: Consulta GET con propietarioId definido (Ana)
**Qué valida:** que se muestren las bicicletas del propietario Ana por medio de la consulta con su propietarioId
**Petición:** GET `http://localhost:8080/UAO/apirest/bicicletas/?propietarioId=6b03a6a061db348cba15bdce`
**Body:** No aplica
**Resultado esperado:** 200 OK, una lista solo con las bicicletas de Ana. Todas traen el mismo propietarioId.
**Resultado obtenido:** lista de las bicicletas de Ana
```json
[
    {
        "id": "6b03c1f896da86b910fc8eac",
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
            "suspension": null,
            "bateria": {
                "capacidadWh": 604.0,
                "voltajeV": 36.0
            },
            "motor": {
                "tipo": "central",
                "potenciaW": 250
            }
        }
    },
    {
        "id": "6b03c24d96da86b910fc8eaf",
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
            "transmision": "3x7",
            "suspension": null,
            "bateria": null,
            "motor": null
        }
    }
]
```
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/459fff84-e07f-4651-a53c-45be66e42120" />

**Estado:** ✅

### Prueba 30: Consulta GET con el id de la bicicleta
**Qué valida:** que se muestren la bicicleta consultada por su id
**Petición:** GET `http://localhost:8080/UAO/apirest/bicicletas/6b03c1f896da86b910fc8eac`
**Body:** No aplica
**Resultado esperado:** 200 OK, un solo objeto bicicleta con su id igual al ingresado en la petición
**Resultado obtenido:** el objeto bicicleta consultado
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/b38e8d5c-8d3c-4506-97e2-dc931d067c83" />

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