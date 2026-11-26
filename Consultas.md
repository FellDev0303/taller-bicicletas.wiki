# Consultas de Agregación en MongoDB

---

## 1. Colección `usuarios`

### 1.1 Conteo de usuarios por rol
> **Complejidad:** Baja

Agrupa los usuarios registrados por su campo `rol` (`$group`) y los ordena de mayor a menor (`$sort`) para conocer rápidamente cuántos clientes, técnicos y coordinadores existen en el sistema.

```json
[
  {
    $group: {
      _id: "$rol",
      totalUsuarios: {
        $sum: 1
      }
    }
  },
  {
    $sort: {
      totalUsuarios: -1
    }
  }
]
```

**Resultado obtenido:**

<img width="507" height="443" alt="Conteo de usuarios por rol" src="https://github.com/user-attachments/assets/614c8bab-0189-4f4e-9268-5fc0698b9437" />

---

### 1.2 Directorio resumido de clientes
> **Complejidad:** Baja

Filtra únicamente a los usuarios con rol `cliente` (`$match`) y devuelve solo los datos de contacto limpios ocultando el `_id` y campos internos (`$project`).

```json
[
  {
    $match: {
      rol: "cliente"
    }
  },
  {
    $project: {
      _id: 0,
      nombreCompleto: 1,
      documento: 1,
      correo: 1,
      telefono: 1
    }
  }
]
```

**Resultado obtenido:**

<img width="446" height="831" alt="Directorio resumido de clientes" src="https://github.com/user-attachments/assets/ddb56b5a-ce28-45de-abb1-6de770a273f3" />

---

## 2. Colección `bicicletas`

### 2.1 Conteo de bicicletas por tipo y marca
> **Complejidad:** Media-Baja

Permite identificar rápidamente qué tipo de bicicleta (`urbana`, `ruta`, `montana`, `electrica`) y qué marca ingresa con mayor frecuencia al taller. Incluye un `$project` al final para extraer `tipo` y `marca` de `_id` y entregar documentos planos.

```json
[
  {
    $group: {
      _id: {
        tipo: "$tipo",
        marca: "$marca"
      },
      totalBicicletas: {
        $sum: 1
      }
    }
  },
  {
    $project: {
      _id: 0,
      tipo: "$_id.tipo",
      marca: "$_id.marca",
      totalBicicletas: 1
    }
  },
  {
    $sort: {
      totalBicicletas: -1
    }
  }
]
```

**Resultado obtenido:**

<img width="355" height="837" alt="Conteo de bicicletas por tipo y marca" src="https://github.com/user-attachments/assets/746dd447-5cb6-413c-8d02-c91492a88888" />

---

### 2.2 Bicicletas con su propietario
> **Complejidad:** Media

Convierte temporalmente `propietarioId` (String) a `ObjectId` mediante `$addFields`, cruza cada bicicleta con la colección `usuarios` (`$lookup` + `$unwind`) y proyecta únicamente campos planos con los datos del dueño.

```json
[
  {
    $addFields: {
      propietarioObjId: {
        $toObjectId: "$propietarioId"
      }
    }
  },
  {
    $lookup: {
      from: "usuarios",
      localField: "propietarioObjId",
      foreignField: "_id",
      as: "propietario"
    }
  },
  {
    $unwind: {
      path: "$propietario",
      preserveNullAndEmptyArrays: true
    }
  },
  {
    $project: {
      _id: 0,
      marca: 1,
      modelo: 1,
      tipo: 1,
      numeroSerie: 1,
      nombreDueno: "$propietario.nombreCompleto",
      telefonoDueno: "$propietario.telefono"
    }
  }
]
```

**Resultado obtenido:**

<img width="488" height="843" alt="Bicicletas con su propietario" src="https://github.com/user-attachments/assets/c58422de-0c82-46e6-8318-ce2299fe21f3" />

---

## 3. Colección `servicios`

### 3.1 Resumen de precios y duración promedio por categoría
> **Complejidad:** Media-Baja

Agrupa los servicios por `categoria`, calcula la cantidad total, el precio promedio y la duración estimada promedio, redondeando los valores y dejando el resultado plano.

```json
[
  {
    $group: {
      _id: "$categoria",
      totalServicios: {
        $sum: 1
      },
      precioPromedio: {
        $avg: "$precioReferencia"
      },
      duracionPromedioHoras: {
        $avg: "$duracionEstimada"
      }
    }
  },
  {
    $project: {
      _id: 0,
      categoria: "$_id",
      totalServicios: 1,
      precioPromedio: {
        $round: ["$precioPromedio", 0]
      },
      duracionPromedioHoras: {
        $round: ["$duracionPromedioHoras", 1]
      }
    }
  },
  {
    $sort: {
      precioPromedio: -1
    }
  }
]
```

