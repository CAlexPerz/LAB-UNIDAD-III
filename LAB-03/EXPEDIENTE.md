# Expediente de auditoría interna — Base comercial

## 1. Alcance
* **Sistemas evaluados:**
  * Servidor PostgreSQL 16.14 en contenedor Docker `LABORATORIO` (`127.0.0.1:5432`), base de datos `LABORATORIO`.
  * Servidor MongoDB 7 en contenedor Docker `LAB-mongo` (`127.0.0.1:27017`), base de datos `comercial`.
* **Periodo revisado:** Operaciones y registros acumulados desde el despliegue del LAB-01 hasta el 1 de diciembre de 2026.
* **Responsable del expediente:** Administrador de Base de Datos (Custodio técnico) para revisión de Auditoría Interna de Comercializadora Norte S.A. de C.V.

## 2. Configuración de auditoría (A3)
* **PostgreSQL 16 (`evidencias/E1-configuracion-registro.txt`):** Colector de bitácoras activo (`logging_collector = on`), registro de conexiones y desconexiones habilitado (`log_connections = on`, `log_disconnections = on`) y captura de sentencias de modificación estructural y de datos configurada en `log_statement = 'mod'`.
* **Auditoría a nivel de fila (`evidencias/E3-disparadores.txt`):** Disparador `trg_auditoria_clientes` habilitado (`tgenabled = O`) sobre `public.clientes`, registrando valores anteriores y posteriores en `auditoria.cambios_clientes` (`evidencias/E4-muestra-auditoria.txt`).
* **MongoDB 7 (`evidencias/E6-mongodb/`):** Perfilador de base de datos configurado (`system.profile`) e instantáneas periódicas de privilegios almacenadas en `auditoria.instantaneas_privilegios`.

## 3. Bitácora interpretada (A3, A5)
1. **Evento 1 — Modificación no autorizada de RFC (Incidente María García, LAB-01):**
   * **Quién / Desde dónde:** Usuario `app_ventas` desde sesión de aplicación local.
   * **Cuándo:** Registrado en `auditoria.cambios_clientes` y `evidencias/E5-bitacora-postgresql.log`.
   * **Qué ocurrió:** Se ejecutó una sentencia `UPDATE` alterando el RFC de la cliente María García sin solicitud de corrección aprobada por Gerencia Comercial.
   * **Tipo y prueba:** Evento DML de integridad de datos; demuestra que el disparador `trg_auditoria_clientes` captura el estado previo y posterior para fincar responsabilidades.
2. **Evento 2 — Evasión temporal de auditoría mediante desactivación de disparador (LAB-01, lín. 163 y 169):**
   * **Quién / Desde dónde:** Primero `app_ventas` (fallido) y posteriormente `postgres` (exitoso).
   * **Cuándo:** Durante las pruebas de control de la Actividad 14 del LAB-01.
   * **Qué ocurrió:** Se ejecutó `ALTER TABLE clientes DISABLE TRIGGER trg_auditoria_clientes` y posteriormente `ENABLE TRIGGER`.
   * **Tipo y prueba:** Evento DDL crítico de seguridad; demuestra que el superusuario puede suspender la auditoría de filas, pero la bitácora del servidor (`log_statement = 'mod'`) deja rastro de la desactivación.
3. **Evento 3 — Cambio estructural autorizado en producción (LAB-03, lín. 161):**
   * **Quién / Desde dónde:** Usuario `postgres` en `127.0.0.1:5432`.
   * **Cuándo:** `2026-12-01 04:25:09.609` (dentro de la ventana aprobada).
   * **Qué ocurrió:** Se ejecutó `ALTER TABLE clientes ADD COLUMN canal_alta VARCHAR(20);` respaldado por el folio `CAM-2026-014` aprobado por el Comité de Cambios.
   * **Tipo y prueba:** Evento DDL controlado; demuestra el cumplimiento de `POL-06` mediante conciliación entre `gobierno.solicitudes_cambio` y `dba.bitacora`.

## 4. Elementos de gobierno (A1, A2)
* **Roles y responsabilidades (`evidencias/02-responsables.md`):** Se estableció la separación entre **Propietario** (Gerencia Comercial para clientes; Auditoría/Seguridad para bitácoras), **Custodio** (DBA) y **Usuarios autorizados** (`app_ventas`, `soporte_ana`).
* **Catálogo mínimo (`evidencias/04-catalogo.md`):** Inventario de 5 activos principales (`CAT-01` a `CAT-05`) distribuidos entre PostgreSQL 16 y MongoDB 7 con clasificación y propietario asignado.
* **Diccionario operativo (`evidencias/diccionario-clientes.csv`, `evidencias/03-diccionario.md`):** 11 columnas de `public.clientes` documentadas dentro del motor mediante `COMMENT` y complementadas con reglas de calidad y clasificación de privacidad.

## 5. Conservación (A3)
* Criterio definido en `evidencias/05-conservacion.md`: retención diferenciada según criticidad (90 días para accesos operativos, 180 días para DML, y mínimo 1 año con respaldo inmutable y hash SHA-256 para cambios de privilegios y tablas de auditoría), sujeto a validación legal con el Área Jurídica.

