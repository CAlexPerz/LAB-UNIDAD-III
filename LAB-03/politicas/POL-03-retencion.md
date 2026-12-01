# POL-03 — Política de Retención

* **Objetivo:** Asegurar la disponibilidad de evidencia histórica para auditoría y cumplir con las obligaciones legales de conservación y supresión de datos personales.
* **Alcance:** Aplica a los registros de clientes (`public.clientes`, `comercial.clientes`), tablas de auditoría (`auditoria.cambios_clientes`) y bitácoras de ambos motores.
* **Regla:** Las bitácoras de seguridad y auditoría de cambios se conservarán por un mínimo de 1 año en almacenamiento inmutable con huella SHA-256, mientras que los datos personales de clientes inactivos se conservarán únicamente durante la vigencia comercial más el plazo legal aplicable, procediendo a su anonimización o borrado seguro al vencer.
* **Responsable:** Área Jurídica y Seguridad de la Información (definen plazos) / DBA (ejecuta depuración y archivo).
* **Excepciones:** Retención extendida por orden judicial, investigación de incidente de seguridad activo o auditoría en curso, autorizada por el Área Jurídica.
* **Evidencia:** Matriz de criterios en `evidencias/05-conservacion.md` y archivos hash `evidencias/E5-bitacora-postgresql.sha256` y `evidencias/E6-mongodb/`.
* **Revisión:** Anual.
