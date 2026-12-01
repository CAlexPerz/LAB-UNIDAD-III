# Actividad 3 — Diccionario de datos operativo dentro del motor

## Diccionario complementario (metadatos de gobierno)

| Columna | Clasificación (Unidad II) | Finalidad | Control aplicado | ¿Cambios auditados? | Regla de calidad |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | Identificador interno | Llave primaria secuencial | Solo lectura (secuencia) | Sí, LAB-01 Parte B | `NOT NULL`, `PRIMARY KEY` |
| `nombre` | Dato personal (identificador) | Identificación del cliente | Acceso restringido por rol | Sí, LAB-01 Parte B | `NOT NULL`, longitud <= 120 |
| `correo` | Dato personal (contacto) | Notificaciones y acceso | Acceso restringido por rol | Sí, LAB-01 Parte B | `NOT NULL`, formato email, único |
| `telefono` | Dato personal (contacto) | Atención y seguimiento | Acceso restringido por rol | Sí, LAB-01 Parte B | Longitud <= 20, numérico |
| `rfc` | Dato personal (fiscal) | Facturación electrónica | Vista enmascarada para soporte (U2) | Sí, LAB-01 Parte B | Formato RFC válido (13 chars) |
| `edad` | Dato personal (demográfico) | Analítica agregada | Consulta agregada en esquema `analitica` | Sí, LAB-01 Parte B | Rango entre 18 y 120 años |
| `ciudad` | Dato demográfico | Segmentación regional | Sin restricción especial | Sí, LAB-01 Parte B | Catálogo normalizado |
| `codigo_postal` | Dato demográfico | Logística y facturación | Sin restricción especial | Sí, LAB-01 Parte B | 5 dígitos numéricos |
| `fecha_alta` | Metadato operativo | Antigüedad del cliente | Valor por defecto `CURRENT_DATE` | Sí, LAB-01 Parte B | Fecha válida `<= CURRENT_DATE` |
| `segmento` | Dato comercial | Estrategias de venta | Uso interno comercial | Sí, LAB-01 Parte B | Valores permitidos de negocio |
| `canal_alta` | Metadato operativo | Trazabilidad de captación | Agregada bajo folio `CAM-2026-014` | Sí, LAB-01 Parte B | Catálogo de canales |

### Evidencias de querys y comandos
![](../recursos/act3_01.png)
![](../recursos/act3_02.png)
![](../recursos/act3_03.png)
## Preguntas

1. **¿Qué ventaja tiene guardar el significado en `COMMENT` en lugar de solo en un documento aparte?**
   Los metadatos viven junto al objeto dentro del propio SGBD (`pg_description`), evitando que la documentación quede desactualizada o separada de la base, y permitiendo consultarlos directamente vía SQL o herramientas administrativas.

2. **¿Quedaron registrados los `COMMENT` en la bitácora? ¿Con qué nivel de `log_statement`?**
   Sí, quedaron registrados porque `COMMENT` es una sentencia DDL y en el servidor `log_statement` está configurado en `'mod'` (que captura tanto sentencias DDL como DML de modificación).

3. **¿Qué información del diccionario debe mantenerse fuera del motor? ¿Por qué?**
   Detalles sensibles de seguridad como algoritmos de enmascaramiento, ubicación exacta de respaldos, credenciales, matrices detalladas de riesgo y procedimientos de respuesta a incidentes, ya que exponerlos dentro del motor facilitaría el reconocimiento a un atacante con acceso de lectura al catálogo.
