# RedisCloudAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-redis-spring-cloud` | **Package:** `io.microsphere.redis.spring.cloud.autoconfigure` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring-cloud/src/main/java/io/microsphere/redis/spring/cloud/autoconfigure/RedisCloudAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring-cloud/src/main/java/io/microsphere/redis/spring/cloud/autoconfigure/RedisCloudAutoConfiguration.java)

## Overview

The Auto-`Configuration` for MyBatis Spring Cloud

### Example Usage
<pre>`// Automatically applied by Spring Cloud when the dependency is on the classpath
  // and microsphere.mybatis.enabled is true (default).
  // Exposes MyBatis feature information via Spring Cloud Actuator HasFeatures.

  // application.properties:
  // microsphere.mybatis.enabled=true
`</pre>

### Declaration

```java
public class RedisCloudAutoConfiguration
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
// Automatically applied by Spring Cloud when the dependency is on the classpath
  // and microsphere.mybatis.enabled is true (default).
  // Exposes MyBatis feature information via Spring Cloud Actuator HasFeatures.

  // application.properties:
  // microsphere.mybatis.enabled=true
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-redis-spring-cloud</artifactId>
    <version>${microsphere-redis.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-redis-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-redis#getting-started) guide.

### Import

```java
import io.microsphere.redis.spring.cloud.autoconfigure.RedisCloudAutoConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `redisFeatures` |  |

## See Also

- `Configuration`
- `org.springframework.boot.autoconfigure.data.redis.RedisAutoConfiguration`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
