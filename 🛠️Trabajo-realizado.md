# Backend
## Endpoints
### GET incidentes:
Retorna toda la tabla "incidentes", se utiliza para la búsqueda de incidentes con/sin filtros.

**request:**

body: `{ }`

params: `/`

**response:**

exito: 

`{ "incidentes":[ { lista de }, { todos los }, { incidentes } ] }`

error:

`{ message: "Error al obtener incidentes" }`

### GET incidentes/id_incidente:
Retorna la información de 1 incidente y sus detalles(tabla incidentes_robots_tecnicos).

**request:**

body: `{ }`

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

Crea un incidente con y las filas de la tabla incidente_robot_detalles correspondientes.

**request:**

body: `{ "lugar": lugar, "descripcion": descripcion, "robots": [id, ... , id] }`

params: `/`

**response:**

exito:

`{ "success": true, "incidenteId": id_incidente }`

errores:

`{ error: "Datos incompletos" }`

`{ error: "Error iniciando transacción" }`

`{ error: "Error creando incidente" }`

`{ error: "Error agregando robot al incidente" }`

`{ error: "Error actualizando estado del robot" }`

`{ error: "Error al confirmar transacción" }`

### PATCH incidentes:

Crea actualiza los parámetros de supervisor asignado, prioridad y gravedad de un incidente en especifico.

**request:**

body: `{ "id_incidente": id, "supervisor_asignado": rut_supervisor, "prioridad": prioridad, "gravedad": gravedad }`

params: `/`

**response:**

exito:

`{ "success": true, "message": "Incidente actualizado correctamente" }`

errores:

`{ error: "Datos incompletos para asignación" }`

`{ error: "Error actualizando incidente" }`

`{ error: "Incidente no encontrado" }`

### PATCH incidentes-robots-tecnicos/asignar-tecnico:

Asigna un técnico a un robot en un incidente

**request:**

body: `{ "id_incidente": id, "id_robot": id, "rut_tecnico": rut }`

params: `/`

**response:**

exito:

`{ "success": true, "message": "Técnico asignado correctamente" }`

errores:

`{ error: "Faltan datos requeridos" }`

`{ error: "Error asignando técnico al robot" }`

`{ error: "Incidente/robot no encontrado" }`

`{ error: "Error actualizando disponibilidad del técnico" }`

### POST robots:

Se agrega un nuevo robot a la base de datos

**request:**

body: `{ "lugar_trabajo": lugar de trabajo }`

params: `/`

**response:**

exito:

`{ message: "Robot registrado exitosamente", robot_id: id del robot(generada automaticamente) }`

errores:

`{ error: "El campo lugar_trabajo es obligatorio" }`

`{ error: "Error al registrar el robot" }`

### GET robots:

Retorna todos los robots

**request:**

body: `{ }`

params: `/`

**response:**

exito:

`{ [ { robot }, ... , { robot } ] }`

errores:

`{ error: "Error al obtener los robots" }`

### PATCH robots/actualizar-robot:

Cambia el lugar de trabajo del robot

**request:**

body: `{ "id": id, "lugar": lugar de trabajo }`

params: `/`

**response:**

exito:

`{ message: "Lugar de trabajo actualizado correctamente" }`

errores:

`{ error: "Faltan campos obligatorios" }`

`{ error: "Error al actualizar lugar de trabajo" }`

`{ error: "Robot no encontrado" }`

### PATCH robots/eliminar-robot:

Borra el robot de la base de datos (en realidad no se borra, solo se cambia un parametro "activo")

**request:**

body: `{ "id":id }`

params: `/`

**response:**

exito:

`{ message: "Robot eliminado correctamente" }`

errores:

`{ error: "Faltan campos obligatorios" }`

`{ error: "Error al borrar el robot" }`

`{ error: "Robot no encontrado" }`

### GET tecnicos/:

Retorna todos los técnicos disponibles(disponibilidad=1).

**request:**

body: `{ }`

params: `/`

**response:**

exito:

`{ "tecnicos": [ { tecnico }, ... , { tecnico } ] }`

errores:

`{ error: "Database error" }`

### GET tecnicos/all:

Retorna todos los técnicos.

**request:**

body: `{ }`

params: `/`

**response:**

exito:

`{ "tecnicos": [ { tecnico }, ... , { tecnico } ] }`

errores:

`{ error: "Error al obtener técnicos" }`

### GET tecnicos/robots-asignados/rut:

Retorna los robots asignados a un técnico.

**request:**

body: `{ }`

params: `/rut`

**response:**

exito:

`{ [ { robot }, ... , { robot } ] }`

errores:

`{ error: "Error de base de datos" }`


# Frontend
## Entrega 1
### Vista Jefe de turno
- Creación de Nuevo Incidente

### Vista Supervisor [Terminada]
- Clasificación de Nuevo Incidente
- Filtros de Incidentes
- Trazabilidad de Incidentes tipo Starken
- Resolución de Incidentes

### Vista Técnico
- Robots asignados (sin unión al backend)

## Entrega 2
* Mejora del _responsive_ en toda la aplicación.
### Vista Administrador
- Gestión de Usuarios (supervisor, jefe de turno y técnico). [Creación, visualización, actualización y eliminación]
- Gestión de Robots [Creación, visualización, actualización y eliminación]
- Dashboard de Administrador [Reportes]

### Vista Supervisor [Sin avances]

### Vista Técnico
- Robots asignados [Se unió con el backend. Además, ahora muestra los robots asignados actualmente y los que ya fueron trabajados en el pasado]

### CI/CD
Implementación de un pipeline de integración continua utilizando Jenkins. Para esto, se construyeron imágenes de la aplicación con Docker, que fueron almacenadas en Docker Hub. Cada vez que Jenkins ejecuta el pipeline, estas imágenes se actualizan automáticamente y se despliegan en AWS, asegurando así un flujo de publicación continuo y controlado. Además, se intró Jenkins con Slack.

## Entrega 3
* Mejoras _bugs_ visuales en la aplicación.
* Refactor de Código
### Vista Administrador
- Mejora Dashboard de Administrador [Reportes]

### Vista Supervisor
- Mejora Dashboard de Supervisor [Reportes]

### Vista Técnico [Terminada E2]