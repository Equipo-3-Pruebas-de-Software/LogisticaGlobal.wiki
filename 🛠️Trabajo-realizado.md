# Backend
## Endpoints
### GET incidentes:
Retorna toda la tabla "incidentes", se utiliza para la búsqueda de incidentes con/sin filtros

**request:**

body: `{}`

params: `/`

**response:**

exito: 

`{ "incidentes":[ { lista de }, { todos los }, { incidentes } ] }`

error:

`{ message: "Error al obtener incidentes" }`

### GET incidentes/id_incidente:
Retorna la información de 1 incidente y sus detalles(tabla incidentes_robots_tecnicos)

**request:**

body: `{}`

params: `/id_incidente` (corresponde a la id del incidente a retornar)

**response:**

exito:

`{ "incidente": { fila de la tabla incidente }, "detalles": [ { filas de }, { la tabla },{ incidente_robot_detalles } ] }`

errores:

`{ error: "Falta id_incidente" }`

`{ error: "Error obteniendo incidente" }`

`{ error: "Incidente no encontrado" }`

`{ error: "Error obteniendo detalles" }`

### POST incidentes:

Crea un incidente con y las filas de la tabla incidente_robot_detalles correspondientes

**request:**

body: `{ "lugar": lugar, "descripcion": descripcion, "robots": [id, ... , id] }`

params: `/`

**response:**

exito:

`{ "incidente": { fila de la tabla incidente }, "detalles": [ { filas de }, { la tabla },{ incidente_robot_detalles } ] }`

errores:

`{ error: "Falta id_incidente" }`

`{ error: "Error obteniendo incidente" }`

`{ error: "Incidente no encontrado" }`

`{ error: "Error obteniendo detalles" }`

### PATCH incidentes:
[descripción]
[body(JSON)]
[respuestas]

### PATCH incidentes-robots-tecnicos/asignar-tecnico:
[descripción]
[body(JSON)]
[respuestas]

### GET tecnicos:
[descripción]
[body(JSON)]
[respuestas]

# Frontend
## Vista Jefe de turno
- Creación de Nuevo Incidente

## Vista Supervisor
- Clasificación de Nuevo Incidente
- Filtros de Incidentes
- Trazabilidad de Incidentes tipo Starken

## Vista Técnico
- Robots asignados (sin unión al backend)