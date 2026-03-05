---
applyTo: "**/*Test.java,**/*Tests.java,**/test/**"
---

# Instrucciones de Testing — Java Backend

## Reglas para tests

- Usa JUnit 5 (`@Test`, `@BeforeEach`, `@AfterEach`, `@ExtendWith`).
- Mockea dependencias externas con Mockito (`@Mock`, `@InjectMocks`, `@MockBean`).
- Usa AssertJ para aserciones expresivas: `assertThat(...).isEqualTo(...)`.
- Cada test cubre **un único comportamiento**; evita tests que validen múltiples cosas.
- Usa `@DisplayName` para describir el escenario en lenguaje natural.

## Testcontainers para integración

```java
@Testcontainers
@SpringBootTest
class UserRepositoryIntegrationTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15");

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }
}
```

## Patrón GWT (Given / When / Then)

```java
@Test
@DisplayName("Debe lanzar excepción cuando el usuario no existe")
void givenNonExistentUserWhenFindByIdThenThrowsNotFoundException() {
    // Given
    when(userRepository.findById(99L)).thenReturn(Optional.empty());

    // When / Then
    assertThatThrownBy(() -> userService.findById(99L))
        .isInstanceOf(UserNotFoundException.class)
        .hasMessageContaining("99");
}
```

## Nombrado de tests — camelCase con prefijo GWT

Formato: `given{Escenario}When{Accion}Then{Resultado}()`

Ejemplos:
- `givenExistingUserWhenFindByIdThenReturnsUser()`
- `givenNonExistentUserWhenFindByIdThenThrowsNotFoundException()`
- `givenValidOrderWhenCreateOrderThenPersistsAndReturns201()`

No usar guiones bajos (`_`) en nombres de métodos de test.
