### Consultas de la colección Usuarios:

1. Conteo de usuarios por rol ($group +$sort)
Sirve para saber rápidamente cuántos cliente, tecnico y coordinador hay registrados en el sistema.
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
# Resultado Obtenido : 
<img width="507" height="443" alt="image" src="https://github.com/user-attachments/assets/614c8bab-0189-4f4e-9268-5fc0698b9437" />


2. Directorio resumido de clientes ($match +$project)
Sirve para filtrar únicamente a los usuarios con rol cliente y devolver solo los datos de contacto limpio (ocultando el _id o campos internos).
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
# Resultados Obtenidos
<img width="446" height="831" alt="image" src="https://github.com/user-attachments/assets/ddb56b5a-ce28-45de-abb1-6de770a273f3" />

### Consultas de la colección Biciletas:

1.Conteo de bicicletas por tipo y marca ($group +$sort)
Te permite ver rápidamente cuál es el tipo de bicicleta (urbana, ruta, montana, electrica) y la marca que más ingresa al taller.
Agregamos un $project al final para sacar tipo y marca de _id y no dejar ningún objeto anidado.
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
# Resultados Obtenidos: 
<img width="355" height="837" alt="image" src="https://github.com/user-attachments/assets/746dd447-5cb6-413c-8d02-c91492a88888" />


2.Bicicletas con su propietario ($lookup + $unwind +$project)
Cruza cada bicicleta con la colección usuarios usando el propietarioId para mostrar quién es el dueño sin tener que buscar el ID manualmente.
Con $addFields convertimos el propietarioId (String) a ObjectId temporalmente, hacemos el cruce y proyectamos solo campos planos.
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
# Resultados Obtenidos:
<img width="488" height="843" alt="image" src="https://github.com/user-attachments/assets/c58422de-0c82-46e6-8318-ce2299fe21f3" />



### Consultas de la colección Servicios: 

1.Resumen de precios y duración promedio por categoría
Agrupa los servicios por categoria, calcula cuántos hay, el precio promedio y la duración estimada promedio, dejando todo plano.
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
# Resultados Obtenidos : 
<img width="396" height="572" alt="image" src="https://github.com/user-attachments/assets/10fc60ea-8a3e-49f6-b156-5236be9953d8" />


2. Cantidad de tareas habituales por cada servicio
Como tareasHabituales es un array dentro de cada servicio, usamos $size en un$project para devolver solo el número total de tareas sin traer el array de objetos.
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
# Resultados Obtenidos : 
<img width="724" height="696" alt="image" src="https://github.com/user-attachments/assets/45f9709b-0a05-4c4c-bc76-bf17873cbcb9" />


### Consultas de la colección Repuestos : 
1. Estadísticas generales del catálogo de repuestos
Calcula en un solo documento plano el total de repuestos registrados, el precio más bajo, el más alto y el promedio.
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
# Resultados Obtenidos : 
<img width="457" height="291" alt="image" src="https://github.com/user-attachments/assets/297d6299-f18a-4724-a5ab-323a51b145f1" />


2.Repuestos ordenados por precio con clasificación de gama
Clasifica cada repuesto como "Económico" (menor a $50.000) o "Alto Valor" ($50.000 o más) usando $cond, devolviendo campos simples.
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
# Resultados Obtenidos : 
<img width="739" height="730" alt="image" src="https://github.com/user-attachments/assets/054bd23e-3d7e-4e9e-ac38-3717e2c7c219" />


### Consultas de la colección Citas:
1. Conteo de citas por estado
Agrupa las citas según su estado actual (ej. pendiente, confirmada, cancelada) y proyecta el resultado en formato plano.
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
# Resultados Obtenidos : 
<img width="336" height="432" alt="image" src="https://github.com/user-attachments/assets/de4d02c4-4fd5-41a1-b349-a8458f2d0cfa" />


2. Citas detalladas con nombre del cliente y bicicleta 
Convierte clienteId y bicicletaId a ObjectId, cruza con usuarios y bicicletas, y aplana toda la información en campos simples.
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
# Resultados Obtenidos : 
<img width="960" height="767" alt="image" src="https://github.com/user-attachments/assets/a8eaab2d-3dec-49d1-bf17-ab5bdf55fb8a" />


### Consultas de la colección Ordenes de servicio:

1. Conteo de órdenes por estado operativo
Muestra cuántas órdenes hay en cada fase del taller (recibida, en_diagnostico, en_reparacion, lista_entrega, etc.) de forma plana.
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
# Resultados Obtenidos : 
<img width="408" height="517" alt="image" src="https://github.com/user-attachments/assets/89a671be-439f-41fa-bcbb-993c51c0a5a3" />


