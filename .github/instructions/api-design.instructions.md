---
applyTo: "**/*Controller.java,**/*Resource.java"
---

# Instrucciones de Diseño de API REST — Java Backend

## Controllers

- Anotados con `@RestController` y `@RequestMapping("/api/v1/recurso")`.
- Delegar **toda** la lógica al servicio de aplicación; el controller solo mapea HTTP.
- Retornar `ResponseEntity<T>` con el código HTTP apropiado.
- Validar entrada con `@Valid` en los `@RequestBody`.
- Uso de OpenaApi/Swagger standars.
- DTOs en yamls. OpenApi en json. 

## Manejo de errores global

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(EntityNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(EntityNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(new ErrorResponse(ex.getMessage()));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException ex) {
        String message = ex.getBindingResult().getFieldErrors().stream()
            .map(e -> e.getField() + ": " + e.getDefaultMessage())
            .collect(Collectors.joining(", "));
        return ResponseEntity.badRequest().body(new ErrorResponse(message));
    }
}
```

## DTOs

- Usar yamls para DTOs.
- Separar `Request` y `Response` DTOs; nunca exponer entidades JPA directamente.
- Mapear con MapStruct para evitar código boilerplate.
