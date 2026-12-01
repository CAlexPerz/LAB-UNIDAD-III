# LAB-03 — Políticas prácticas, gobierno de datos y evidencias

## Preguntas de reflexión

1. **¿Por qué el gobierno de datos no es "burocracia" en el contexto del problema inicial de la unidad?**
   Porque sin reglas escritas, propietarios definidos ni criterios de conservación, las herramientas técnicas (bitácoras y triggers) solo acumulan registros sin validez probatoria ante una auditoría ni permiten decidir quién corrige un dato erróneo.

2. **¿Qué diferencia hay entre el propietario técnico de una tabla en PostgreSQL y el propietario del dato?**
   El **propietario técnico** (`relowner`, ej. `postgres`) es el rol del SGBD que tiene control administrativo sobre el objeto en el motor; el **propietario del dato** (ej. Gerencia Comercial) es el área de negocio con autoridad para decidir quién accede a la información, para qué se usa y cuándo debe corregirse o eliminarse.

3. **¿Por qué una política sin evidencia no supera una auditoría?**
   Porque en auditoría una regla escrita sin registros verificables que demuestren su aplicación continua (bitácoras, folios aprobados, revisiones periódicas) es solo una declaración de intenciones y no prueba que el control funcione en la práctica.

4. **¿Qué parte del expediente sería la más difícil de mantener actualizada? ¿Cómo lo resolverías?**
   La **conciliación de cambios y el catálogo/diccionario** tras modificaciones continuas en producción; se resolvería automatizando el flujo de CI/CD para exigir un folio válido de `gobierno.solicitudes_cambio` y la actualización de `COMMENT` antes de permitir cualquier despliegue DDL.

5. **¿Qué hallazgo de tu expediente tiene mayor impacto y por qué?**
   La **desactivación temporal del disparador `trg_auditoria_clientes` (`H-02`)**, ya que anula el control principal de trazabilidad sobre datos personales y fiscales, permitiendo realizar modificaciones silenciosas sin dejar rastro en `auditoria.cambios_clientes`.

6. **¿Por qué documentar una limitación es preferible a ocultarla ante una auditoría?**
   Porque demuestra transparencia, madurez en la gestión de riesgos y control sobre el entorno; documentar una limitación permite establecer controles compensatorios y formalizar la aceptación del riesgo por la dirección, mientras que ocultarla constituye un hallazgo grave de falta de integridad.