**Resultado obtenido:**

<img width="396" height="572" alt="Resumen de precios y duración promedio por categoría" src="https://github.com/user-attachments/assets/10fc60ea-8a3e-49f6-b156-5236be9953d8" />

---

### 3.2 Cantidad de tareas habituales por cada servicio
> **Complejidad:** Baja

Utiliza `$size` junto con `$ifNull` dentro de `$project` para contar cuántas tareas contiene el arreglo `tareasHabituales` de cada servicio sin devolver el arreglo completo.

```json
[
  {
    $project: {
      _id: 0,
      nombre: 1,
      categoria: 1,
      precioReferencia: 1,
      cantidadTareas: {
        $size: {
          $ifNull: ["$tareasHabituales", []]
        }
      }
    }
  },
  {
    $sort: {
      cantidadTareas: -1
    }
  }
]
```

**Resultado obtenido:**

<img width="724" height="696" alt="Cantidad de tareas habituales por servicio" src="https://github.com/user-attachments/assets/45f9709b-0a05-4c4c-bc76-bf17873cbcb9" />

---

## 4. Colección `repuestos`

### 4.1 Estadísticas generales del catálogo de repuestos
> **Complejidad:** Media-Baja

Calcula en un único documento plano el total de repuestos registrados, el precio mínimo, el precio máximo y el precio promedio redondeado.

```json
[
  {
    $group: {
      _id: null,
      totalRepuestos: {
        $sum: 1
      },
      precioMinimo: {
        $min: "$precio"
      },
      precioMaximo: {
        $max: "$precio"
      },
      precioPromedio: {
        $avg: "$precio"
      }
    }
  },
  {
    $project: {
      _id: 0,
      totalRepuestos: 1,
      precioMinimo: 1,
      precioMaximo: 1,
      precioPromedio: {
        $round: ["$precioPromedio", 0]
      }
    }
  }
]
```

**Resultado obtenido:**

<img width="457" height="291" alt="Estadísticas generales del catálogo de repuestos" src="https://github.com/user-attachments/assets/297d6299-18a4-4724-a5ab-323a51b145f1" />

---

### 4.2 Repuestos ordenados por precio con clasificación de gama
> **Complejidad:** Media-Baja

Clasifica cada repuesto como `"Económico"` (menor a $50.000) o `"Alto Valor"` ($50.000 o más) usando `$cond`, devolviendo campos simples ordenados por precio de mayor a menor.

```json
[
  {
    $project: {
      _id: 0,
      nombre: 1,
      precio: 1,
      clasificacion: {
        $cond: {
          if: {
            $gte: ["$precio", 50000]
          },
          then: "Alto Valor",
          else: "Económico"
        }
      }
    }
  },
  {
    $sort: {
      precio: -1
    }
  }
]
```

**Resultado obtenido:**

<img width="739" height="730" alt="Repuestos ordenados por precio con clasificación" src="https://github.com/user-attachments/assets/054bd23e-3d7e-4e9e-ac38-3717e2c7c219" />

---

## 5. Colección `citas`

### 5.1 Conteo de citas por estado
> **Complejidad:** Baja

Agrupa las citas según su estado actual (`pendiente`, `confirmada`, `cancelada`, etc.) y proyecta el resultado en formato plano ordenado por volumen.

```json
[
  {
    $group: {
      _id: "$estado",
      totalCitas: {
        $sum: 1
      }
    }
  },
  {
    $project: {
      _id: 0,
      estado: "$_id",
      totalCitas: 1
    }
  },
  {
    $sort: {
      totalCitas: -1
    }
  }
]
```

**Resultado obtenido:**

<img width="336" height="432" alt="Conteo de citas por estado" src="https://github.com/user-attachments/assets/de4d02c4-4fd5-41a1-b349-a8458f2d0cfa" />

---

### 5.2 Citas detalladas con nombre del cliente y bicicleta
> **Complejidad:** Media-Alta

Convierte `clienteId` y `bicicletaId` a `ObjectId`, realiza un doble cruce con las colecciones `usuarios` y `bicicletas` (`$lookup` + `$unwind`) y aplana toda la información en campos simples.

