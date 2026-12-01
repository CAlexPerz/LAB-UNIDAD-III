# Actividad 1 — Calidad de datos desde la operación

## Registro de hallazgos

| Hallazgo # | Problema | Registros | Regla de calidad | ¿Quién decide la corrección? | Acción propuesta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| C1 | Posible duplicado | `1, 6, 8` (`ana.lopez@example.test`) y `7, 9` (`sin-correo`) | Unicidad del correo | Gerencia Comercial (Propietario) | Validar con clientes y fusionar o depurar registros duplicados. |
| C2 | RFC incompleto o ausente | `6, 8` (`LOAA850315AB`) y `7, 9` (`NULL`) | Formato del RFC (`^[A-ZÑ&]{3,4}[0-9]{6}[A-Z0-9]{3}$`) | Gerencia Comercial / Facturación | Solicitar constancia fiscal al cliente para capturar el RFC válido a 13 caracteres. |
| C3 | Correo con formato no válido | `7, 9` (`sin-correo`) | Formato válido de correo electrónico | Gerencia Comercial (Propietario) | Contactar vía telefónica para actualizar correo válido o permitir `NULL` si no tiene. |
| C4 | Edad fuera de rango | `7, 9` (`-3`) | Dominio de edad (`18 <= edad <= 120`) | Gerencia Comercial (Propietario) | Verificar fecha de nacimiento real del cliente y corregir el valor. |

### Evidencias de querys y comandos
![](../recursos/comprobacion_entorno.png)
![](../recursos/act1_01.png)
![](../recursos/act1_02.png)

## Preguntas

1. **¿Por qué el DBA no debe corregir por su cuenta el RFC del registro 7?**
   Porque el DBA es el **custodio** técnico de la base de datos, no el **propietario** del dato. No tiene contexto de negocio ni autoridad legal para determinar cuál es el RFC real de un cliente; modificarlo unilateralmente altera la integridad del negocio y compromete la responsabilidad ante auditoría.

2. **¿Qué restricción (`CHECK`, `UNIQUE`) habría evitado cada hallazgo? ¿Quién debería aprobar agregarla?**
   * **C1 (Duplicados):** Índice `UNIQUE (lower(correo))`.
   * **C2 (RFC inválido):** `CHECK (rfc ~ '^[A-ZÑ&]{3,4}[0-9]{6}[A-Z0-9]{3}$')`.
   * **C3 (Correo inválido):** `CHECK (correo ~ '^[^@\s]+@[^@\s]+\.[^@\s]+$')`.
   * **C4 (Edad fuera de rango):** `CHECK (edad BETWEEN 18 AND 120)`.
   * **Aprobación:** Debe aprobarlas la **Gerencia Comercial** (propietario del dato) junto con el **Comité de cambios**, ya que impactan las reglas de captura de las aplicaciones.

3. **Si el DBA corrige un dato, ¿qué mecanismo del LAB-01 (Parte B) dejará evidencia del cambio?**
   El disparador de auditoría (`trg_auditoria_clientes`) registrado en la tabla `auditoria.cambios_clientes` (almacenando `valores_antes`, `valores_despues`, usuario y hora), complementado por el registro de sentencias DML en la bitácora del servidor (`log_statement = 'mod'`).
