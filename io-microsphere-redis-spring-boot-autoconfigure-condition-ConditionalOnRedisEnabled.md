# ConditionalOnRedisEnabled

**Type:** `Annotation` | **Module:** `microsphere-redis-spring-boot` | **Package:** `io.microsphere.redis.spring.boot.autoconfigure.condition` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring-boot/src/main/java/io/microsphere/redis/spring/boot/autoconfigure/condition/ConditionalOnRedisEnabled.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring-boot/src/main/java/io/microsphere/redis/spring/boot/autoconfigure/condition/ConditionalOnRedisEnabled.java)

## Overview

`org.springframework.boot.autoconfigure.condition.ConditionalOnProperty` that checks
if Redis is enabled via the property `io.microsphere.redis.spring.util.RedisConstants#MICROSPHERE_REDIS_ENABLED_PROPERTY_NAME`.



This annotation can be used on configuration classes or bean methods to conditionally enable
Redis-related components based on the configuration property. By default, if the property is
not specified, Redis is considered enabled (`matchIfMissing = true`).

### Examples

#### 1. Enable a Configuration Class when Redis is Enabled
<pre>{@code

### Declaration

```java
public @interface ConditionalOnRedisEnabled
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

### Example 1

```java
@Configuration
@ConditionalOnRedisEnabled
public class RedisConfiguration {

    @Bean
    public StringRedisTemplate stringRedisTemplate(RedisConnectionFactory factory) {
        return new StringRedisTemplate(factory);
    }
}
```

### Example 2

```java
# application.properties
microsphere.redis.enabled=false

# OR application.yml
microsphere:
  redis:
    enabled: false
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
import io.microsphere.redis.spring.boot.autoconfigure.condition.ConditionalOnRedisEnabled;
```

## See Also

- `io.microsphere.redis.spring.util.RedisConstants#MICROSPHERE_REDIS_ENABLED_PROPERTY_NAME`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