```json
[
  {
    $addFields: {
      clienteObjId: {
        $toObjectId: "$clienteId"
      },
      bicicletaObjId: {
        $toObjectId: "$bicicletaId"
      }
    }
  },
  {
    $lookup: {
      from: "usuarios",
      localField: "clienteObjId",
      foreignField: "_id",
      as: "cliente"
    }
  },
  {
    $lookup: {
      from: "bicicletas",
      localField: "bicicletaObjId",
      foreignField: "_id",
      as: "bicicleta"
    }
  },
  {
    $unwind: {
      path: "$cliente",
      preserveNullAndEmptyArrays: true
    }
  },
  {
    $unwind: {
      path: "$bicicleta",
      preserveNullAndEmptyArrays: true
    }
  },
  {
    $project: {
      _id: 0,
      fechaHora: 1,
      motivo: 1,
      estado: 1,
      nombreCliente: "$cliente.nombreCompleto",
      telefonoCliente: "$cliente.telefono",
      marcaBicicleta: "$bicicleta.marca",
      modeloBicicleta: "$bicicleta.modelo"
    }
  }
]
```

**Resultado obtenido:**

<img width="960" height="767" alt="Citas detalladas con cliente y bicicleta" src="https://github.com/user-attachments/assets/a8eaab2d-3dec-49d1-bf17-ab5bdf55fb8a" />

---

## 6. Colección `ordenesServicio`

### 6.1 Conteo de órdenes por estado operativo
> **Complejidad:** Baja

Muestra cuántas órdenes se encuentran en cada fase del taller (`recibida`, `en_diagnostico`, `en_reparacion`, `lista_entrega`, etc.) en formato plano.

```json
[
  {
    $group: {
      _id: "$estado",
      totalOrdenes: {
        $sum: 1
      }
    }
  },
  {
    $project: {
      _id: 0,
      estadoOrden: "$_id",
      totalOrdenes: 1
    }
  },
  {
    $sort: {
      totalOrdenes: -1
    }
  }
]
```

**Resultado obtenido:**

<img width="408" height="517" alt="Conteo de órdenes por estado operativo" src="https://github.com/user-attachments/assets/89a671be-439f-41fa-bcbb-993c51c0a5a3" />

---

### 6.2 Resumen ejecutivo de órdenes
> **Complejidad:** Media

Cruza cada orden con su cliente y aplana tanto el objeto embebido `recepcion` como los conteos de `tecnicosAsignados` y `accesorios`, evitando devolver arreglos o subdocumentos.

```json
[
  {
    $addFields: {
      clienteObjId: {
        $toObjectId: "$clienteId"
      }
    }
  },
  {
    $lookup: {
      from: "usuarios",
      localField: "clienteObjId",
      foreignField: "_id",
      as: "cliente"
    }
  },
  {
    $unwind: {
      path: "$cliente",
      preserveNullAndEmptyArrays: true
    }
  },
  {
    $project: {
      _id: 0,
      estado: 1,
      fechaEstimadaEntrega: 1,
      nombreCliente: "$cliente.nombreCompleto",
      problemaReportado: "$recepcion.problemaReportado",
      cantidadAccesorios: {
        $size: {
          $ifNull: ["$recepcion.accesorios", []]
        }
      },
      cantidadTecnicos: {
        $size: {
          $ifNull: ["$tecnicosAsignados", []]
        }
      }
    }
  }
]
```

**Resultado obtenido:**

<img width="897" height="839" alt="Resumen ejecutivo de órdenes" src="https://github.com/user-attachments/assets/16a84df2-0501-4c74-9240-37526185da5d" />

---

## 7. Colección `trabajosOrden`

### 7.1 Costo total real (mano de obra + repuestos aplicados) por orden
> **Complejidad:** Media-Alta

Filtra los trabajos autorizados y finalizados, calcula el subtotal de repuestos aplicados mediante `$reduce` (multiplicando `cantidad` por `precioUnitarioAplicado`) y agrupa por `ordenId` para obtener el total de trabajos finalizados, la mano de obra, los repuestos y el costo general de cada orden de mayor a menor.

