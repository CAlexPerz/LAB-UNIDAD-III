# POL-01 — Política de Acceso

* **Objetivo:** Prevenir el acceso no autorizado y el uso de privilegios excesivos sobre los datos comerciales y de auditoría.
* **Alcance:** Aplica a todos los usuarios, roles de aplicación y administradores en PostgreSQL 16 (`LABORATORIO`) y MongoDB 7 (`LAB-mongo`) en ambiente de producción.
* **Regla:** Todo otorgamiento o modificación de privilegios (`GRANT`/`REVOKE` o creación de roles) requiere una solicitud aprobada por el propietario del dato antes de su ejecución. El DBA aplicará el principio de mínimo privilegio y revisará mensualmente los permisos vigentes conciliándolos contra las solicitudes aprobadas.
* **Responsable:** Propietario del dato (aprueba) / DBA (ejecuta) / Auditoría Interna (verifica).
* **Excepciones:** Accesos de emergencia ante incidentes críticos autorizados verbalmente por Gerencia, los cuales deben formalizarse por escrito en menos de 24 horas.
* **Evidencia:** Archivo `evidencias/E2-privilegios.txt`, líneas `statement: GRANT/REVOKE/CREATE ROLE` en `evidencias/E5-bitacora-postgresql.log` e instantáneas `auditoria.instantaneas_privilegios` (E6).
* **Revisión:** Trimestral.
