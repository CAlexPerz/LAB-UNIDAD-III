# POL-06 — Política de Cambios en Producción

* **Objetivo:** Eliminar modificaciones estructurales o de configuración no probadas ni autorizadas en el ambiente operativo real.
* **Alcance:** Aplica a todo cambio DDL (`CREATE`, `ALTER`, `DROP`), DCL o de parámetros de configuración en el ambiente de **producción** (definido en Unidad I como el entorno activo que soporta la operación comercial real de la empresa).
* **Regla:** Antes de ejecutar un cambio en producción, debe existir una solicitud aprobada con folio y ventana definida en `gobierno.solicitudes_cambio`; durante la ventana, el DBA ejecutará únicamente lo aprobado y documentará los metadatos; después, Auditoría Interna conciliará la bitácora contra los folios autorizados.
* **Responsable:** Comité de Cambios (aprueba) / DBA (ejecuta) / Auditoría Interna (concilia).
* **Excepciones:** Cambios de emergencia para restablecer un servicio caído, aprobados por el líder de TI con registro retroactivo obligatorio en `gobierno.solicitudes_cambio` dentro de las siguientes 24 horas.
* **Evidencia:** Tabla `gobierno.solicitudes_cambio` (`sql/04-registro-cambios.sql`) y conciliación documentada en `evidencias/06-conciliacion.md`.
* **Revisión:** Semestral.
