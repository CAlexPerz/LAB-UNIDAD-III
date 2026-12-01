# Actividad 2 — Propietarios, custodios y usuarios

## Matriz de responsables

| Conjunto de datos | Propietario | Custodio | Usuarios autorizados | Quién aprueba accesos | Quién aprueba correcciones |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `LABORATORIO.public.clientes` (PostgreSQL) | Gerencia Comercial | DBA | `app_ventas` (lectura/escritura), `soporte_ana` (lectura enmascarada) | Gerencia Comercial | Gerencia Comercial |
| `auditoria.cambios_clientes` (PostgreSQL) | Auditoría Interna / Seguridad | DBA (solo inserción vía trigger) | Auditoría Interna (solo lectura) | Auditoría Interna | No modificable (inmutable) |
| Bitácora de PostgreSQL (`dba.bitacora`) | Seguridad de la Información / Auditoría | DBA / Administrador de Sistemas | Auditoría Interna, Seguridad | Seguridad de la Información | No modificable (inmutable) |
| `comercial.clientes` (MongoDB) | Gerencia Comercial | DBA | Aplicación Tienda Web | Gerencia Comercial | Gerencia Comercial |
| `comercial.system.profile` (MongoDB) | DBA / Arquitectura de Datos | DBA | DBA, Auditoría Interna | DBA / Seguridad | No modificable (rotativa) |

## Preguntas

1. **¿Por qué el propietario de `auditoria.cambios_clientes` no debería ser el mismo que opera `clientes`?**
   Por el principio de **segregación de funciones**. Si el mismo responsable operara los datos y gobernara su propia auditoría, podría ocultar modificaciones indebidas o eliminar evidencia de fraude sin supervisión independiente.

2. **¿Quién debería poder leer las bitácoras y la vista `dba.bitacora`? Relaciónalo con lo observado en el LAB-01 (secretos en la bitácora).**
   Únicamente personal autorizado de **Auditoría Interna y Seguridad de la Información** (y el DBA bajo estricta supervisión). En el LAB-01 se observó que las bitácoras registran credenciales en texto claro (como contraseñas en `CREATE ROLE`), por lo que abrir su lectura comprometería cuentas privilegiadas.

3. **¿Qué ocurre con la responsabilidad sobre un dato cuando nadie la tiene asignada? Relaciónalo con el problema inicial de la unidad.**
   Se diluye la rendición de cuentas (*accountability*): ante un error de calidad, filtración o cambio indebido, nadie sabe quién debe autorizar su corrección ni quién responde legalmente por el uso del dato, dejando el control técnico sin respaldo operativo. 