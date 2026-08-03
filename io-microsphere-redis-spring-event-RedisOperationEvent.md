# RedisOperationEvent

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.event` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/event/RedisOperationEvent.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/event/RedisOperationEvent.java)

## Overview

Base Spring `ApplicationEvent` for high-level Redis operations executed through
`RedisOperations`.  Subclasses can carry more specific operation details.

### Example Usage
<pre>{@code
  // Publishing a Redis operation event:
  applicationContext.publishEvent(new RedisOperationEvent(redisTemplate));

  // Listening for Redis operation events:

### Declaration

```java
public class RedisOperationEvent extends ApplicationEvent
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
// Publishing a Redis operation event:
  applicationContext.publishEvent(new RedisOperationEvent(redisTemplate));

  // Listening for Redis operation events:
  @Component
  public class MyOperationListener implements ApplicationListener<RedisOperationEvent> {
      @Override
      public void onApplicationEvent(RedisOperationEvent event) {
          System.out.println("Redis operation source: " + event.getSource());
      }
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
import io.microsphere.redis.spring.event.RedisOperationEvent;
```

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
