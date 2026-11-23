# Sistema de Gestión para Taller de Bicicletas

Bienvenidos a la documentación oficial de la API REST para la gestión de servicios de mantenimiento y reparación de bicicletas en Cali. Este proyecto corresponde al trabajo final de la asignatura **Bases de Datos 2** del programa de Ingeniería Informática de la **Universidad Autónoma de Occidente**.

## Descripción del Proyecto
El sistema permite a un taller especializado (que atiende bicicletas urbanas, de ruta, de montaña y eléctricas) centralizar su operación técnica y logística. 

**Alcance funcional:**
* Gestión de usuarios (clientes, técnicos, coordinadores) y registro de bicicletas.
* Programación, confirmación y cancelación de citas.
* Creación de órdenes de servicio (con o sin cita) y seguimiento de estados mediante historial.
* Diagnóstico técnico detallado con hallazgos, prioridades y evidencias fotográficas.
* Propuestas de intervención (trabajos y repuestos), autorización por parte del cliente y ejecución.
* Revisión de puntos de control, entrega, gestión de garantías y valoración del servicio.

> ⚠️ **Nota:** El alcance de este proyecto excluye la gestión de inventarios, facturación y procesamiento de pagos.

## Integrantes del Equipo

| Nombre | Rol / Usuario GitHub |
| :--- | :--- |
| José Alejandro Alzate Arévalo | [@FellDev0303](https://github.com/FellDev0303) |
| Verónica Núñez Zorrilla | [@veronz07](https://github.com/veronz07) |

## Índice de Documentación
Navega por las secciones del proyecto para conocer los detalles técnicos y de modelado:

1. [[Modelado]] - Diseño de documentos y justificación NoSQL.
2. [[Esquema de la base de datos]] - Reglas de validación, tipos y restricciones.
3. [[Creación de documentos]] - Scripts de inserción y pruebas del validador `$jsonSchema`.
4. [[Consultas]] - *(Próximamente)*
5. [[Pruebas]] - Pruebas funcionales de endpoints.
6. [[Reparto de tareas]] - Distribución del trabajo en el equipo.