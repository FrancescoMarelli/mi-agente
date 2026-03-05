---
name: agent-onboarding
description:  Verifica y configura el agente en un micro nuevo que apunta al agente "Padre" , estructura de contexto y skills
---

# Skill: agent-onboarding

Verifica y configura el agente en un microservicio nuevo. Comprueba que el micro
apunta correctamente al agente padre (`mi-agente`), que la estructura de contexto
existe y que las skills están disponibles. Si falta algo, lo crea con confirmación.

## Inputs requeridos

| Input | Tipo | Obligatorio | Descripción |
|-------|------|-------------|-------------|
| `micro_name` | string | ✅ | Nombre del microservicio (ej: `micro-orders`) |
| `domain_description` | string | ✅ | Frase que describe el bounded context / negocio del micro |
| `agent_dir` | string | ❌ | Ruta al agente padre. Default: `../mi-agente` |
| `dependencies` | string | ❌ | Otros micros de los que depende. Formato: `nombre:motivo` |

## Pasos (con confirmación)

1. **collect_inputs** — Valida inputs; si falta alguno, pregunta al usuario
2. **verify_agent_dir** — Comprueba que `${agent_dir}` contiene `.github/copilot-instructions.md`
3. **verify_agents_md** — Verifica o crea `AGENTS.md` con frontmatter apuntando al agente padre (usando `micro-agents-template.md` como base)
4. **verify_instructions_structure** — Verifica o crea `.github/instructions/business/domain.instructions.md` y `.github/instructions/context/architecture.instructions.md` copiando los templates del agente padre
5. **report** — Muestra resumen con estado de cada elemento (`✅/❌`)

## Ficheros verificados / generados

```
# Verificados
${agent_dir}/.github/copilot-instructions.md
AGENTS.md

# Creados si no existen (desde templates en ${agent_dir}/.github/instructions/)
AGENTS.md                                                   ← desde micro-agents-template.md
.github/instructions/business/domain.instructions.md       ← desde business-template.instructions.md
.github/instructions/context/architecture.instructions.md  ← desde context-template.instructions.md
```

## Templates utilizados

| Template (en agente padre) | Destino en el micro |
|---------------------------|-------------------|
| `micro-agents-template.md` | `AGENTS.md` |
| `business-template.instructions.md` | `.github/instructions/business/domain.instructions.md` |
| `context-template.instructions.md` | `.github/instructions/context/architecture.instructions.md` |

Los ficheros generados contienen placeholders `[nombre-micro]`, `[Entidad]`, etc.
El agente avisa al usuario qué placeholders debe rellenar tras el onboarding.

## TODOs post-onboarding

- Sustituir placeholders en `AGENTS.md` (nombre, bounded context, dependencias)
- Rellenar `domain.instructions.md` con lenguaje ubicuo, reglas de negocio y flujos
- Rellenar `architecture.instructions.md` con stack, ADRs y contratos de API
