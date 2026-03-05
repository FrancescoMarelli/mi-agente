---
name: featcreator
description:  Crea feature completo desde Controller, Service, Repository, Unit Test, Integration Test — iterativo con confirmación
---

# Skill: featcreator

Crea un feature completo de forma iterativa con confirmación en cada paso:
endpoint REST, service, JPA query (si aplica), unit tests e integration tests. 
APIFIRST, antes la api, los dtos, luego  el servicio.

## Inputs requeridos

| Input | Tipo | Obligatorio | Descripción |
|-------|------|-------------|-------------|
| `endpoint_name` | string | ✅ | Nombre del endpoint / caso de uso (ej: `CreateOrder`) |
| `http_method` | enum | ✅ | `GET`, `POST`, `PUT`, `PATCH`, `DELETE` |
| `url` | string | ✅ | URL relativa al base path del micro (ej: `/orders/{id}`) |
| `request_params` | string | ❌ | Path vars, query params, request body con nombre, tipo y obligatoriedad |
| `response` | string | ✅ | Campos, tipo Java y código HTTP de éxito |
| `domain_entity` | string | ✅ | Entidad de dominio (ej: `Order`) |
| `entity_fields` | string | ✅ | Campos `nombre:TipoJava` (ej: `id:Long, status:OrderStatus`) |
| `db_dependencies` | string | ❌ | Query JPA custom o joins necesarios |
| `mutability` | boolean | ✅ | `true` si la operación muta estado en base de datos |

## Pasos (con confirmación)

1. **collect_inputs** — Valida inputs; si falta alguno, pregunta al usuario
2. **generate_controller** — Controller + DTOs (Request / Response)
3. **generate_service** — Service / UseCase (`@Transactional` si `mutability=true`)
4. **generate_repository** — Port en `domain/` + implementación JPA en `infrastructure/` _(skip si no hay `db_dependencies` y `mutability=false`)_
5. **generate_unit_tests** — Tests unitarios con patrón GWT
6. **generate_integration_tests** — Tests de integración con Testcontainers
7. **commit** — Propone mensaje de commit según `commit-rules.instructions.md`

## Ficheros generados

```
api/{Entity}Controller.java
application/dto/{Name}Request.java
application/dto/{Name}Response.java
application/{Name}Service.java
domain/repository/{Entity}Repository.java
infrastructure/repository/Jpa{Entity}Repository.java
test/unit/{Name}ServiceTest.java
test/integration/{Name}IntegrationTest.java
```
