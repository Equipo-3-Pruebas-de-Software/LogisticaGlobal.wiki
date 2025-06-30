# Backend
## Endpoints

### POST api/auth/login:

Verifica las credenciales del usuario para el login

**request:**

body: `{ rut: rut, clave: contraseña }`

params: `/`

**response:**

exito:

`{ success: true, ruta: "/${user.rol}", usuario: user}`

errores:

`{ error: "Faltan datos requeridos" }`

`{ error: "Error en el servidor" }`

`{ error: "Credenciales inválidas" }`

### POST api/auth/funcionarios:

Agrega un usuario y sus credenciales a la base de datos

**request:**

body: `{ nombre: nombre, rut: rut, rol: rol, password: contraseña, firma: firma (solo si es supervisor) }`

params: `/`

**response:**

exito:

`{ message: 'Supervisor creado correctamente' }`

`{ message: 'Jefe de turno creado correctamente' }`

`{ message: 'Técnico creado correctamente' }`

errores:

`{ error: "Faltan campos obligatorios" }`

`{ error: "Error al crear supervisor" }`

`{ error: "Error al crear jefe de turno" }`

`{ error: "Error al crear técnico" }`

`{ error: "Rol no válido" }`

### POST api/auth/funcionarios-update:

Actualiza los datos de un funcionario (contraseña y/o firma en caso de ser supervisor)

**request:**

body: `{ rut: rut, rol: rol, password: contraseña, firma: firma (solo si es supervisor) }`

params: `/`

**response:**

exito:

`{ message: 'Supervisor actualizado correctamente' }`

`{ message: 'Jefe de turno actualizado correctamente' }`

`{ message: 'Técnico actualizado correctamente' }`

errores:

`{ error: "Faltan campos obligatorios" }`

`{ error: "Error al actualizado supervisor" }`

`{ error: "Supervisor no encontrado" }`

`{ error: "Error al actualizado jefe de turno" }`

`{ error: "Jefe de turno no encontrado" }`

`{ error: "Error al actualizado técnico" }`

`{ error: "Técnico no encontrado" }`

`{ error: "Rol no válido" }`

### POST api/auth/funcionarios-delete:

Borra a un funcionario de la base de datos (en realidad no se borra, solo se cambia un parametro "activo")

**request:**

body: `{ rut: rut, rol: rol }`

params: `/`

**response:**

exito:

`{ message: 'Supervisor borrado correctamente' }`

`{ message: 'Jefe de turno borrado correctamente' }`

`{ message: 'Técnico borrado correctamente' }`

errores:

`{ error: "Faltan campos obligatorios" }`

`{ error: "Error al borrar supervisor" }`

`{ error: "Supervisor no encontrado" }`

`{ error: "Error al borrar jefe de turno" }`

`{ error: "Jefe de turno no encontrado" }`

`{ error: "Error al borrar técnico" }`

`{ error: "Técnico no encontrado" }`

`{ error: "Rol no válido" }`

### GET api/auth/supervisores:

Retorna todos los supervisores junto con los incidentes que estan a su cargo

**request:**

body: `{ }`

params: `/`

**response:**

exito:

`{ { rut: rut, nombre: nombre, firma: firma, clave: clave, activo: 1, incidentes: [ { incidente }, ..., { incidente } ] }, ...,`

 ` { rut: rut, nombre: nombre, firma: firma, clave: clave, activo: 1, incidentes: [ { incidente }, ..., { incidente } ] } }`

errores:

`{ error: "Error obteniendo supervisores" }`

`{ error: "No se ha encontrado ningun supervisor" }`

`{ error: "Error al obtener incidentes de un supervisor" }`

### GET api/auth/jefes-turno:

Retorna todos los jefes de turno junto con los incidentes que reportaron

**request:**

body: `{ }`

params: `/`

**response:**

exito:

`{ { rut: rut, nombre: nombre, clave: clave, activo: 1, incidentes: [ { incidente }, ..., { incidente } ] }, ...,`

  `{ rut: rut, nombre: nombre, clave: clave, activo: 1, incidentes: [ { incidente }, ..., { incidente } ] } }`

errores:

`{ error: "Error obteniendo jefes de turno" }`

`{ error: "No se ha encontrado ningun jefe de turno" }`

`{ error: "Error al obtener incidentes de un jefe de turno" }`

### GET incidentes:
Retorna toda la tabla "incidentes", se utiliza para la búsqueda de incidentes con/sin filtros.

**request:**

body: `{ }`

params: `/`

**response:**

exito: 

`{ incidentes:[ { lista de }, { todos los }, { incidentes } ] }`

error:

`{ message: "Error al obtener incidentes" }`

### GET incidentes/dashboard:

DESCRIPCION

**request:**

body: `{ }`

params: `/`

**response:**

exito:

`{ tecnicos: [ { disponibilidad: disponibilidad, total: total }, { disponibilidad: disponibilidad, total: total } ],`

  `robots: [ { estado: estado, total: total }, ..., { estado: estado, total: total } ],`

  `incidentes: [ { estado: estado, total: total }, ..., { estado: estado, total: total } ],`

  `prioridades:[ { prioridad: prioridad, total: total }, ..., { prioridad: prioridad, total: total } ], `

  `gravedades: [ { gravedad: gravedad, total: total }, ..., { gravedad: gravedad, total: total } ] }`

