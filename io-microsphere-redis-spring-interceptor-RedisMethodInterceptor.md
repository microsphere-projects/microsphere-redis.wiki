# RedisMethodInterceptor

**Type:** `Interface` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.interceptor` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/interceptor/RedisMethodInterceptor.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/interceptor/RedisMethodInterceptor.java)

## Overview

SPI interface for intercepting Redis method invocations at a given target type (e.g.
`org.springframework.data.redis.connection.RedisConnection` or
`org.springframework.data.redis.connection.RedisCommands`).
Implementations are collected by `InterceptingRedisConnectionInvocationHandler` and
invoked before and after each Redis method call.



All methods have default no-op implementations so that implementors only need to override
the phases they care about.

### Example Usage
<pre>{@code

### Declaration

```java
public interface RedisMethodInterceptor<T> extends Ordered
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
  public class TimingRedisMethodInterceptor implements RedisMethodInterceptor<RedisCommands> {

      @Override
      public void beforeExecute(RedisMethodContext<RedisCommands> context) {
          context.start();
      }

      @Override
      public void afterExecute(RedisMethodContext<RedisCommands> context,
                               Object result, Throwable failure) {
          context.stop();
          System.out.println(context.getMethod().getName()
              + " took " + context.getDuration(TimeUnit.MILLISECONDS) + " ms");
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
import io.microsphere.redis.spring.interceptor.RedisMethodInterceptor;
```

## See Also

- `RedisMethodContext`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
