#las consultas y agregaciones usadas, con su explicación.

1. Conteo de usuarios por rol ($group + $sort)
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

2. Directorio resumido de clientes ($match + $project)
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