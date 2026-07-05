# EnableRedisContext

**Type:** `Annotation` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/annotation/EnableRedisContext.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/annotation/EnableRedisContext.java)

## Overview

Meta-annotation that enables the `RedisContext` infrastructure bean and transitively
enables `EnableRedisConfiguration`. `RedisContext` aggregates the core Redis
configuration, interceptors, and the Spring Data Redis metadata repository into a single
context object accessible via the application context.

### Example Usage
<pre>{@code

### Declaration

```java
public @interface EnableRedisContext
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.11-SNAPSHOT`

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
  @EnableRedisContext
  public class MyAppConfig {
      // RedisContext bean is automatically registered along with RedisConfiguration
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
import io.microsphere.redis.spring.annotation.EnableRedisContext;
```

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
