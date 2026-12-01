# POL-02 — Política de Respaldo

* **Objetivo:** Garantizar la disponibilidad y recuperabilidad de los datos operativos, de gobierno y de auditoría ante fallos técnicos o pérdida de información.
* **Alcance:** Aplica a las bases de datos `LABORATORIO` (PostgreSQL 16) y `comercial` (MongoDB 7), incluyendo esquemas `public`, `auditoria` y `gobierno`.
* **Regla:** Se deben realizar respaldos completos diarios de las bases de datos y respaldos incrementales/continuos de registros de transacciones, almacenándolos cifrados fuera del contenedor principal. El DBA verificará semanalmente la integridad de los archivos generados. *(El procedimiento técnico se definirá en la Unidad V).*
* **Responsable:** Gerencia de TI (define disponibilidad) / DBA (ejecuta y verifica).
* **Excepciones:** Ventanas de mantenimiento programadas y aprobadas por el Comité de Cambios bajo POL-06.
* **Evidencia:** Hoy no existe registro automatizado de respaldos en este laboratorio (se implementará y evidenciará en la Unidad V).
* **Revisión:** Semestral.
