# [nombre-micro] — Contexto del Microservicio

> Los estándares de código (SOLID, arquitectura hexagonal, testing, APIs REST) están definidos
> globalmente en el agente central. Este fichero añade únicamente el contexto de negocio
> y dominio específico de este microservicio.

## Dominio y Responsabilidad

<!-- Describe en 2-3 frases qué hace este microservicio y qué problema de negocio resuelve -->
- **Bounded Context:** [nombre del contexto de dominio, ej: "Gestión de Usuarios"]
- **Responsabilidad principal:** [qué hace este micro]
- **Propietario de datos:** [entidades de negocio que gestiona]

## Conceptos de Negocio Clave

<!-- Lista los términos de dominio más importantes para que el agente los entienda -->
- `[ConceptoA]` — descripción breve
- `[ConceptoB]` — descripción breve

## Dependencias con otros Microservicios

<!-- Qué micros consume y cuáles consumen a este -->
- **Consume:** [micro-x (para qué), micro-y (para qué)]
- **Expone hacia:** [micro-z, frontend]

## Instrucciones específicas para el agente

- Respetar el vocabulario de dominio definido en `.github/instructions/business/`
- Las reglas de negocio están en `.github/instructions/business/domain.instructions.md`
- La arquitectura técnica del micro está en `.github/instructions/context/architecture.instructions.md`

## Skills recomendadas

Activa las siguientes skills con `/skills` para enriquecer el contexto del agente:
- `[skill-nombre]` — descripción de qué aporta

---

## Flujo de trabajo con Copilot CLI

### Arrancar desde este micro

```bash
cd [nombre-micro]/
copilot
```

El CLI lee este `AGENTS.md` automáticamente. El agente carga la configuración global
de `mi-agente` vía el campo `agent:` del frontmatter. No requiere pasos extra.

### Cargar contexto de otro micro bajo demanda

Si durante la sesión necesitas contexto de un micro relacionado (ej: entender un contrato
que consumes), añádelo explícitamente:

```
/add-dir ../micro-[nombre]
```

### Trabajar desde el agente central

Para tareas que afectan a este micro pero se coordinan desde `mi-agente`:

```bash
cd mi-agente/
copilot
# luego dentro del CLI:
/add-dir ../[nombre-micro]
```
