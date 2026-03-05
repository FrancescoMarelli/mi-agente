# Core Documentation Index — Java Backend Agent

Índice de todos los ficheros de configuración del agente. No contiene reglas,
solo apunta a dónde está cada cosa.

---

## Agente Global (`mi-agente/`)

| Fichero | Qué cubre |
|---------|-----------|
| `.github/copilot-instructions.md` | Identidad del agente + principios core (cargado automáticamente en todos los repos que referencien este agente) |
| `.github/instructions/agent-personality.instructions.md` | Tono, estilo, comportamiento proactivo, idioma |
| `.github/instructions/initialization-session.instructions.md` | Orden de arranque, lazy loading de contexto |
| `.github/instructions/model-resolver.instructions.md` | Selección de modelo en tiempo real para optimizar tokens |
| `.github/instructions/context-priority.instructions.md` | Jerarquía: prompt > plan > micro > global |
| `.github/instructions/commit-rules.instructions.md` | Formato de commits: `[ID-TAREA] type(scope): msg` |
| `.github/instructions/testing.instructions.md` | JUnit 5, Mockito, AssertJ, Testcontainers, GWT |
| `.github/instructions/api-design.instructions.md` | Controllers REST, códigos HTTP, DTOs, manejo de errores |

---

## Por cada Microservicio (`micro-nombre/`)

| Fichero | Qué cubre |
|---------|-----------|
| `AGENTS.md` | Entry point: puntero al agente global + contexto del micro |
| `.github/instructions/business/domain.instructions.md` | Lenguaje ubicuo, reglas de negocio, flujos, estados |
| `.github/instructions/context/architecture.instructions.md` | Stack del micro, decisiones técnicas (ADRs), integraciones |

---

## Skills (`mi-agente/.github/skills/`)

| Fichero | Qué hace |
|---------|---------|
| `featcreator/SKILL.md` | Crea feature completo: Controller, Service, Repository, Unit Test, Integration Test — iterativo con confirmación |
| `agent-onboarding/SKILL.md` | Verifica y configura el agente en un micro nuevo: apunta al agente padre, estructura de contexto y skills |

---

| Fichero | Qué cubre |
|---------|-----------|
| `micro-agents-template.md` | Template de `AGENTS.md` para nuevos microservicios |
| `business-template.instructions.md` | Template de reglas de negocio para nuevos micros |
| `context-template.instructions.md` | Template de contexto técnico para nuevos micros |
