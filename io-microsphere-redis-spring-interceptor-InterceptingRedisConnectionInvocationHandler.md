# InterceptingRedisConnectionInvocationHandler

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.interceptor` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/interceptor/InterceptingRedisConnectionInvocationHandler.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/interceptor/InterceptingRedisConnectionInvocationHandler.java)

## Overview

JDK `InvocationHandler` used as the backing handler for the proxy `RedisConnection`
created by `RedisConnectionFactoryProxyBeanPostProcessor#newProxyRedisConnection`.
For every method call it:

  - Short-circuits `Object#equals`, `Object#hashCode`, and
      `DelegatingWrapper#getDelegate()` without creating a context object.
  - Creates a `RedisMethodContext` and invokes all registered
      `RedisConnectionInterceptor`s and `RedisCommandInterceptor`s
      in `#beforeExecute` / `#afterExecute` phases.
  - Delegates the actual call to the real `RedisConnection`.


### Example Usage
<pre>`// Created internally by RedisConnectionFactoryProxyBeanPostProcessor:
  InvocationHandler handler = new InterceptingRedisConnectionInvocationHandler(
          rawConnection, redisContext, redisTemplate, "redisTemplate");
  RedisConnection proxy = (RedisConnection) Proxy.newProxyInstance(
          classLoader,
          new Class[]{RedisConnection.class, DelegatingWrapper.class`,
          handler);
}</pre>

### Declaration

```java
public class InterceptingRedisConnectionInvocationHandler implements InvocationHandler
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
// Created internally by RedisConnectionFactoryProxyBeanPostProcessor:
  InvocationHandler handler = new InterceptingRedisConnectionInvocationHandler(
          rawConnection, redisContext, redisTemplate, "redisTemplate");
  RedisConnection proxy = (RedisConnection) Proxy.newProxyInstance(
          classLoader,
          new Class[]{RedisConnection.class, DelegatingWrapper.class},
          handler);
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
import io.microsphere.redis.spring.interceptor.InterceptingRedisConnectionInvocationHandler;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `invoke` |  |

## See Also

- `RedisConnectionFactory`
- `RedisConnectionFactoryProxyBeanPostProcessor`
- `RedisTemplateWrapper`
- `StringRedisTemplateWrapper`
- `DelegatingWrapper`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
