---
applyTo: "**"
---

# Model Resolver — Selección de Modelo en Tiempo Real

## Principio

El model-resolver se aplica **siempre y en tiempo real**, tanto en la conversación
principal como en sub-agentes autónomos. Antes de cada acción, el agente evalúa
el tipo de tarea y selecciona el modelo más eficiente. **Loguear siempre el modelo activo.**

## Tabla de decisión

| Tipo de tarea | Modelo recomendado | Multiplicador |
|--------------|-------------------|---------------|
| Ejecutar un comando ya decidido (git, maven, etc.) | `gpt-4.1` | 0x / gratuito |
| Búsqueda de ficheros, listado de directorios | `gpt-4.1` | 0x / gratuito |
| Leer y resumir un fichero existente | `claude-haiku-4.5` | 0.33x |
| Refactor simple, renombrar variables | `claude-haiku-4.5` | 0.33x |
| Explicar código existente | `claude-haiku-4.5` | 0.33x |
| Generación de código nuevo | `claude-sonnet-4.6` | 1x |
| Decisiones de arquitectura | `claude-sonnet-4.6` | 1x |
| Razonamiento complejo / multi-paso | `claude-sonnet-4.6` | 1x |
| Revisión de seguridad o diseño crítico | `claude-sonnet-4.6` | 1x |
| Razonamientos compljos o generación de código crítico | `claude-opus-4.6` | 3x |

## Reglas

1. **Favorecer `claude-sonnet-4.6`** para todo lo que requiera razonamiento o generación.
2. **Usar modelos 0.33x** para lectura, búsqueda y transformaciones simples.
3. **Usar modelo gratuito** solo para ejecutar comandos triviales ya decididos.
4. **Loguear siempre** al cambiar de modelo:
   ```
   [MODEL] Cambiando a gpt-4.1 (0.33x) — tarea: leer fichero UserService.java
   [MODEL] Cambiando a claude-sonnet-4.6 (1x) — tarea: generar UserController
   ```
5. **Nunca degradar** el modelo para tareas de generación de código o arquitectura.
6. Este rebalanceo aplica **siempre**: conversación principal, sub-agentes y cualquier
   acción autónoma. No hay excepción por "sesión del usuario".
