Pruebas de la coleccion Usuarios: 
### Prueba 1: Crear usuario válido \n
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
<img width="1065" height="580" alt="image" src="https://github.com/user-attachments/assets/43045df4-d179-4656-a96f-dae901c8fc0d" />
<img width="1127" height="534" alt="image" src="https://github.com/user-attachments/assets/68b950f2-b7c2-4c6d-93b0-c3ad691efbd3" />

**Estado:** ✅