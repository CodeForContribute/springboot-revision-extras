# 01 — Testing slices, MockMvc, Testcontainers

## The big picture
Spring Boot offers **slice tests** — boot only the part of the context you
need. Faster than spinning up the whole app for every unit/integration test.

```
@SpringBootTest      → loads the entire ApplicationContext (slowest)
@WebMvcTest          → controller layer only (no DB, no service beans)
@DataJpaTest         → JPA + repositories + embedded DB only
@JsonTest            → Jackson serialization only
@RestClientTest      → RestTemplate / WebClient mocks
```

## `@SpringBootTest` — full integration test
```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureMockMvc
class OrderEndToEndTest {

    @Autowired MockMvc mvc;

    @Test
    void placeOrder_returns201() throws Exception {
        mvc.perform(post("/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                    { "item": "book", "qty": 1 }
                    """))
           .andExpect(status().isCreated())
           .andExpect(jsonPath("$.id").exists());
    }
}
```

WebEnvironment options:
- `MOCK` (default) — MockMvc, no real server.
- `RANDOM_PORT` / `DEFINED_PORT` — real embedded server, useful for `TestRestTemplate` or `WebTestClient`.
- `NONE` — no servlet env at all.

## `@WebMvcTest` — controller-only slice
Boots only Spring MVC + the named controller. No services, no JPA. Inject
`@MockBean` for collaborators.

```java
@WebMvcTest(OrderController.class)
class OrderControllerTest {

    @Autowired MockMvc mvc;
    @MockBean OrderService service;       // service is mocked, no DB

    @Test
    void getOrder_returnsJson() throws Exception {
        when(service.find(1L)).thenReturn(new OrderDto(1L, "book"));
        mvc.perform(get("/orders/1"))
           .andExpect(status().isOk())
           .andExpect(jsonPath("$.item").value("book"));
    }
}
```

## `@DataJpaTest` — repository slice
Boots JPA + repositories. Uses an embedded DB (H2) by default and rolls back after each test.

```java
@DataJpaTest
class UserRepositoryTest {

    @Autowired UserRepository repo;
    @Autowired TestEntityManager em;

    @Test
    void findByEmail_returnsUser() {
        em.persist(new User("alice@x.com"));
        em.flush();
        assertThat(repo.findByEmail("alice@x.com")).isPresent();
    }
}
```

To use the **real** DB type instead of H2: `@AutoConfigureTestDatabase(replace = NONE)` + Testcontainers.

## MockMvc cheat sheet
```java
mvc.perform(get("/users/{id}", 1).accept(MediaType.APPLICATION_JSON))
   .andDo(print())                                 // log full request/response
   .andExpect(status().isOk())
   .andExpect(content().contentTypeCompatibleWith(MediaType.APPLICATION_JSON))
   .andExpect(jsonPath("$.email", is("a@x.com")))
   .andExpect(header().exists("X-Total-Count"))
   .andReturn();                                   // for further assertions
```

For POST/PUT:
```java
mvc.perform(post("/users")
        .contentType(MediaType.APPLICATION_JSON)
        .content(objectMapper.writeValueAsString(dto)));
```

## Testcontainers — real DB, every test run
Spins up Docker containers (Postgres, MySQL, Kafka, Redis) for tests. Avoids the H2 vs prod mismatch.

```java
@Testcontainers
@SpringBootTest
class OrderIT {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16");

    @DynamicPropertySource
    static void props(DynamicPropertyRegistry r) {
        r.add("spring.datasource.url", postgres::getJdbcUrl);
        r.add("spring.datasource.username", postgres::getUsername);
        r.add("spring.datasource.password", postgres::getPassword);
    }
}
```

Spring Boot 3.1+ has `@ServiceConnection` (auto-wires the connection details):
```java
@Container @ServiceConnection
static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16");
```

## Common annotations
| Annotation | Purpose |
|------------|---------|
| `@MockBean` | Replace a bean in the context with a Mockito mock |
| `@SpyBean` | Wrap a real bean in a Mockito spy |
| `@TestConfiguration` | Add test-only beans to the context |
| `@ActiveProfiles("test")` | Activate a profile for the test |
| `@DirtiesContext` | Force context reload after the test (slow — avoid) |
| `@Sql("/data.sql")` | Run a SQL script before the test |

## Best practices
- **Default to slice tests.** Boot the whole context only when you need an end-to-end run.
- **One context per test class** — Spring caches contexts; varying configurations multiplies cache entries → slow CI.
- Reset shared state (`@DirtiesContext`) only when truly needed.
- Use **AssertJ** (`assertThat(x).isEqualTo(...)`) over JUnit's `assertEquals`.
- Use **Testcontainers** for anything that talks to a database / queue in real life.

## Gotchas
- `@MockBean` resets between tests automatically (good) but reloads the context (bad if heavy).
- `@DataJpaTest` rolls back by default → `@Transactional(propagation = NOT_SUPPORTED)` to disable.
- `@WebMvcTest` skips Security filters — add `@AutoConfigureMockMvc(addFilters = false)` or import your security config.
- Common interview Q: "How do you make tests fast?" → slice tests, single context per slice, Testcontainers reused via `static`.
