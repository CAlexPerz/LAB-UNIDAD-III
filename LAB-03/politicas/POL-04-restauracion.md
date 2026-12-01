# POL-04 — Política de Restauración

* **Objetivo:** Evitar la sobrescritura accidental de datos productivos o la pérdida de registros recientes durante procesos de recuperación.
* **Alcance:** Aplica a cualquier restauración total o parcial de bases de datos o colecciones en ambientes de producción y pruebas.
* **Regla:** Ninguna restauración en producción puede ejecutarse sin autorización expresa del propietario del dato y del responsable de TI; toda restauración debe probarse previamente en un ambiente aislado para validar la integridad de los datos antes de promoverse. *(El procedimiento técnico se definirá en la Unidad V).*
* **Responsable:** Propietario del dato y Gerencia de TI (autorizan) / DBA (ejecuta).
* **Excepciones:** Ninguna; en contingencias mayores la autorización se documenta en bitácora de incidentes con firma posterior.
* **Evidencia:** Hoy no existe registro de pruebas de restauración (se documentará en la Unidad V; en caso de ejecutarse, quedará registrada en `evidencias/E5-bitacora-postgresql.log`).
* **Revisión:** Semestral.
