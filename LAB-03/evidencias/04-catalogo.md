# Actividad 4 — Catálogo mínimo de datos

## Catálogo de conjuntos de datos

| ID | Conjunto de datos | Motor | Ubicación | Propietario | Custodio | Clasificación | Contiene datos personales | Finalidad | Conservación | Diccionario |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| CAT-01 | Clientes | PostgreSQL 16 | `LABORATORIO (127.0.0.1:5432) / LABORATORIO / public.clientes` | Gerencia Comercial | DBA | Confidencial | Sí | Gestión comercial y facturación | Vigencia comercial + plazo legal | `diccionario-clientes.csv` |
| CAT-02 | Auditoría de clientes | PostgreSQL 16 | `LABORATORIO (127.0.0.1:5432) / LABORATORIO / auditoria.cambios_clientes` | Auditoría Interna | DBA | Restringida | Sí (`valores_antes/despues`) | Trazabilidad forense de cambios | Mínimo 1 año (confirmar jurídico) | Esquema `auditoria` |
| CAT-03 | Registro de cambios | PostgreSQL 16 | `LABORATORIO (127.0.0.1:5432) / LABORATORIO / gobierno.solicitudes_cambio` | Comité de Cambios | DBA | Interna | No | Control de autorizaciones DDL/DCL | 3 años para auditoría | Esquema `gobierno` |
| CAT-04 | Clientes (tienda) | MongoDB 7 | `LAB-mongo (127.0.0.1:27017) / comercial / clientes` | Gerencia Comercial | DBA | Confidencial | Sí | Operación de tienda en línea | Vigencia comercial + plazo legal | Esquema documental U2 |
| CAT-05 | Perfilado | MongoDB 7 | `LAB-mongo (127.0.0.1:27017) / comercial / system.profile` | DBA / Seguridad | DBA | Restringida | Sí (filtros en consultas) | Diagnóstico y trazabilidad de queries | Rotación continua (colección 1 MB) | Colección nativa MongoDB |

### Evidencias de querys y comandos
![](../recursos/act4_01.png)
## Preguntas

1. **¿Por qué CAT-02 y CAT-05 contienen datos personales aunque su propósito sea la auditoría?**
   Porque CAT-02 almacena los valores anteriores y posteriores (`JSONB`) de las filas modificadas en `clientes` (incluyendo nombre, correo y RFC), mientras que CAT-05 guarda las consultas completas ejecutadas en MongoDB, las cuales contienen datos personales en sus cláusulas de filtro o inserción.

2. **¿Qué pasa si CAT-01 y CAT-04 tienen propietarios distintos y el RFC de un cliente difiere entre ambos motores?**
   Se genera una inconsistencia de datos maestros (*split-brain* de negocio): no existiría una "única fuente de verdad" ni autoridad clara para decidir cuál RFC es el correcto para facturar, bloqueando la conciliación entre sistemas.

3. **¿Qué información del catálogo cambia con más frecuencia y quién debe actualizarla?**
   El volumen estimado de registros, tamaños, nuevas tablas/colecciones y controles aplicados tras cambios estructurales; debe actualizarla el **DBA** (custodio) cada vez que se ejecute un cambio aprobado en producción.