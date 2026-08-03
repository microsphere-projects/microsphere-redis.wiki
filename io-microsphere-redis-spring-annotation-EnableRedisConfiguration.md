# EnableRedisConfiguration

**Type:** `Annotation` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/annotation/EnableRedisConfiguration.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/annotation/EnableRedisConfiguration.java)

## Overview

Meta-annotation that enables the `RedisConfiguration` Spring bean, which exposes
Redis-related configuration properties. Placing this annotation (or a composed annotation
that carries it) on a `@Configuration` class triggers the registration of
`RedisConfiguration` and, when the Spring Cloud Environment is present, also
registers a listener that propagates remote configuration-change events.

### Example Usage
<pre>{@code

### Declaration

```java
public @interface EnableRedisConfiguration
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.13-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
@Configuration
  @EnableRedisConfiguration
  public class MyAppConfig {
      // RedisConfiguration bean is automatically registered
  }
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-redis-spring</artifactId>
    <version>${microsphere-redis.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-redis-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-redis#getting-started) guide.

### Import

```java
import io.microsphere.redis.spring.annotation.EnableRedisConfiguration;
```

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
