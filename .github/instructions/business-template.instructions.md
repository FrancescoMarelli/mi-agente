---
applyTo: "**"
---

# [nombre-micro] — Reglas de Negocio y Dominio

> Copia este fichero en `.github/instructions/business/domain.instructions.md`
> dentro del microservicio y rellena cada sección. Elimina los comentarios HTML.

---

## Lenguaje Ubicuo (Ubiquitous Language)

<!-- Lista los términos del dominio con su definición exacta. El agente usará estos
     nombres en código, tests, logs y commits. No inventar sinónimos. -->

| Término | Definición |
|---------|-----------|
| `[Entidad]` | Descripción de qué es y qué representa en el negocio |
| `[ConceptoA]` | Descripción |
| `[EstadoX]` | Descripción del estado y sus transiciones permitidas |

---

## Entidades y Value Objects

<!-- Describe las entidades principales y sus invariantes de negocio obligatorias -->

### `[Entidad]`
- **Campos obligatorios:** `campo1`, `campo2`
- **Invariantes:**
  - `campo1` no puede ser null ni vacío
  - `campo2` debe ser > 0
- **Estados posibles:** `[ESTADO_A]`, `[ESTADO_B]`, `[ESTADO_C]`
- **Transiciones válidas:** `ESTADO_A → ESTADO_B`, `ESTADO_B → ESTADO_C`

---

## Reglas de Negocio

<!-- Reglas que el agente debe aplicar al generar o revisar código de este micro -->

1. [Regla concreta, ej: "Un pedido no puede confirmarse si el stock es 0"]
2. [Regla concreta]
3. [Regla concreta]

---

## Flujos Principales

<!-- Describe brevemente los flujos de negocio más importantes -->

### Flujo: [Nombre del flujo, ej: "Crear Pedido"]
1. [Paso 1]
2. [Paso 2 — con condición si aplica]
3. [Paso 3 — resultado]

---

## Excepciones de Dominio

<!-- Lista las excepciones propias del dominio que deben existir en `domain/exception/` -->

| Excepción | Cuándo lanzarla |
|-----------|----------------|
| `[Entidad]NotFoundException` | Cuando no se encuentra la entidad por ID |
| `[Entidad]AlreadyExistsException` | Cuando se intenta crear una entidad duplicada |
| `Invalid[Regla]Exception` | Cuando se viola la regla de negocio [Regla] |

---

## Validaciones de Entrada

<!-- Validaciones de Bean Validation que deben aplicarse en los DTOs de request -->

| Campo | Validación |
|-------|-----------|
| `campo1` | `@NotBlank`, longitud máx 255 |
| `campo2` | `@NotNull`, `@Positive` |
| `campo3` | `@Email` |
