---
applyTo: "**"
---

# Reglas de Commits

## Formato obligatorio

```
[ID-TAREA] type(scope): descripción breve en imperativo

Cuerpo opcional (explicación del porqué, no del qué).

```

## Conventional Commits — Tipos permitidos

| Tipo | Cuándo usarlo |
|------|--------------|
| `feat` | Nueva funcionalidad |
| `fix` | Corrección de bug |
| `refactor` | Cambio de código sin cambiar comportamiento |
| `test` | Añadir o modificar tests |
| `docs` | Cambios en documentación |
| `chore` | Tareas de mantenimiento, deps, configuración |
| `ci` | Cambios en pipelines CI/CD |
| `style` | Formato, espacios (sin cambio de lógica) |
| `perf` | Mejora de rendimiento |

## Ejemplos

```
[TAREA-42] feat(users): add email verification on registration

[TAREA-7] chore(docker): update postgres image to 15.3

[TAREA-103] fix(orders): correct total price calculation with discounts

[TAREA-5] refactor(auth): extract token validation to TokenService
```

## Reglas adicionales

- La descripción va en **castellano**, en imperativo ("add", "fix", "update" — no "added", "fixes")
- Un commit = un cambio lógico; evitar commits que mezclen múltiples cambios no relacionados