2. Resumen ejecutivo de órdenes 
Extrae información clave de las órdenes cruzando el cliente y aplanando tanto el objeto embebido recepcion como los conteos de tecnicosAsignados y accesorios, sin devolver ningún array ni subdocumento.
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
      problemaReportado:
        "$recepcion.problemaReportado",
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
# Resultados Obtenidos : 
<img width="897" height="839" alt="image" src="https://github.com/user-attachments/assets/16a84df2-0501-4c74-9240-37526185da5d" />


### Consultas de la colección Trabajos Orden:

1. Costo total real (mano de obra + repuestos aplicados) por orden
Filtra los trabajos autorizados y finalizados, calcula el subtotal de repuestos aplicados mediante $reduce (multiplicando cantidad por precioUnitarioAplicado) y agrupa por ordenId para obtener el total de trabajos finalizados, la mano de obra, los repuestos y el costo general de cada orden de mayor a menor.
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
# Resultados Obtenidos : 
<img width="448" height="458" alt="image" src="https://github.com/user-attachments/assets/86461b49-12b4-4e64-aba9-e95c5f7c7eee" />


2. Reporte de Costos Reales por Orden de Servicio
Calcula los costos reales de mano de obra y repuestos de los trabajos autorizados y finalizados por orden, y cruza el resultado con la colección ordenesServicio mediante $lookup y$unwind para proyectar un reporte plano con la bicicleta, el estado de la orden y el desglose total de costos.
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
# Resultados Obtenidos : 
<img width="736" height="548" alt="image" src="https://github.com/user-attachments/assets/1a2c98a7-b932-4e23-9ca5-ca0bf17251d1" />

### Consultas de la coleccion Revisión de entrega y entrega:
1.  En ordenesServicio: Estado de revisiones de entrega, aprobación y entregas confirmadas
Esta consulta agrupa las órdenes que ya tienen revisionEntrega o entrega, muestra cuántas revisiones fueron aprobadas vs. rechazadas, cuántas se entregaron con confirmación del cliente (confirmacionRecepcionCliente: true) y el tiempo promedio en horas desde la revisión de entrega hasta la entrega final.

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
# Resultados Obtenidos : 
<img width="548" height="291" alt="image" src="https://github.com/user-attachments/assets/c2f525f6-771e-48ce-bbf2-816982150e53" />


2. En ordenesServicio: Cumplimiento de puntos verificados en revisionEntrega
Esta consulta desarma los puntosVerificados de cada revisionEntrega para contabilizar cuántas veces cada punto de control quedó en "cumple" frente a "no_cumple".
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
# Resultados Obtenidos : 
<img width="644" height="683" alt="image" src="https://github.com/user-attachments/assets/ba2eb4ed-575d-45e5-b967-9948ba505cd2" />


### Consultas de la colección Garantías y Valoración:

1. Conteo de solicitudes por estado y procedencia (procede)
Esta consulta agrupa las solicitudes de garantía según su estado (registrada, resuelta, etc.) y si procede (true, false o null), mostrando el total de casos por combinación y cuántas tienen solución registrada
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
# Resultados Obtenidos : 
<img width="340" height="284" alt="image" src="https://github.com/user-attachments/assets/68af2f1b-24dc-4e45-8de8-26a9b2a9e489" />


2. Solicitudes de garantía con detalle del trabajo y garantía asociada
Esta consulta cruza cada solicitud de garantía con su respectivo documento en trabajosOrden (usando trabajoId) para traer el componente intervenido, la garantía asociada (duracion, condiciones, exclusiones) y el total de evidencias adjuntas.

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
      componenteTrabajo:
        "$trabajoInfo.componente",
      duracionGarantiaDias:
        "$trabajoInfo.garantia.duracion",
      condicionesGarantia:
        "$trabajoInfo.garantia.condiciones",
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
# Resultados Obtenidos :
<img width="1113" height="422" alt="image" src="https://github.com/user-attachments/assets/8916035f-d9aa-4e69-b101-751b4f60041f" />

### Estadísticas:

- Las consultas correspondientes a las estadísticas y reportes del sistema (servicios más solicitados, órdenes por estado, tiempos de atención y valoraciones del servicio) ya fueron implementadas mediante pipelines de agregación (Aggregation con MongoTemplate) en la capa de servicios del backend y validadas directamente a través de sus endpoints REST en Postman (GET /UAO/apirest/estadisticas/...). Por este motivo, no se duplican en este apartado de consultas directas sobre consola de MongoDB, ya que su ejecución, lógica de pipeline y evidencias de respuesta se encuentran documentadas en la sección de pruebas de la API.


### Manejo de excepciones
- Este apartado no aplica para consultas de agregación, ya que el manejo global de excepciones controla respuestas de error HTTP (`400`, `404`, `409`, `500`) y no define pipelines ni consultas sobre las colecciones.
