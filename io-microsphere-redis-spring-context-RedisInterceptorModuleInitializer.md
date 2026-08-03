# RedisInterceptorModuleInitializer

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.context` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/context/RedisInterceptorModuleInitializer.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/context/RedisInterceptorModuleInitializer.java)

## Overview

`RedisModuleInitializer` implementation that conditionally activates the Redis interceptor
infrastructure by registering an `EnableRedisInterceptor`-annotated configuration class
into the application context's bean-definition registry.



The initializer is enabled when the property
`microsphere.redis.interceptor.enabled` resolves to `true`.
If Redis command event exposure is also enabled, the standard
`Config` class (with `exposeCommandEvent = true`) is registered; otherwise the
`NoExposingCommandEventConfig` variant is used.

### Example Usage
<pre>`// Registered automatically via spring.factories.
  // To enable the Redis interceptor at runtime, set in application.properties:
  //   microsphere.redis.interceptor.enabled=true
  //   microsphere.redis.wrapped-redis-templates=*
`</pre>

### Declaration

```java
public class RedisInterceptorModuleInitializer implements RedisModuleInitializer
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
// Registered automatically via spring.factories.
  // To enable the Redis interceptor at runtime, set in application.properties:
  //   microsphere.redis.interceptor.enabled=true
  //   microsphere.redis.wrapped-redis-templates=*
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
import io.microsphere.redis.spring.context.RedisInterceptorModuleInitializer;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `supports` |  |
| `initialize` |  |
| `getOrder` |  |

## See Also

- `RedisModuleInitializer`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