```json
[
  {
    $match: {
      "autorizacion.decision": "autorizado",
      "ejecucion.estado": "finalizado"
    }
  },
  {
    $addFields: {
      subtotalRepuestos: {
        $reduce: {
          input: {
            $ifNull: [
              "$ejecucion.repuestosUtilizados",
              []
            ]
          },
          initialValue: 0,
          in: {
            $add: [
              "$$value",
              {
                $multiply: [
                  "$$this.cantidad",
                  "$$this.precioUnitarioAplicado"
                ]
              }
            ]
          }
        }
      }
    }
  },
  {
    $group: {
      _id: "$ordenId",
      trabajosFinalizados: {
        $sum: 1
      },
      totalManoObra: {
        $sum: "$manoObraEstimada"
      },
      totalRepuestos: {
        $sum: "$subtotalRepuestos"
      },
      totalGeneralOrden: {
        $sum: {
          $add: [
            "$manoObraEstimada",
            "$subtotalRepuestos"
          ]
        }
      }
    }
  },
  {
    $sort: {
      totalGeneralOrden: -1
    }
  }
]
```

**Resultado obtenido:**

<img width="448" height="458" alt="Costo total real por orden" src="https://github.com/user-attachments/assets/86461b49-12b4-4e64-aba9-e95c5f7c7eee" />

---

### 7.2 Reporte de costos reales por orden de servicio
> **Complejidad:** Media-Alta

Calcula los costos reales de mano de obra y repuestos de los trabajos autorizados y finalizados por orden, y cruza el resultado con la colección `ordenesServicio` mediante `$lookup` y `$unwind` para proyectar un reporte plano con la bicicleta, el estado de la orden y el desglose total de costos.

```json
[
  {
    $match: {
      "autorizacion.decision": "autorizado",
      "ejecucion.estado": "finalizado"
    }
  },
  {
    $addFields: {
      costoRepuestosReal: {
        $reduce: {
          input: {
            $ifNull: [
              "$ejecucion.repuestosUtilizados",
              []
            ]
          },
          initialValue: 0,
          in: {
            $add: [
              "$$value",
              {
                $multiply: [
                  "$$this.cantidad",
                  "$$this.precioUnitarioAplicado"
                ]
              }
            ]
          }
        }
      }
    }
  },
  {
    $group: {
      _id: "$ordenId",
      trabajosFinalizados: {
        $sum: 1
      },
      totalManoObra: {
        $sum: "$manoObraEstimada"
      },
      totalRepuestos: {
        $sum: "$costoRepuestosReal"
      },
      costoTotalOrden: {
        $sum: {
          $add: [
            "$manoObraEstimada",
            "$costoRepuestosReal"
          ]
        }
      }
    }
  },
  {
    $lookup: {
      from: "ordenesServicio",
      localField: "_id",
      foreignField: "_id",
      as: "ordenInfo"
    }
  },
  {
    $unwind: {
      path: "$ordenInfo",
      preserveNullAndEmptyArrays: true
    }
  },
  {
    $project: {
      _id: 0,
      ordenId: "$_id",
      bicicleta: "$ordenInfo.bicicleta",
      estadoOrden: "$ordenInfo.estado",
      trabajosFinalizados: 1,
      totalManoObra: 1,
      totalRepuestos: 1,
      costoTotalOrden: 1
    }
  },
  {
    $sort: {
      unidadesVendidas: -1,
      ingresoTotalRepuesto: -1
    }
  }
]
```

**Resultado obtenido:**

<img width="736" height="548" alt="Reporte de costos reales por orden de servicio" src="https://github.com/user-attachments/assets/1a2c98a7-b932-4e23-9ca5-ca0bf17251d1" />

### 7.3 Tasa de aprobación y porcentaje de garantías por servicio del catálogo
> **Complejidad:** Media-Alta

De cada servicio del catálogo, ¿qué porcentaje autorizan los clientes y cuántos terminan generando una solicitud de garantía?Operadores clave: $match, $lookup (cruce con solicitudesGarantia), $group con $cond, $project con cálculo de porcentajes y prevención de división por cero.

```json
[
  {
    $match: {
      "servicio.servicioId": { $ne: null }
    }
  },
  {
    $lookup: {
      from: "solicitudesGarantia",
      localField: "_id",
      foreignField: "trabajoId",
      as: "garantias"
    }
  },
  {
    $group: {
      _id: {
        servicioId: "$servicio.servicioId",
        nombreServicio: "$servicio.nombre"
      },
      totalSolicitados: { $sum: 1 },
      totalAutorizados: {
        $sum: { $cond: [{ $eq: ["$autorizacion.decision", "autorizado"] }, 1, 0] }
      },
      totalRechazados: {
        $sum: { $cond: [{ $eq: ["$autorizacion.decision", "rechazado"] }, 1, 0] }
      },
      totalConGarantia: {
        $sum: { $cond: [{ $gt: [{ $size: "$garantias" }, 0] }, 1, 0] }
      }
    }
  },
  {
    $project: {
      _id: 0,
      servicioId: { $toString: "$_id.servicioId" },
      nombreServicio: "$_id.nombreServicio",
      totalSolicitados: 1,
      totalAutorizados: 1,
      totalRechazados: 1,
      totalConGarantia: 1,
      porcentajeAutorizacion: {
        $round: [{ $multiply: [{ $divide: ["$totalAutorizados", "$totalSolicitados"] }, 100] }, 2]
      },
      porcentajeGarantiaSobreAutorizados: {
        $cond: [
          { $eq: ["$totalAutorizados", 0] },
          0,
          { $round: [{ $multiply: [{ $divide: ["$totalConGarantia", "$totalAutorizados"] }, 100] }, 2] }
        ]
      }
    }
  },
  {
    $sort: { totalSolicitados: -1, porcentajeGarantiaSobreAutorizados: -1 }
  }
]

```

