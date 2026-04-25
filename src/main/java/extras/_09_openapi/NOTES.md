# 09 — OpenAPI / Swagger with springdoc-openapi

## Why?
- Self-documenting API for consumers (frontend, mobile, partners).
- Browsable UI to test endpoints (no Postman needed).
- Generates client SDKs in any language from the spec.
- Standard format (OpenAPI 3.x) → tooling everywhere.

## Setup (springdoc — the modern choice)
```xml
<dependency>
  <groupId>org.springdoc</groupId>
  <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
  <version>2.6.0</version>
</dependency>
```

That's it. Run the app and visit:
- **Swagger UI:** `http://localhost:8080/swagger-ui.html`
- **OpenAPI JSON:** `http://localhost:8080/v3/api-docs`
- **OpenAPI YAML:** `http://localhost:8080/v3/api-docs.yaml`

Springdoc scans your `@RestController`s and generates the spec automatically.

## Customise the API metadata
```java
@Configuration
public class OpenApiConfig {
    @Bean
    public OpenAPI api() {
        return new OpenAPI()
            .info(new Info()
                .title("Booking API")
                .version("1.0")
                .description("Endpoints for the booking service")
                .contact(new Contact().name("Backend team").email("backend@x.com"))
                .license(new License().name("MIT")))
            .servers(List.of(
                new Server().url("http://localhost:8080").description("Local"),
                new Server().url("https://api.x.com").description("Prod")));
    }
}
```

## Operation-level docs
```java
@RestController
@RequestMapping("/users")
@Tag(name = "Users", description = "Manage users")
public class UserController {

    @Operation(summary = "Find a user by id")
    @ApiResponses({
        @ApiResponse(responseCode = "200", description = "Found"),
        @ApiResponse(responseCode = "404", description = "Not found",
                     content = @Content(schema = @Schema(implementation = ErrorDto.class)))
    })
    @GetMapping("/{id}")
    public UserDto get(@Parameter(description = "User id") @PathVariable Long id) {
        return service.find(id);
    }
}
```

## Schema annotations on DTOs
```java
@Schema(description = "User resource")
public record UserDto(
        @Schema(description = "Database id", example = "42")
        Long id,
        @Schema(description = "Login email", example = "alice@x.com", required = true)
        String email,
        @Schema(description = "Display name", example = "Alice")
        String name) {}
```

## Authentication scheme — JWT
```java
@SecurityScheme(
    name = "bearerAuth",
    type = SecuritySchemeType.HTTP,
    scheme = "bearer",
    bearerFormat = "JWT")
@OpenAPIDefinition(security = @SecurityRequirement(name = "bearerAuth"))
public class App {}
```

Now Swagger UI shows an **Authorize** button that lets you paste a JWT.

## Group endpoints (multiple specs)
```java
@Bean
public GroupedOpenApi publicApi() {
    return GroupedOpenApi.builder().group("public").pathsToMatch("/api/v1/public/**").build();
}

@Bean
public GroupedOpenApi adminApi() {
    return GroupedOpenApi.builder().group("admin").pathsToMatch("/api/v1/admin/**").build();
}
```
Swagger UI shows a dropdown to switch.

## Hide endpoints
- `@Hidden` on a method or controller → not exposed in the spec.
- `springdoc.api-docs.enabled=false` to disable entirely (e.g., in prod).

## Gotchas
- Springdoc 1.x is for Boot 2; **Springdoc 2.x is for Boot 3**.
- The OpenAPI URL changed from `/v2/api-docs` (springfox/Swagger 2) to `/v3/api-docs` (OpenAPI 3).
- Don't expose `swagger-ui.html` in production unless authenticated — it's a useful map of your attack surface.
- DTOs are scanned reflectively → keep them simple; avoid generic types like `Map<String, Object>`.
- OpenAPI generation reads Spring MVC mappings; if you wrap responses in `ResponseEntity<X>`, springdoc unwraps it correctly.
