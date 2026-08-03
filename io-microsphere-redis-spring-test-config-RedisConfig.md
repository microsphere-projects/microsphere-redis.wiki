# RedisConfig

**Type:** `Class` | **Module:** `microsphere-redis-spring-test` | **Package:** `io.microsphere.redis.spring.test.config` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring-test/src/main/java/io/microsphere/redis/spring/test/config/RedisConfig.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring-test/src/main/java/io/microsphere/redis/spring/test/config/RedisConfig.java)

## Overview

The configuration class for Redis testing

### Declaration

```java
public class RedisConfig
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

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-redis-spring-test</artifactId>
    <version>${microsphere-redis.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-redis-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-redis#getting-started) guide.

### Import

```java
import io.microsphere.redis.spring.test.config.RedisConfig;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `redisTemplate` |  |
| `stringRedisTemplate` |  |
| `redisConnectionFactory` |  |

## See Also

- `RedisTemplate`
- `StringRedisTemplate`
- `RedisConnectionFactory`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