**Resultado obtenido:**

<img width="801" height="595" alt="WhatsApp Image 2026-11-25 at 8 40 36 PM" src="https://github.com/user-attachments/assets/15b9687c-4a04-4fa2-87cd-7749ffd5c928" />

---

## 8. Revisión de entrega y entrega (`ordenesServicio`)

### 8.1 Estado de revisiones de entrega, aprobación y entregas confirmadas
> **Complejidad:** Media-Alta

Agrupa las órdenes que cuentan con `revisionEntrega` o `entrega`, muestra cuántas revisiones fueron aprobadas frente a rechazadas, cuántas entregas fueron confirmadas por el cliente (`confirmacionRecepcionCliente: true`) y el tiempo promedio en horas desde la revisión hasta la entrega final.

```json
[
  {
    $match: {
      $or: [
        {
          revisionEntrega: {
            $ne: null
          }
        },
        {
          entrega: {
            $ne: null
          }
        }
      ]
    }
  },
  {
    $addFields: {
      horasRevisionAEntrega: {
        $cond: {
          if: {
            $and: [
              {
                $ne: [
                  "$revisionEntrega.fecha",
                  null
                ]
              },
              {
                $ne: ["$entrega.fecha", null]
              }
            ]
          },
          then: {
            $divide: [
              {
                $subtract: [
                  "$entrega.fecha",
                  "$revisionEntrega.fecha"
                ]
              },
              3600000
            ]
          },
          else: null
        }
      }
    }
  },
  {
    $group: {
      _id: "$revisionEntrega.aprobada",
      totalOrdenes: {
        $sum: 1
      },
      entregasConfirmadas: {
        $sum: {
          $cond: [
            {
              $eq: [
                "$entrega.confirmacionRecepcionCliente",
                true
              ]
            },
            1,
            0
          ]
        }
      },
      promedioHorasRevisionAEntrega: {
        $avg: "$horasRevisionAEntrega"
      }
    }
  },
  {
    $project: {
      _id: 0,
      revisionAprobada: "$_id",
      totalOrdenes: 1,
      entregasConfirmadas: 1,
      promedioHorasRevisionAEntrega: {
        $cond: [
          {
            $ne: [
              "$promedioHorasRevisionAEntrega",
              null
            ]
          },
          {
            $round: [
              "$promedioHorasRevisionAEntrega",
              2
            ]
          },
          null
        ]
      }
    }
  },
  {
    $sort: {
      totalOrdenes: -1
    }
  }
]
```

**Resultado obtenido:**

<img width="548" height="291" alt="Estado de revisiones de entrega y entregas confirmadas" src="https://github.com/user-attachments/assets/c2f525f6-771e-48ce-bbf2-816982150e53" />

---

### 8.2 Cumplimiento de puntos verificados en `revisionEntrega`
> **Complejidad:** Media

Desarma el arreglo `puntosVerificados` de cada `revisionEntrega` (`$unwind`) para contabilizar cuántas veces cada punto de control resultó en `"cumple"` frente a `"no_cumple"`.

```json
[
  {
    $match: {
      "revisionEntrega.puntosVerificados.0": {
        $exists: true
      }
    }
  },
  {
    $unwind: {
      path: "$revisionEntrega.puntosVerificados"
    }
  },
  {
    $group: {
      _id: "$revisionEntrega.puntosVerificados.punto",
      totalVerificaciones: {
        $sum: 1
      },
      vecesCumple: {
        $sum: {
          $cond: [
            {
              $eq: [
                "$revisionEntrega.puntosVerificados.resultado",
                "cumple"
              ]
            },
            1,
            0
          ]
        }
      },
      vecesNoCumple: {
        $sum: {
          $cond: [
            {
              $eq: [
                "$revisionEntrega.puntosVerificados.resultado",
                "no_cumple"
              ]
            },
            1,
            0
          ]
        }
      }
    }
  },
  {
    $project: {
      _id: 0,
      puntoVerificado: "$_id",
      totalVerificaciones: 1,
      vecesCumple: 1,
      vecesNoCumple: 1
    }
  },
  {
    $sort: {
      totalVerificaciones: -1
    }
  }
]
```

