# 08 — Caching: `@Cacheable` + Redis

## Spring's cache abstraction
Spring provides annotations that work the same whether you back them with
ConcurrentHashMap (default), Caffeine, Redis, Hazelcast, EhCache, etc. Switch
providers by changing dependencies; code stays the same.

## Setup
```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-cache</artifactId>
</dependency>
```

Enable:
```java
@SpringBootApplication
@EnableCaching
public class App {}
```

Without specifying a provider, Spring uses a simple in-memory ConcurrentHashMap-backed cache.

## The 4 annotations
```java
@Service
public class UserService {

    @Cacheable(value = "users", key = "#id")
    public User findById(Long id) {
        return repo.findById(id).orElseThrow();
    }

    @CachePut(value = "users", key = "#user.id")
    public User update(User user) {
        return repo.save(user);                     // re-cache the new value
    }

    @CacheEvict(value = "users", key = "#id")
    public void delete(Long id) {
        repo.deleteById(id);
    }

    @CacheEvict(value = "users", allEntries = true)
    public void clearAll() { /* purge whole cache */ }

    @Caching(
        evict = { @CacheEvict("users"), @CacheEvict("userByEmail") })
    public void deleteByEmail(String email) { ... }
}
```

| Annotation | Effect |
|------------|--------|
| `@Cacheable` | Check cache first; if miss → run method, store result. |
| `@CachePut` | Always run method, then update cache with the result. |
| `@CacheEvict` | Remove entry/entries from cache. |
| `@Caching` | Combine multiple annotations on one method. |

## Key generation
- Default: SimpleKeyGenerator (uses all parameters).
- Override with `key = "#id"` (SpEL) or a custom `KeyGenerator`.
- `keyGenerator = "myGen"` for a bean reference.

## Conditional caching
```java
@Cacheable(value="users", key="#id", condition="#id > 0", unless="#result == null")
```
- `condition` — evaluated BEFORE method runs; skip cache if false.
- `unless` — evaluated AFTER; skip *storing* if true.

## Switch to Redis
```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```
```properties
spring.cache.type=redis
spring.data.redis.host=localhost
spring.data.redis.port=6379
spring.cache.redis.time-to-live=10m            # default TTL for all entries
spring.cache.redis.cache-null-values=false
```

The cache abstraction transparently uses Redis. Same `@Cacheable` code, distributed cache.

## Per-cache TTL
```java
@Bean
public RedisCacheConfiguration baseCacheConfig() {
    return RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(10));
}

@Bean
public RedisCacheManager cacheManager(RedisConnectionFactory cf, RedisCacheConfiguration base) {
    return RedisCacheManager.builder(cf)
            .cacheDefaults(base)
            .withCacheConfiguration("users",
                    RedisCacheConfiguration.defaultCacheConfig().entryTtl(Duration.ofMinutes(30)))
            .withCacheConfiguration("countries",
                    RedisCacheConfiguration.defaultCacheConfig().entryTtl(Duration.ofHours(24)))
            .build();
}
```

## Caching what?
Good candidates:
- Read-heavy, slow-changing data (catalog, configuration, country lists).
- Expensive aggregations (dashboard tiles).
- External API calls with consistent inputs.

Bad candidates:
- Write-heavy data (cache thrashes).
- User-specific data with low reuse.
- Data that must always be fresh.

## Cache stampede / dogpile
On expiry, many concurrent threads can all miss → hammer the DB.
- Use **request coalescing** (single-flight): put a lock around expensive misses.
- Use **probabilistic early refresh** (refresh slightly before TTL).
- Caffeine has `refreshAfterWrite` — the cache returns stale data while one thread refreshes.

## Common interview Qs
- **`@Cacheable` vs `@CachePut`** — Cacheable skips the method on hit; CachePut always runs the method.
- **Caching for paginated queries** — be careful: every page is a different cache entry; eviction is hard. Often better to cache by entity ID.
- **Distributed cache invalidation** — Redis pub/sub or a TTL-based design (accept brief staleness).
- **Self-invocation gotcha** (again!) — `@Cacheable` is AOP-based; calling from within the same class skips it.

## Gotchas
- The cached return type must be **Serializable** when using Redis (default JdkSerialization). Configure a Jackson serializer for cleaner JSON storage.
- `@CacheEvict(beforeInvocation=true)` evicts even if the method throws — useful for delete-style operations.
- `@Cacheable` returning `Optional<T>` requires unwrapping or it caches the Optional wrapper itself.
