A continuación se presenta 1 ejemplo para crear un documento en cada colección:
*   Se debe tener en cuenta que para mayor facilidad de trabajo se estableció la variable {{baseUrl}} que acorta la ruta, el valor de la variable es "http://localhost:8080/" para la colección Usuarios,Bicicletas,Servicios y Repuestos.
*   Para las colecciones Citas, Ordenes de servicio ... se utiliza el valor "http://localhost:8080//UAO/apirest"
*   En casos concretos se dispone de la ruta completa para mejor entendimiento
### 1. Colección: Usuarios
*   **Método:** POST
*   **Ruta:** `{{baseUrl}}/UAO/apirest/usuarios/`
*   **Cuerpo (JSON):**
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

---

### 2. Colección: Bicicletas
*   **Método:** POST
*   **Ruta:** `{{baseUrl}}/UAO/apirest/bicicletas/`
*   **Cuerpo (JSON):**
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
        "bateria": { "capacidadWh": 604.0, "voltajeV": 36.0 },
        "motor": { "tipo": "central", "potenciaW": 250 }
      }
    }
    ```

---

### 3. Colección: Servicios
*   **Método:** POST
*   **Ruta:** `{{baseUrl}}/UAO/apirest/servicios/`
*   **Cuerpo (JSON):**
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

---

### 4. Colección: Repuestos
*   **Método:** POST
*   **Ruta:** `{{baseUrl}}/UAO/apirest/repuestos/`
*   **Cuerpo (JSON):**
    ```json
    {
      "nombre": "Cadena 11 velocidades",
      "especificaciones": "Compatible con transmisión Shimano 11v, 116 eslabones",
      "precio": 85000
    }
    ```

---

### 5. Colección: Citas
*   **Método:** POST
*   **Ruta:** `{{baseUrl}}/citas/`
*   **Cuerpo (JSON):**
    ```json
    {
      "clienteId": "6b03a6a061db348cba15bdce",
      "bicicletaId": "6b03c24d96da86b910fc8eaf",
      "fechaHora": "2026-12-10T10:00:00",
      "motivo": "Mantenimiento preventivo",
      "problemasObservados": "Los frenos hacen ruido al frenar",
      "serviciosInteres": ["6b03b41f61db348cba15bdd0"]
    }
    ```

---

### 6. Colección: Órdenes de Servicio
*   **Método:** POST
*   **Ruta:** `{{baseUrl}}/ordenes/`
*   **Cuerpo (JSON):**
    ```json
    {
      "clienteId": "6b03a6a061db348cba15bdce",
      "bicicletaId": "6b03c1f896da86b910fc8eac",
      "coordinadorId": "6b03b5f161db348cba15bdd2",
      "tecnicosAsignados": ["6b03b55361db348cba15bdd1"],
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

### 7. Colección Trabajo Órdenes
*   **Método:** POST 
*   **Ruta:** `http://localhost:8080/UAO/apirest/trabajosOrden/`
*   **Cuerpo (JSON):**
```json
    {
  "ordenId": "6b051d862a64ae191bf140bf",
  "tecnicoId": "6b04de37974f7a5443c13e1b",
  "servicio": {
    "servicioId": "6b051cfe2a64ae191bf140be"
  },
  "descripcionIntervencion": "Cambio de cadena 12v y calibración de cambios",
  "componente": "Transmisión",
  "manoObraEstimada": 55000,
  "repuestosPrevistos": [
    {
      "repuestoId": "6b051c722a64ae191bf140bc",
      "cantidad": 1
    }
  ],
  "observaciones": "Prioridad alta"
}
```

### 8. Colección: Órdenes de Servicio — Revisión de Entrega y Entrega
-   **Método:** PUT
-   **Ruta:** `{{baseUrl}}/ordenes/6b051d862a64ae191bf140bf/revisionEntrega`
-   **Cuerpo (JSON):**
    ```json
    {
      "usuarioId": "6b04de37974f7a5443c13e1b",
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

---

-   **Método:** PUT
-   **Ruta:** `{{baseUrl}}/ordenes/6b051d862a64ae191bf140bf/entrega`
-   **Cuerpo (JSON):**
    ```json
    {
      "usuarioId": "6b03b5f161db348cba15bdd2",
      "confirmacionRecepcionCliente": true
    }
    ```

### 9. Colección: Garantías y Valoración
Solicitudes de Garantía (Crear solicitud) | Órdenes de Servicio — Valoración del Servicio
-   **Método:** POST
-   **Ruta:** `{{baseUrl}}/solicitudesGarantia/`
-   **Cuerpo (JSON):**
    ```json
    {
      "trabajoId": "6b0520a42a64ae191bf140c1",
      "descripcion": "Se escucha un leve roce en el piñón 11 al pedalear con fuerza",
      "evidencias": [
        {
          "nombreArchivo": "roce_cadena.mp4",
          "ubicacion": "/uploads/garantias/2026/11/roce_cadena.mp4",
          "descripcion": "Video corto mostrando el ruido en el piñón pequeño"
        }
      ]
    }
    ```

---

-   **Método:** PUT
-   **Ruta:** `{{baseUrl}}/ordenes/6b051d862a64ae191bf140bf/valoracion`
-   **Cuerpo (JSON):**
    ```json
    {
      "usuarioId": "6b03a6a061db348cba15bdce",
      "calificacion": 5,
      "comentarios": "Excelente atención y entrega puntual, la transmisión quedó muy suave",
      "sugerencias": "Enviar recordatorio por WhatsApp para el próximo mantenimiento preventivo"
    }
    ```

### Estadísticas
*Este apartado no aplica para la creación de documentos, ya que el módulo de estadísticas no cuenta con una colección propia, sino que calcula los reportes dinámicamente mediante agregaciones sobre ordenesServicio y trabajosOrden sin registrar ni modificar documentos en la base de datos.

### Manejo de excepciones
* Este apartado no aplica para la creación de documentos, ya que el manejo global de excepciones se encarga de estandarizar las respuestas de error HTTP (`400`, `404`, `409`, `500`) y no registra ni modifica documentos en la base de datos.