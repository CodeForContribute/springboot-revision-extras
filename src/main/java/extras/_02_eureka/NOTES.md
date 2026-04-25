# 02 — Service Discovery: Spring Cloud Eureka

## The problem service discovery solves
In a monolith, services call each other via in-process method calls.
In microservices, "where is `order-service`?" must be answered at runtime —
IPs change, instances scale up/down, deployments rotate.

Hard-coding URLs (`http://10.0.5.12:8081`) breaks the moment a pod restarts.

## What Eureka does
- **Eureka Server** — a registry. Services check in ("here I am"), clients query it.
- **Eureka Client** — every microservice. Self-registers on startup; sends heartbeats; queries the registry to call other services by **name**.

```
   ┌──────────────────┐
   │  Eureka Server   │  ← registry
   └────▲─────────▲───┘
        │ register│ query
   ┌────┴───┐ ┌──┴────┐
   │ orderS │ │ userS │
   └────────┘ └───────┘
```

## Server setup
```xml
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
```
```java
@SpringBootApplication
@EnableEurekaServer
public class EurekaServerApp {
    public static void main(String[] args) { SpringApplication.run(EurekaServerApp.class, args); }
}
```
```properties
server.port=8761
spring.application.name=eureka-server
eureka.client.register-with-eureka=false      # the server itself doesn't register
eureka.client.fetch-registry=false
```

Visit `http://localhost:8761` to see the dashboard.

## Client setup
```xml
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```
```properties
spring.application.name=order-service
server.port=0                                  # let OS pick free port; for multiple instances
eureka.client.service-url.defaultZone=http://localhost:8761/eureka/
eureka.instance.prefer-ip-address=true
```

The application name (`order-service`) is the registry key.

## Calling another service by name
Two options:

### 1. RestTemplate / WebClient with `@LoadBalanced`
```java
@Bean
@LoadBalanced
RestTemplate restTemplate() { return new RestTemplate(); }
```
```java
restTemplate.getForObject("http://user-service/users/1", User.class);
```
Spring Cloud LoadBalancer resolves `user-service` → list of instances → picks one (round-robin by default).

### 2. Feign client (preferred — see topic 3)
```java
@FeignClient(name = "user-service")
interface UserClient { @GetMapping("/users/{id}") User get(@PathVariable Long id); }
```

## Client lifecycle
1. App starts → registers with Eureka server (POST /eureka/apps/{appName}).
2. Sends **heartbeat** every 30s (default) — proves it's alive.
3. If 3 heartbeats missed (~90s), server marks instance DOWN.
4. App shutdown → de-registers (DELETE /eureka/apps/{appName}/{instanceId}).

## Self-preservation mode
If Eureka loses heartbeats from many clients (e.g., network blip), it **stops
expiring instances** to avoid wiping the registry. Configurable but the
default is conservative — clients may see stale instances briefly.

## High availability
Run multiple Eureka servers; point them at each other:
```properties
eureka.client.service-url.defaultZone=http://eureka-1:8761/eureka,http://eureka-2:8761/eureka
```
They peer-replicate. Clients fall over between them.

## Alternatives
- **Consul** (HashiCorp) — Eureka + KV store + health checks; popular outside Java.
- **Nacos** (Alibaba) — registry + config server combined; growing in India.
- **Kubernetes service discovery** — DNS-based; if you're on k8s you may not need Eureka at all.

## Gotchas Shrayansh-style
- `eureka.instance.prefer-ip-address=true` is critical when hostnames aren't routable (containers).
- Apps register with their hostname; if Docker containers can't resolve each other by name, set `eureka.instance.hostname` explicitly.
- The 30s heartbeat + 90s eviction means a dead instance stays in the registry for ~1.5 minutes — Spring Cloud LoadBalancer caches further. Combine with circuit breakers (topic 4) for fast failure.
- Eureka 1.x (used in Spring Cloud) is in maintenance mode. Many shops migrate to Consul / k8s service discovery.
