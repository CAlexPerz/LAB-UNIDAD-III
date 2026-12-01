# Actividad 5 — Criterio de conservación de bitácoras

## Tabla de criterio de conservación

| Registro | Ubicación actual | Riesgo de pérdida observado | Sensibilidad | Periodo propuesto | Justificación | Dónde se conserva | Quién puede leerlo | Acción al vencer |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Accesos de PostgreSQL | Archivo del colector (`pg_current_logfile()`) | Rotación del archivo; reinstalación o recreación del contenedor | Media | 90 días | Permite investigar accesos anómalos recientes sin saturar almacenamiento | Servidor centralizado de logs / almacenamiento externo | Seguridad y Auditoría | Eliminación segura |
| Cambios de privilegios y estructura | Archivo del colector | Rotación o sobrescritura del contenedor | Alta | 1 año (Plazo a confirmar con el área jurídica) | Evidencia crítica de cumplimiento (POL-01 y POL-06) para auditorías anuales | Repositorio inmutable con hash SHA-256 | Auditoría Interna y Seguridad | Archivo histórico o borrado certificado |
| Modificaciones de datos (`log_statement = 'mod'`) | Archivo del colector | Rotación de archivos y alto volumen de escritura | Alta (contiene datos personales) | 180 días | Respalda investigaciones operativas de cambios DML | Repositorio centralizado cifrado | Auditoría Interna y Seguridad | Purga automatizada |
| `auditoria.cambios_clientes` | Tabla en `LABORATORIO` | Eliminación accidental o alteración por superusuario | Alta (Contiene datos personales) | 1 año (Plazo a confirmar con el área jurídica - LFPDPPP) | Trazabilidad exacta a nivel de fila y columna de datos de clientes | Base de datos + exportación cifrada | Auditoría Interna | Anonimización o purga según ley |
| Bitácora de `mongod` | `systemLog.path` o salida estándar; `getLog` en memoria | Pérdida total al reiniciar el contenedor si no hay volumen persistente | Media | 90 días | Continuidad operativa y detección de eventos de arranque/error | Volumen persistente y colector externo | DBA y Seguridad | Rotación y borrado seguro |
| `system.profile` | Colección limitada de 1 MB | Se sobrescribe sola (*capped collection*) | Alta (contiene datos en queries) | Exportación diaria; retención 30 días | Evita pérdida por sobrescritura rápida en operaciones intensivas | Exportación JSON cifrada fuera del motor | DBA y Auditoría | Eliminación segura |
| Instantáneas de privilegios (MongoDB) | `auditoria.instantaneas_privilegios` | Borrado manual si no tiene controles de acceso estrictos | Media | 1 año | Permite comparar evolución de roles y detectar escalamiento de privilegios | Base de datos auditada | Auditoría Interna | Archivo histórico |

## Preguntas

1. **¿Por qué la bitácora de cambios de privilegios merece más tiempo de conservación que la de consultas rutinarias?**
   Porque los cambios de privilegios y estructura (`GRANT`, `REVOKE`, `ALTER`) son eventos poco frecuentes pero de altísimo impacto que definen quién puede ver o alterar toda la base; además, su volumen en disco es mínimo comparado con las consultas rutinarias.

2. **¿Qué control de integridad aplicarás a las bitácoras exportadas?**
   Cálculo de huella criptográfica **SHA-256** inmediatamente después de exportar el archivo (como en E5), almacenamiento en directorio de solo lectura/inmutable y verificación periódica del hash antes de cualquier revisión de auditoría.

3. **¿Qué diferencia hay entre conservar una bitácora y respaldar una base de datos?**
   El **respaldo** guarda una fotografía del estado de los datos para recuperar la operación ante un desastre; conservar una **bitácora** preserva la secuencia cronológica e inmutable de eventos y acciones realizadas sobre el sistema para fines forenses y de cumplimiento.