# RedisReplicatorConfiguration

**Type:** `Class` | **Module:** `microsphere-redis-replicator-spring` | **Package:** `io.microsphere.redis.replicator.spring.config` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-replicator-spring/src/main/java/io/microsphere/redis/replicator/spring/config/RedisReplicatorConfiguration.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-replicator-spring/src/main/java/io/microsphere/redis/replicator/spring/config/RedisReplicatorConfiguration.java)

## Overview

Redis Replicator Configuration

### Declaration

```java
public class RedisReplicatorConfiguration implements ApplicationListener<RedisConfigurationPropertyChangedEvent>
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

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-redis-replicator-spring</artifactId>
    <version>${microsphere-redis.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-redis-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-redis#getting-started) guide.

### Import

```java
import io.microsphere.redis.replicator.spring.config.RedisReplicatorConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getDomains` | The Spring Property name of Redis Replicator enabled. |
| `getDomainRedisTemplateBeanNames` | Get the RedisTemplate Bean name list and configure the attribute name pattern according to the specified Domain: |
| `isEnabled` |  |
| `isConsumerEnabled` |  |
| `getDomains` |  |
| `getDomains` |  |
| `getRedisContext` |  |
| `getRedisConfiguration` |  |
| `isRedisReplicatorEnabled` |  |
| `isRedisReplicatorConsumerEnabled` |  |
| `get` |  |

### Method Details

#### `getDomains`

```java
public List<String> getDomains(Environment environment)
```

The Spring Property name of Redis Replicator enabled.
/

#### `getDomainRedisTemplateBeanNames`

```java
public List<String> getDomainRedisTemplateBeanNames(Environment environment, String domain)
```

Get the RedisTemplate Bean name list and configure the attribute name pattern according to the specified Domain:
microsphere.redis.replicator.domains.{domain}.redis-templates



Take the "default" service domain as an example:
microsphere.redis.replicator.domains.default.redis-templates = redisTemplate,stringRedisTemplate

## See Also

- `RedisConfiguration`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
