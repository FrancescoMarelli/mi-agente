---
agent: .github/copilot-instructions.md
instructions: .github/instructions/
index: .github/instructions/core-documentation-index.md
---

# mi-agente

Repositorio central del agente Java backend. Aquí se definen y versionan los
estándares globales que aplican a todos los microservicios del proyecto.

**Agente:** `.github/copilot-instructions.md`
**Índice completo:** `.github/instructions/core-documentation-index.md`

---

## Flujo de trabajo con Copilot CLI

### Desde un microservicio (escenario habitual)

```bash
cd micro-orders/
copilot
```

El CLI lee `AGENTS.md` del micro automáticamente. El agente carga la configuración
global de `mi-agente` vía el campo `agent:` del frontmatter — sin pasos extra.
El contexto queda aislado: solo este proyecto, sin contaminar otros repos del equipo.

### Desde mi-agente (trabajo multi-micro)

```bash
cd mi-agente/
copilot
```

El CLI carga el contexto global. Para trabajar con un micro concreto, añádelo bajo demanda:

```
/add-dir ../micro-orders
```

Para trabajar con varios a la vez:

```
/add-dir ../micro-orders
/add-dir ../micro-users
```

O referenciar un fichero puntual sin añadir el directorio completo:

```
@../micro-orders/AGENTS.md
```

### Garantías de aislamiento

- La config de este proyecto **no se carga globalmente** en el resto del ordenador.
- Los micros no se cargan entre sí sin pedirlo explícitamente.
- Usar `$HOME/.copilot/copilot-instructions.md` está **descartado** intencionadamente.

