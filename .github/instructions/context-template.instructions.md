---
applyTo: "**"
---

# [nombre-micro] — Contexto Técnico y Arquitectura

> Copia este fichero en `.github/instructions/context/architecture.instructions.md`
> dentro del microservicio y rellena cada sección. Elimina los comentarios HTML.

---

## Stack Técnico del Micro

<!-- Solo documenta lo que difiere del stack global o añade dependencias específicas -->

| Componente | Tecnología / Versión | Notas |
|-----------|---------------------|-------|
| Base de datos | PostgreSQL 15 | Schema: `[nombre_schema]` |
| Cache | Caffeine + Resilience4j | TTL: `[X]` minutos |
| Mensajería | — | [Kafka / RabbitMQ / ninguna] |
| Dependencias extra | `[lib:versión]` | [motivo] |

---

## Estructura de Paquetes

```
src/main/java/com/[org]/[micro]/
├── domain/
│   ├── model/          # Entidades y Value Objects
│   ├── repository/     # Interfaces (ports)
│   └── exception/      # Excepciones de dominio
├── application/
│   ├── dto/            # DTOs generados desde OpenAPI YAML
│   └── [UseCase]Service.java
├── infrastructure/
│   ├── persistence/    # Implementaciones JPA (adapters)
│   └── config/         # Beans de Spring, configuración técnica
└── api/
    ├── [Entity]Controller.java
    ├── [Entity]V1Api.java   # Interfaz generada por openapi-generator
    └── GlobalExceptionHandler.java
```

---

## Decisiones de Arquitectura (ADRs)

<!-- Documenta decisiones técnicas tomadas y su justificación.
     Una entrada por decisión relevante. -->

### ADR-001: [Título de la decisión]
- **Fecha:** YYYY-MM-DD
- **Estado:** Aceptada / Supersedida / En revisión
- **Contexto:** [Por qué surgió esta decisión]
- **Decisión:** [Qué se decidió]
- **Consecuencias:** [Trade-offs asumidos]

---

## Contratos de API

<!-- Describe los contratos que expone este micro y los que consume -->

### Expone
| Endpoint | Método | Descripción |
|---------|--------|-------------|
| `/api/v1/[recurso]` | `POST` | [descripción] |
| `/api/v1/[recurso]/{id}` | `GET` | [descripción] |

### Consume
| Micro / Servicio | Endpoint | Para qué |
|-----------------|---------|---------|
| `[micro-x]` | `GET /api/v1/[recurso]` | [motivo] |

---

## Configuración de Entorno

<!-- Variables de entorno necesarias — nunca valores reales aquí -->

```properties
# Base de datos
SPRING_DATASOURCE_URL=jdbc:postgresql://[host]:[puerto]/[db]
SPRING_DATASOURCE_USERNAME=[var]
SPRING_DATASOURCE_PASSWORD=[var]

# [Otras variables específicas del micro]
[NOMBRE_VAR]=[descripción del valor esperado]
```

---

## Integraciones Externas

<!-- Servicios externos (no micros del sistema) con los que se integra -->

| Servicio | Tipo | Notas |
|---------|------|-------|
| [Nombre] | REST / Evento / gRPC | [detalles relevantes para el agente] |

---

## Convenciones específicas del micro

<!-- Solo añadir si difieren del estándar global del agente central -->

- [Convención específica, ej: "Los IDs son UUID, no Long"]
- [Convención específica]
