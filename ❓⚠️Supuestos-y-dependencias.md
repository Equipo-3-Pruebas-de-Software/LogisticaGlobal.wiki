## ❓ Supuestos
- Se considera que existe 1 sola bodega
- Se considera que solo el jefe de turno puede crear incidentes.
- Los robots deben ser ingresados al sistema desde el panel del administrador.
- Cada robot en un incidente debe tener solo un técnico.
- Cada técnico puede trabajar en un robot a la vez.
- La fecha del incidente será la fecha y hora correspondiente al momento en que el jefe de turno crea el reporte.
- Los reportes resumidos solo se generarán para incidentes cerrados.
- Los ruts son únicos e irrepetibles entre usuarios, por lo que solo puede haber un rut asociado a una cuenta.
- Todos los supervisores pueden ver todos los incidentes generados.

## ⚠️Dependencias
- node.js(v22.14.0)
- dotenv(v16.5.0)
- express(v5.1.0)
- mysql2(v3.14.1)
- chart.js(v4.4.9)
- primereact(v10.9.5)
- react(v19.0.0)
- react-dom(19.0.0)
- react-router-dom(v7.5.3)