**Resultado obtenido:**

<img width="644" height="683" alt="Cumplimiento de puntos verificados" src="https://github.com/user-attachments/assets/ba2eb4ed-575d-45e5-b967-9948ba505cd2" />

---

## 9. Colección Garantías y Valoración

### 9.1 Conteo de solicitudes por estado y procedencia (`procede`)
> **Complejidad:** Media

Agrupa las solicitudes de garantía según su `estado` (`registrada`, `resuelta`, etc.) y si `procede` (`true`, `false` o `null`), mostrando el total de casos por combinación y cuántas tienen una solución registrada.

```json
[
  {
    $group: {
      _id: {
        estado: "$estado",
        procede: "$procede"
      },
      totalSolicitudes: {
        $sum: 1
      },
      conSolucionRegistrada: {
        $sum: {
          $cond: [
            {
              $and: [
                {
                  $ne: ["$solucionAplicada", null]
                },
                {
                  $ne: ["$solucionAplicada", ""]
                }
              ]
            },
            1,
            0
          ]
        }
      }
    }
  },
  {
    $project: {
      _id: 0,
      estado: "$_id.estado",
      procede: "$_id.procede",
      totalSolicitudes: 1,
      conSolucionRegistrada: 1
    }
  },
  {
    $sort: {
      totalSolicitudes: -1
    }
  }
]
```

**Resultado obtenido:**

<img width="340" height="284" alt="Conteo de solicitudes de garantía por estado y procedencia" src="https://github.com/user-attachments/assets/68af2f1b-24dc-4e45-8de8-26a9b2a9e489" />

---

### 9.2 Solicitudes de garantía con detalle del trabajo y garantía asociada
> **Complejidad:** Media

Cruza cada solicitud de garantía con su respectivo documento en `trabajosOrden` (usando `trabajoId`) para obtener el componente intervenido, la garantía asociada (`duracion`, `condiciones`) y el total de evidencias adjuntas.

```json
[
  {
    $lookup: {
      from: "trabajosOrden",
      localField: "trabajoId",
      foreignField: "_id",
      as: "trabajoInfo"
    }
  },
  {
    $unwind: {
      path: "$trabajoInfo",
      preserveNullAndEmptyArrays: true
    }
  },
  {
    $project: {
      _id: 0,
      solicitudId: "$_id",
      trabajoId: 1,
      estado: 1,
      procede: 1,
      fecha: 1,
      componenteTrabajo: "$trabajoInfo.componente",
      duracionGarantiaDias: "$trabajoInfo.garantia.duracion",
      condicionesGarantia: "$trabajoInfo.garantia.condiciones",
      cantidadEvidencias: {
        $size: {
          $ifNull: ["$evidencias", []]
        }
      },
      solucionAplicada: 1
    }
  },
  {
    $sort: {
      fecha: -1
    }
  }
]
```

**Resultado obtenido:**

<img width="1113" height="422" alt="Solicitudes de garantía con detalle del trabajo" src="https://github.com/user-attachments/assets/8916035f-d9aa-4e69-b101-751b4f60041f" />

---

## 10. Consideraciones adicionales

### Estadísticas
Las consultas correspondientes a las estadísticas y reportes del sistema (servicios más solicitados, órdenes por estado, tiempos de atención y valoraciones del servicio) ya fueron implementadas mediante pipelines de agregación (`Aggregation` con `MongoTemplate`) en la capa de servicios del backend y validadas directamente a través de sus endpoints REST en Postman (`GET /UAO/apirest/estadisticas/...`). Por este motivo, no se duplican en este apartado de consultas directas sobre consola de MongoDB, ya que su ejecución, lógica de pipeline y evidencias de respuesta se encuentran documentadas en la sección de pruebas de la API.

### Manejo de excepciones
Este apartado no aplica para consultas de agregación, ya que el manejo global de excepciones controla respuestas de error HTTP (`400`, `404`, `409`, `500`) y no define pipelines ni consultas sobre las colecciones.