errores:

`{ error: "Error al obtener los datos del dashboard" }`

### GET incidentes/id_incidente:
Retorna la información de 1 incidente y sus detalles(tabla incidentes_robots_tecnicos).

**request:**

body: `{ }`

params: `/id_incidente` (corresponde a la id del incidente a retornar)

**response:**

exito:

`{ incidente: { fila de la tabla incidente }, detalles: [ { filas de }, { la tabla },{ incidente_robot_detalles } ] }`

errores:

`{ error: "Falta id_incidente" }`

`{ error: "Error obteniendo incidente" }`

`{ error: "Incidente no encontrado" }`

`{ error: "Error obteniendo detalles" }`

### POST incidentes:

Crea un incidente con y las filas de la tabla incidente_robot_detalles correspondientes.

**request:**

body: `{ lugar: lugar, descripcion: descripcion, robots: [id, ... , id] }`

params: `/`

**response:**

exito:

`{ success: true, incidenteId: id_incidente }`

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

body: `{ id_incidente: id, supervisor_asignado: rut_supervisor, prioridad: prioridad, gravedad: gravedad }`

params: `/`

**response:**

exito:

`{ success: true, message: "Incidente actualizado correctamente" }`

errores:

`{ error: "Datos incompletos para asignación" }`

`{ error: "Error actualizando incidente" }`

`{ error: "Incidente no encontrado" }`

### PATCH incidentes/resolver:

Resuelve el incidente y actualiza los tecnicos y robots involucrados

**request:**

body: `{ rut_supervisor: rut del supervisor, firma: firma, id_incidente: id del incidente }`

params: `/`

**response:**

exito:

`{ success: true, id_incidente: id del incidente }`

errores:

`{ error: "Error obteniendo la firma" }`

`{ error: "Firma no coincide con la almacenada en base de datos" }`

`{ error: "Error iniciando transacción" }`

`{ error: "Error actualizando incidente" }`

`{ error: "Incidente no encontrado" }`

`{ error: "Error obteniendo detalles" }`

`{ error: "Error actualizando disponibilidad del técnico" }`

`{ error: "Error actualizando estado del robot" }`

`{ error: "Error al confirmar transacción" }`

### PATCH incidentes-robots-tecnicos/asignar-tecnico:

Asigna un técnico a un robot en un incidente

**request:**

body: `{ id_incidente: id, id_robot: id, rut_tecnico: rut }`

params: `/`

**response:**

exito:

`{ success: true, message: "Técnico asignado correctamente" }`

errores:

`{ error: "Faltan datos requeridos" }`

`{ error: "Error asignando técnico al robot" }`

`{ error: "Incidente/robot no encontrado" }`

`{ error: "Error actualizando disponibilidad del técnico" }`

### PATCH incidentes-robots-tecnicos/subir-ficha:

Sube una ficha(descripción del trabajo realizado en un robot) a la base de datos y, en caso de que no falten más fichas para el incidente, habilita que el supervisor pueda firmar el incidente

**request:**

body: `{ id_incidente: id del incidente, id_robot: id del robot, descripcion: ficha }`

params: `/`

**response:**

exito:

`{ success: true, message: "Ficha subida, no todos los robots tienen ficha" }`

`{ success: true, message: "Ficha y fecha_espera_aprovacion registrada" }`

errores:

`{ error: "Faltan datos requeridos" }`

`{ error: "Error al subir la ficha" }`

`{ error: "Incidente/tecnico no encontrado" }`

`{ error: "Error verificando descripciones" }`

`{ error: "Descripción actualizada, pero error al actualizar fecha_espera_aprovacion" }`

### GET incidentes-robots-tecnicos/robots-asignados/rut_tecnico:

Retorna los robots asignados a un técnico

**request:**

body: `{ }`

params: `/rut_tecnico`

**response:**

exito:

`{ [ { robot }, ... , { robot } ] }`

errores:

`{ error: "El rut del técnico es requerido" }`

`{ error: "Error obteniendo robots asignados" }`

### GET incidentes-robots-tecnicos/obtener-ficha:

Retorna una instancia incidente/robot/tecnico en particular (con el objetivo de extraer la ficha)

**request:**

body: `{ id_incidente: id del incidente, id_robot: id del robot, rut_tecnico: rut del técnico }`

params: `/`

**response:**

exito:

`{ {id_robot: id robot, id_incidente: id incidente, rut_tecnico: rut del técnico, fecha_asignacion: fecha, descripcion: ficha } }`

errores:

`{ error: "Faltan datos requeridos" }`

`{ error: "Error al obtener la ficha" }`

`{ error: "Ficha no encontrada" }`

### POST robots:

Se agrega un nuevo robot a la base de datos

**request:**

body: `{ lugar_trabajo: lugar de trabajo }`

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

body: `{ id: id, lugar: lugar de trabajo }`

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

body: `{ id:id }`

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

`{ tecnicos: [ { tecnico }, ... , { tecnico } ] }`

errores:

`{ error: "Database error" }`

### GET tecnicos/all:

Retorna todos los técnicos.

**request:**

body: `{ }`

params: `/`

**response:**

exito:

`{ tecnicos: [ { tecnico }, ... , { tecnico } ] }`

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