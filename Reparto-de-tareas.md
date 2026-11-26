# Reparto de tareas

El equipo está conformado por dos integrantes. Cada módulo del sistema se registró como un **issue** del repositorio, se asignó a un responsable, se desarrolló en una rama propia (`feature/...`) y se unió a `main` mediante un **Pull Request** revisado por el otro integrante. El trabajo individual de cada uno queda evidenciado en los issues asignados, en los commits y en los Pull Requests del repositorio.

## Integrantes

| Integrante | Usuario de GitHub |
|---|---|
| José Alejandro Alzate Arévalo | [@FellDev0303](https://github.com/FellDev0303) |
| Verónica Núñez Zorrilla | [@veronz07](https://github.com/veronz07) |

## Issues del proyecto

| Issue | Módulo | Responsable | Estado |
|---|---|---|---|
| [#1](https://github.com/FellDev0303/taller-bicicletas/issues/1) | Usuarios | José Alejandro Alzate | ✅ Cerrado |
| [#2](https://github.com/FellDev0303/taller-bicicletas/issues/2) | Bicicletas | Verónica Núñez | ✅ Cerrado |
| [#3](https://github.com/FellDev0303/taller-bicicletas/issues/3) | Catálogo de servicios y repuestos | José Alejandro Alzate | ✅ Cerrado |
| [#4](https://github.com/FellDev0303/taller-bicicletas/issues/4) | Citas | José Alejandro Alzate | ✅ Cerrado |
| [#5](https://github.com/FellDev0303/taller-bicicletas/issues/5) | Órdenes de servicio | José Alejandro Alzate | ✅ Cerrado |
| [#6](https://github.com/FellDev0303/taller-bicicletas/issues/6) | Trabajos y autorización | Verónica Núñez | ✅ Cerrado |
| [#7](https://github.com/FellDev0303/taller-bicicletas/issues/7) | Revisión de entrega y entrega | Verónica Núñez | ✅ Cerrado |
| [#8](https://github.com/FellDev0303/taller-bicicletas/issues/8) | Garantías y valoración | José Alejandro Alzate | ✅ Cerrado |
| [#9](https://github.com/FellDev0303/taller-bicicletas/issues/9) | Estadísticas | Verónica Núñez | ✅ Cerrado  |
| [#10](https://github.com/FellDev0303/taller-bicicletas/issues/10) | Manejo de errores | José Alejandro Alzate | ✅ Cerrado  |

## Detalle por integrante

### José Alejandro Alzate Arévalo ([@FellDev0303](https://github.com/FellDev0303))

- **[#1](https://github.com/FellDev0303/taller-bicicletas/issues/1) Usuarios:** registro y consulta de clientes, técnicos y coordinadores, con validación de datos y sin documentos ni correos repetidos.
- **[#3](https://github.com/FellDev0303/taller-bicicletas/issues/3) Catálogo de servicios y repuestos:** creación, consulta, filtro por categoría y actualización, con las tareas habituales como documento embebido.
- **[#4](https://github.com/FellDev0303/taller-bicicletas/issues/4) Citas:** solicitud, confirmación, reprogramación con observación y cancelación, impidiendo citas activas duplicadas para una misma bicicleta en el mismo horario.
- **[#5](https://github.com/FellDev0303/taller-bicicletas/issues/5) Órdenes de servicio:** creación con o sin cita previa, historial de cambios de estado, diagnóstico con hallazgos y evidencias, y regla de una sola orden activa por bicicleta.
- **[#8](https://github.com/FellDev0303/taller-bicicletas/issues/8) Garantías y valoración:** solicitudes de garantía vinculadas al trabajo original y valoración del servicio por orden entregada.
- **[#10](https://github.com/FellDev0303/taller-bicicletas/issues/10) Manejo de errores:** manejador global de excepciones, con respuestas claras (400, 404 y 409) también para los rechazos de la base de datos.

### Verónica Núñez Zorrilla ([@veronz07](https://github.com/veronz07))

- **[#2](https://github.com/FellDev0303/taller-bicicletas/issues/2) Bicicletas:** registro de bicicletas con características comunes y específicas según el tipo, y consulta por propietario.
- **[#6](https://github.com/FellDev0303/taller-bicicletas/issues/6) Trabajos y autorización:** propuesta de intervención con repuestos y valor estimado, autorización o rechazo del cliente por trabajo, y ejecución con los repuestos utilizados.
- **[#7](https://github.com/FellDev0303/taller-bicicletas/issues/7) Revisión de entrega y entrega:** revisión con puntos verificados, paso a lista para entrega y confirmación de recepción del cliente.
- **[#9](https://github.com/FellDev0303/taller-bicicletas/issues/9) Estadísticas:** servicios más solicitados, órdenes por estado, tiempos de atención y valoraciones.

## Tareas transversales

| Tarea | Responsable |
|---|---|
| Modelado en Hackolade y script de creación de la base de datos (validación moderada, índices únicos parciales) | Ambos |
| Pruebas en Postman de los módulos implementados | Cada integrante, de sus propios módulos |
| Documentación en la wiki | Ambos |
| Configuración de MongoDB Atlas | Ambos |
| Revisión cruzada de los Pull Requests | Ambos |
| Preparación de la sustentación | Ambos |

## Metas comunes

- Un esquema de datos único y una misma arquitectura por capas (`model`, `repository`, `service`, `controller`, `dto` y `exception`) en todos los módulos.
- Una misma convención de nombres y de rutas (`/UAO/apirest/...`).
- Cada integrante revisa y entiende el código del otro antes de unirlo a `main`.