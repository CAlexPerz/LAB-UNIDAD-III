# POL-05 — Política de Uso de Datos Sensibles

* **Objetivo:** Proteger la confidencialidad de los datos personales y fiscales de los clientes frente a exposiciones indebidas o consultas no justificadas.
* **Alcance:** Aplica a todas las columnas clasificadas como datos personales (`nombre`, `correo`, `telefono`, `rfc`, `edad`) en PostgreSQL y MongoDB, así como a sus copias en bitácoras y auditoría.
* **Regla:** El acceso directo a datos personales sin enmascarar está restringido exclusivamente a aplicaciones y roles cuya finalidad operativa lo justifique; el personal de soporte debe consultar vistas enmascaradas y toda modificación sobre datos sensibles quedará auditada automáticamente. Asimismo, toda exportación de bitácoras debe redactar secretos o credenciales antes de compartirse.
* **Responsable:** Gerencia Comercial (propietario) / Seguridad de la Información (supervisa) / DBA (implementa controles técnicos).
* **Excepciones:** Extracciones temporales para atención de requerimientos legales o auditoría forense, autorizadas por Gerencia Comercial y Seguridad.
* **Evidencia:** Disparo activo en `evidencias/E3-disparadores.txt`, registros en `evidencias/E4-muestra-auditoria.txt`, vista enmascarada `public.clientes_soporte` y redacción `<REDACTED>` en `evidencias/E5-bitacora-postgresql.log`.
* **Revisión:** Semestral.