## 6. Políticas (A4)
* Se formalizaron seis políticas verificables en la carpeta `politicas/`:
  * `POL-01-acceso.md` (evidenciada con `E2-privilegios.txt` y `E5-bitacora-postgresql.log`).
  * `POL-02-respaldo.md` (regla de decisión; pendiente mecanismo técnico en Unidad V).
  * `POL-03-retencion.md` (evidenciada con `05-conservacion.md` y hashes SHA-256).
  * `POL-04-restauracion.md` (regla de decisión; pendiente mecanismo técnico en Unidad V).
  * `POL-05-datos-sensibles.md` (evidenciada con `E3-disparadores.txt`, `E4-muestra-auditoria.txt` y redacción en `E5`).
  * `POL-06-cambios-produccion.md` (evidenciada con `gobierno.solicitudes_cambio` y `06-conciliacion.md`).

## 7. Conciliación de cambios (A5)
* En `evidencias/06-conciliacion.md` se cruzaron las sentencias DDL y DCL de `dba.bitacora` contra `gobierno.solicitudes_cambio`. El cambio `CAM-2026-014` (`canal_alta`) cumplió con autorización y ventana; se identificaron cambios previos sin folio correspondientes a la preparación del laboratorio y hallazgos de seguridad heredados.

## 8. Hallazgos

| ID | Hallazgo | Fuente | Severidad | Impacto | Recomendación | Decisión requerida de |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| H-01 | Registros duplicados y con datos inválidos (RFC incompleto, correo inválido, edad `-3`) en `public.clientes` | `evidencias/01-calidad.md` | Media | Facturación errónea y pérdida de integridad comercial | Depurar registros y aprobar restricciones `UNIQUE` y `CHECK` en BD | Gerencia Comercial |
| H-02 | Desactivación temporal del disparador `trg_auditoria_clientes` sin folio de autorización | `evidencias/06-conciliacion.md` (LAB-01 lín. 169) | Alta | Pérdida de trazabilidad sobre modificaciones de datos sensibles durante el lapso desactivado | Prohibir desactivación en producción salvo emergencia documentada y alertar eventos `DISABLE TRIGGER` | Seguridad de la Información |
| H-03 | Creación de roles y otorgamiento de privilegios previos sin registro formal de aprobación | `evidencias/06-conciliacion.md` (lín. 207/210) | Media | Riesgo de accesos no autorizados o acumulación de privilegios | Regularizar matriz de accesos bajo `POL-01` | Gerencia Comercial |
| H-04 | Exposición de contraseña en texto claro en bitácora histórica (`CREATE ROLE rol_temporal`) | `evidencias/E5-bitacora-postgresql.log` | Alta | Compromiso de credenciales si la bitácora es leída sin control | Rotar contraseña, usar métodos cifrados (`SCRAM-SHA-256`) y redactar exportaciones | DBA / Seguridad |
| H-05 | Periodo inicial sin registro de sentencias (`log_statement = 'none'`) al crear `dba.bitacora` | `evidencias/06-conciliacion.md` | Baja | Vacío de evidencia en los primeros minutos de configuración del servidor | Documentar línea base inicial y proteger archivos de configuración | Auditoría Interna |

## 9. Limitaciones conocidas y riesgos aceptados (A6)
1. **Lecturas (`SELECT`) no auditadas en PostgreSQL (Verificado):** Con `log_statement = 'mod'`, las consultas de lectura sobre datos sensibles no dejan rastro; mitigable en el futuro mediante la extensión `pgaudit`. *Aceptación requerida de:* Seguridad de la Información y Gerencia Comercial.
2. **Superusuario puede deshabilitar triggers o alterar bitácoras locales (Verificado):** El rol `postgres` tiene control total sobre el motor y el sistema de archivos del contenedor; se mitiga enviando bitácoras a un servidor externo inmutable. *Aceptación requerida de:* Dirección de TI / Auditoría Interna.
3. **Ausencia de auditoría nativa granular en MongoDB Community (Verificado vs. Documentado):** La edición Community utilizada (`LAB-mongo`) no incluye el módulo nativo de auditoría de MongoDB Enterprise, supliéndose parcialmente con `system.profile` (limitado a 1 MB) e instantáneas manuales. *Aceptación requerida de:* Seguridad de la Información.

## 10. Índice de evidencias
* `sql/01-verificaciones-calidad.sql` a `sql/04-registro-cambios.sql`: Scripts SQL ejecutados.
* `evidencias/01-calidad.md` a `evidencias/06-conciliacion.md`: Análisis y tablas de gobierno.
* `evidencias/diccionario-clientes.csv`: Exportación oficial del diccionario de datos desde PostgreSQL.
* `evidencias/E1-configuracion-registro.txt`: Parámetros vigentes de bitácora.
* `evidencias/E2-privilegios.txt`: Privilegios actuales por rol.
* `evidencias/E3-disparadores.txt`: Estado activo de `trg_auditoria_clientes`.
* `evidencias/E4-muestra-auditoria.txt`: Metadatos de eventos auditados sin exposición de PII.
* `evidencias/E5-bitacora-postgresql.log` y `evidencias/E5-bitacora-postgresql.sha256`: Bitácora depurada y su huella de integridad SHA-256.
* `evidencias/E6-mongodb/`: Evidencias técnicas y comparación de MongoDB 7 (LAB-02).
* `politicas/POL-01-acceso.md` a `politicas/POL-06-cambios-produccion.md`: Normativa operativa interna.
