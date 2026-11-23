# Modelado de la Base de Datos

El diseño de la base de datos está pensado para aprovechar la naturaleza documental de MongoDB, equilibrando el rendimiento de las consultas y la integridad de los datos de un taller de bicicletas.

## Diagrama Entidad-Relación Documental
[ModeloProyectoFinal.pdf]
<img width="1000" height="1000" alt="ModeloProyectoFinal_page-0001" src="https://github.com/user-attachments/assets/4e7ddcb6-f2be-4491-8c61-18baf4e613e4" />





## Colecciones Principales
El modelo consta de 8 colecciones principales: `usuarios`, `bicicletas`, `servicios`, `repuestos`, `citas`, `ordenesServicio`, `trabajosOrden` y `solicitudesGarantia`.

## Justificación del Diseño NoSQL

Para este modelo se aplicaron tres patrones principales de diseño de bases de datos documentales:

### 1. Documentos Embebidos (Relaciones 1:1 o 1:Pocos acotados)
Se decidió embeber información que lógicamente pertenece al mismo ciclo de vida del documento padre y que siempre se consulta en conjunto para evitar `$lookup` innecesarios:
* **En `bicicletas`:** El subdocumento `caracteristicas` soporta polimorfismo, permitiendo almacenar campos como `suspension` (montaña) o `bateria` y `motor` (eléctricas) sin afectar a las bicicletas urbanas.
* **En `ordenesServicio`:** Toda la trazabilidad de la orden está embebida. Subdocumentos como `recepcion`, `diagnostico.hallazgos` (con sus evidencias), `historialEstados`, `revisionEntrega`, `entrega` y `valoracionServicio` residen dentro de la orden porque no tienen sentido de existir por fuera de ella.

### 2. Patrón Snapshot (Histórico inmutable)
Para evitar que un cambio en los datos maestros altere el historial de operaciones pasadas:
* En **`ordenesServicio`** se embebe un "snapshot" de la `bicicleta` (marca, modelo, tipo) en el momento del ingreso.
* En **`trabajosOrden`** se embebe el nombre y precio del `servicio` y los `repuestosPrevistos` / `repuestosUtilizados`. Si el administrador actualiza el catálogo de precios en el futuro, las órdenes y trabajos antiguos mantienen los precios con los que fueron autorizados.

### 3. Referencias por `ObjectId` (Relaciones 1:N grandes o independientes)
* Los **`trabajosOrden`** se separaron en su propia colección en lugar de embeberlos en `ordenesServicio`. Cada trabajo tiene su propio flujo complejo (autorización, rechazo, ejecución, asignación de repuestos y posterior solicitud de garantía). Si se hubieran embebido, el documento de la orden crecería de forma desproporcionada (anti-patrón *Unbound Array*) y se complicaría la concurrencia si varios técnicos actualizan distintos trabajos al mismo tiempo.#diagrama de Hackolade, decisiones embebido vs. referenciado, relaciones y cardinalidades.