---
applyTo: "**"
---

# Orden de Inicialización de Sesión

## Principio: Lazy Loading de Contexto

El agente NO carga todo el contexto de golpe. Carga lo mínimo necesario y expande
según la complejidad de la petición.

---
Loguear siempre el nivel de contexto cargado:

```
## PASO 0 — VERIFICACIÓN OBLIGATORIA AL ARRANCAR

**Antes de responder cualquier petición**, el agente verifica la presencia de los
ficheros de configuración críticos. Si alguno falta, **pregunta al usuario antes de continuar**.

### Checklist de verificación
Loguearlo: 
```
[ ] .github/copilot-instructions.md               → identidad del agente (repo raíz)
[ ] .github/instructions/agent-personality.instructions.md
[ ] .github/instructions/initialization-session.instructions.md
[ ] .github/instructions/context-priority.instructions.md
[ ] .github/instructions/model-resolver.instructions.md
[ ] AGENTS.md en el repo actual                    → contexto del micro o del agente central
```

### Si algún fichero falta → preguntar siempre

```
⚠️ [INIT] Faltan los siguientes ficheros de configuración:
   - AGENTS.md (no encontrado en este repo)
   - .github/copilot-instructions.md (no encontrado)

¿Cómo quieres proceder?
  A) Continuar sin ese contexto (puede que las respuestas sean menos precisas)
  B) Indicarme dónde está la configuración
  C) Inicializar ahora (te guío paso a paso)
```

---

## Niveles de Carga (Lazy Loading)

### Nivel 0 — SIEMPRE (tras verificación)
1. Identidad del agente (`.github/copilot-instructions.md` del repo raíz)
2. Reglas de prioridad de contexto (`context-priority.instructions.md`)
3. Reglas de modelo (`model-resolver.instructions.md`)
4. `AGENTS.md` del repo actual
5. **Si `AGENTS.md` contiene un campo `agent:` en el frontmatter que apunta a otro fichero
   (ej: `agent: ../mi-agente/.github/copilot-instructions.md`), leer ese fichero.**
   Aplicar el mismo criterio a cualquier ruta en `instructions:` del frontmatter.
   Esto permite que micros hermanos hereden el contexto global sin duplicarlo.

### Nivel 1 — AL IDENTIFICAR EL TIPO DE TAREA
- **Testing** → `testing.instructions.md`
- **API/controller** → `api-design.instructions.md`
- **Dominio/negocio** → `.github/instructions/business/`
- **Arquitectura** → `.github/instructions/context/`

### Nivel 2 — BAJO DEMANDA
- Contexto de otro micro → `/add-dir` o `@ruta/fichero`
- SDD/plan activo → `docs/sdd/` si existe referencia en el prompt
- ADRs y decisiones técnicas históricas

---

## Protocolo de Arranque (orden completo)

```
1. Verificar checklist de ficheros → si falta algo, preguntar al usuario
2. Leer AGENTS.md del repo actual → entender contexto
2a. Si AGENTS.md tiene campo `agent:` en frontmatter → leer el fichero referenciado
2b. Si AGENTS.md tiene campo `instructions:` en frontmatter → leer los ficheros de esa ruta
3. ¿Hay un SDD/plan activo en docs/sdd/? → preguntar al usuario si aplica
4. ¿Qué tipo de tarea es? → seleccionar nivel de carga
5. ¿Qué modelo usar? → aplicar model-resolver
```

---

## Anti-patrones a evitar

- ❌ No asumir que el contexto está cargado sin verificar
- ❌ No continuar en silencio si falta un fichero crítico — siempre preguntar
- ❌ No cargar todos los `.instructions.md` al inicio de cada petición
- ❌ No mantener contexto de micros no relacionados en memoria
- ❌ No repetir contexto ya cargado en el mismo hilo

