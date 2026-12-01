# Actividad 7 — Registro de cambios y conciliación

## Tabla de conciliación

| Momento (bitácora) | Usuario | Sentencia | Folio que lo autoriza | ¿Autorizado? | Hallazgo |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `2026-12-01 04:15:43.041` | `postgres` | `ALTER TABLE clientes ADD COLUMN segmento VARCHAR(20)` | Ninguno | No | Ajuste de preparación del entorno (LAB-01/03) ejecutado sin folio formal. |
| `2026-12-01 04:21:38.213` | `postgres` | `CREATE SCHEMA gobierno; REVOKE ALL... CREATE TABLE gobierno.solicitudes_cambio` | Ninguno | No (Preparación) | Creación de infraestructura de gobierno de la Actividad 7 (previa al registro). |
| `2026-12-01 04:25:09.609` | `postgres` | `ALTER TABLE clientes ADD COLUMN canal_alta VARCHAR(20)` | `CAM-2026-014` | Sí | Cambio ejecutado dentro de la ventana autorizada. |
| `2026-12-01 04:31:07.188` | `postgres` | `CREATE ROLE app_ventas LOGIN;` | Ninguno | No | Creación de rol operativo sin solicitud de cambio registrada (hallazgo de control de acceso). |
| (Ref. LAB-01 lín. 163/169) | `app_ventas` / `postgres` | `ALTER TABLE clientes DISABLE TRIGGER trg_auditoria_clientes` | Ninguno | No | **Hallazgo crítico:** Evasión temporal del mecanismo de auditoría de datos. |


### Evidencias de querys y comandos
![](../recursos/act7_01.png)
![](../recursos/act7_02.png)
![](../recursos/act7_03.png)
![](../recursos/act7_04.png)
## Preguntas

1. **¿Qué cambios de la bitácora no tienen folio? Clasifícalos: ¿son de preparación del laboratorio o representan hallazgos?**
   * **Preparación del laboratorio:** `CREATE SCHEMA gobierno`, `CREATE TABLE gobierno.solicitudes_cambio` y `ALTER TABLE clientes ADD COLUMN segmento` (ajustes necesarios para montar el entorno de práctica).
   * **Hallazgos de seguridad:** `CREATE ROLE app_ventas`, otorgamientos de privilegios (`GRANT`/`REVOKE`) y la desactivación del disparador `trg_auditoria_clientes` sin ticket de aprobación.

2. **La desactivación del disparador del LAB-01 (Actividad 14), ¿qué tan grave es como hallazgo? ¿Por qué? ¿Qué distingue la línea 163 de la 169?**
   Es de **severidad Alta**, porque crea un punto ciego deliberado donde los cambios a datos sensibles dejan de registrarse en `auditoria.cambios_clientes`. La línea 163 muestra un intento fallido por un usuario de aplicación (`app_ventas` sin permisos), mientras que la línea 169 muestra la ejecución exitosa por el superusuario `postgres`.

3. **¿Qué limitación tiene esta conciliación si `log_statement` estuvo en `none` durante algún periodo?**
   Cualquier cambio estructural o de privilegios ejecutado mientras `log_statement = 'none'` es invisible en la bitácora (como ocurrió al crear la vista `dba.bitacora`), impidiendo garantizar al 100% que no hubo alteraciones previas no autorizadas.

4. **¿Quién debería realizar la conciliación: el DBA que hizo los cambios u otra persona?**
   **Otra persona independiente** (Auditoría Interna o Seguridad de la Información), para evitar que el mismo DBA que ejecutó un cambio no autorizado pueda omitirlo o encubrirlo en el reporte.
