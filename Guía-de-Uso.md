
# Guía de Uso

Esta sección describe cómo utilizar el sistema una vez instalado.

## Funcionalidades principales

Algunas funcionalidades están limitadas al rol del usuario.

- Registro y autenticación de usuarios
- Gestión de datos (crear, leer, actualizar, eliminar)
- Listar servicios
- Buscar un servicio específico
- Visualizar el detalle de un servicio
- Agregar un nuevo servicio
- Editar un servicio existente
- Eliminar un servicio

## Interfaz de usuario

- El sistema cuenta con una interfaz gráfica accesible desde `http://localhost:3000`
- Los botones están claramente etiquetados y organizados por secciones.

## API 

# Autenticación
Tipo: Token Bearer (JWT)

Header requerido:

`Authorization: Bearer <token>`

# Endpoints
- GET /api/items
Obtiene una lista de todos los elementos.

Respuesta:
```
[
  {
    "id": 1,
    "nombre": "Item A",
    "descripcion": "Descripción del item A"
  },
  {
    "id": 2,
    "nombre": "Item B",
    "descripcion": "Descripción del item B"
  }
]


```

- GET /api/items/{id}
Obtiene un elemento específico por ID.

Respuesta:

```
{
  "id": 1,
  "nombre": "Item A",
  "descripcion": "Descripción del item A"
}

```

- POST /api/items
Crea un nuevo elemento.

Cuerpo del request:

```

{
  "nombre": "Nuevo item",
  "descripcion": "Una descripción"
}

```


Respuesta (201 Created):

```
{
  "id": 3,
  "nombre": "Nuevo item",
  "descripcion": "Una descripción"
}
```

PUT /api/items/{id}
Actualiza un elemento existente.

Cuerpo del request:

```
{
  "nombre": "Item actualizado",
  "descripcion": "Nueva descripción"
}

```
Respuesta:

```
{
  "id": 3,
  "nombre": "Item actualizado",
  "descripcion": "Nueva descripción"
}
```

DELETE /api/items/{id}
Elimina un elemento por ID.

Respuesta:

```
{
  "mensaje": "Elemento eliminado correctamente"
}
```



# Errores comunes

Código | Descripción
-- | --
400 | Solicitud mal formada
401 | No autorizado / Token inválido
404 | Recurso no encontrado
500 | Error interno del servidor


