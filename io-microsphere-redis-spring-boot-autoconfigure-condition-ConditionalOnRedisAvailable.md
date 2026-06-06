# ConditionalOnRedisAvailable

**Type:** `Annotation` | **Module:** `microsphere-redis-spring-boot` | **Package:** `io.microsphere.redis.spring.boot.autoconfigure.condition` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring-boot/src/main/java/io/microsphere/redis/spring/boot/autoconfigure/condition/ConditionalOnRedisAvailable.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring-boot/src/main/java/io/microsphere/redis/spring/boot/autoconfigure/condition/ConditionalOnRedisAvailable.java)

## Overview

`ConditionalOnRedisAvailable` is a Spring Boot condition annotation that checks
whether Redis is available for use in the application context.



This annotation combines two conditions:

  - `ConditionalOnRedisEnabled`: Checks if Redis is explicitly enabled via configuration.
  - `org.springframework.boot.autoconfigure.condition.ConditionalOnClass`: Checks if the
      `org.springframework.data.redis.connection.RedisConnection` class is present on the classpath.


### Example Usage:
<pre>{@code

### Declaration

```java
public @interface ConditionalOnRedisAvailable
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.9-SNAPSHOT`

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
@ConditionalOnRedisAvailable
public class RedisAutoConfiguration {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory connectionFactory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(connectionFactory);
        return template;
    }
}
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-redis-spring-boot</artifactId>
    <version>${microsphere-redis.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-redis-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-redis#getting-started) guide.

### Import

```java
import io.microsphere.redis.spring.boot.autoconfigure.condition.ConditionalOnRedisAvailable;
```

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
