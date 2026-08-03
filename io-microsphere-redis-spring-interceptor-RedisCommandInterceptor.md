# RedisCommandInterceptor

**Type:** `Interface` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.interceptor` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/interceptor/RedisCommandInterceptor.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/interceptor/RedisCommandInterceptor.java)

## Overview

Specialization of `RedisMethodInterceptor` for intercepting `RedisCommands`
method invocations.  Implementations are discovered from the Spring application context and
invoked by `InterceptingRedisConnectionInvocationHandler` around each Redis command.

### Example Usage
<pre>{@code

### Declaration

```java
public interface RedisCommandInterceptor extends RedisMethodInterceptor<RedisCommands>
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
@Component
  public class LoggingRedisCommandInterceptor implements RedisCommandInterceptor {

      @Override
      public void beforeExecute(RedisMethodContext<RedisCommands> context) {
          System.out.println("Before: " + context.getMethod().getName());
      }

      @Override
      public void afterExecute(RedisMethodContext<RedisCommands> context, Object result, Throwable failure) {
          System.out.println("After: " + context.getMethod().getName() + " result=" + result);
      }

      @Override
      public int getOrder() { return Ordered.LOWEST_PRECEDENCE; }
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
import io.microsphere.redis.spring.interceptor.RedisCommandInterceptor;
```

## See Also

- `RedisMethodInterceptor`
- `RedisCommands`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
