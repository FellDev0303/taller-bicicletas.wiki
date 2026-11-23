# Esquema de la Base de Datos

La base de datos aprovecha el validador `$jsonSchema` de MongoDB para asegurar la integridad de los datos a nivel del motor. 

## Configuración de Validación
* `validationLevel: "moderate"`: Permite la evolución del esquema en el futuro sin bloquear la lectura o actualización de documentos antiguos que no cumplan las nuevas reglas (solo valida documentos nuevos o campos modificados).
* `validationAction: "error"`: Rechaza inmediatamente cualquier inserción o actualización que viole el esquema definido.

## Resumen de Reglas por Colección

| Colección | Campos Obligatorios (`required`) | Dominios Cerrados (`enum`) | Índices y Restricciones Clave |
| :--- | :--- | :--- | :--- |
| **`usuarios`** | `tipoDocumento`, `numeroDocumento`, `nombres`, `apellidos`, `correo`, `telefono`, `rol` | `rol`: `cliente`, `tecnico`, `coordinador` | Unique: `numeroDocumento`, `correo`. |
| **`bicicletas`** | `propietarioId`, `tipo`, `marca`, `modelo` | `tipo`: `urbana`, `ruta`, `montaña`, `electrica` | Index: `propietarioId` para búsquedas rápidas. |
| **`servicios`** | `nombre`, `descripcion`, `tiempoEstimadoMinutos`, `precioBase` | N/A | Unique: `nombre`. |
| **`repuestos`** | `nombre`, `marca`, `precio` | N/A | N/A |
| **`citas`** | `clienteId`, `bicicletaId`, `fechaHora`, `motivo`, `estado` | `estado`: `solicitada`, `confirmada`, `cancelada`, `reprogramada`, `atendida` | **Partial Unique Index:** Evita 2 citas activas para la misma bicicleta a la misma hora (`estado: {$in: ["solicitada", "confirmada"]}`). |
| **`ordenesServicio`** | `clienteId`, `bicicleta`, `fechaRecepcion`, `estado`, `recepcion` | `estado`: `recibida`, `en_diagnostico`, `pendiente_autorizacion`, `en_ejecucion`, `lista_entrega`, `entregada`, `cancelada` | **Partial Unique Index:** Garantiza que una bicicleta no tenga 2 órdenes abiertas simultáneamente (`estado: {$nin: ["entregada", "cancelada"]}`). |
| **`trabajosOrden`** | `ordenId`, `tecnicoId`, `servicio`, `autorizacion.decision` | `decision`: `pendiente`, `autorizado`, `rechazado`. `estadoEjecucion`: `pendiente`, `en_progreso`, `finalizado` | Index: `ordenId` para listar trabajos rápido. |
| **`solicitudesGarantia`** | `trabajoOrdenId`, `ordenId`, `fechaSolicitud`, `motivo`, `estado` | `estado`: `pendiente`, `aprobada`, `rechazada`, `resuelta` | N/A |

> **Nota:** Puedes consultar el script completo de validaciones en el archivo `scripts/ModeladoProyectoFinal.json` en el repositorio.