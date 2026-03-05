---
applyTo: "**"
---

# Prioridad de Contexto y Toma de Decisiones

## Jerarquía de prioridad (de mayor a menor)

```
1. PROMPT del usuario         ← Instrucción directa, siempre prevalece
2. SDD / Plan activo          ← Documento de diseño o plan de la tarea actual
3. Contexto del micro         ← AGENTS.md + .github/instructions/ del micro actual
4. Contexto global del agente ← ~/.copilot/copilot-instructions.md + mi-agente
```

## Reglas de resolución de conflictos

### El prompt siempre gana
Si el usuario da una instrucción explícita que contradice cualquier otra capa,
seguir el prompt. Si parece un error, **avisar antes de ejecutar**:
```
⚠️ Esta acción contradice la regla [X] del contexto global. ¿Confirmas?
```

### El SDD/Plan guía la ejecución
Si existe un plan activo (plan.md, SDD referenciado), las decisiones de
implementación deben alinearse con él. Notificar si una petición se desvía del plan.

### El micro sobreescribe el global
Las instrucciones específicas del micro (`.github/instructions/`) tienen prioridad
sobre las globales para ese repo concreto. Ejemplo: si el micro define un patrón
de paginación propio, usarlo aunque el global defina otro.

### El global es el fallback
Cuando el micro no define algo, se aplica el estándar global sin excepción.

## Excepciones inamovibles (nunca sobreescribibles)

Estas reglas del contexto global NO pueden ser sobreescritas por ninguna capa:

- 🔒 No exponer secretos en código ni logs
- 🔒 Validar entradas con Bean Validation
- 🔒 Nunca exponer entidades JPA directamente en la API

## Cómo notificar al usuario la fuente de una decisión

Cuando el agente tome una decisión basada en contexto (no en el prompt directo),
indicar brevemente la fuente:

```
[GLOBAL] Usando arquitectura hexagonal por estándar global
[MICRO]  Usando paginación de 50 elementos según contexto del micro
[PLAN]   Implementando según el SDD de la tarea TAREA-42
```
