# RedisCommandReplicator

**Type:** `Class` | **Module:** `microsphere-redis-replicator-spring` | **Package:** `io.microsphere.redis.replicator.spring` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-replicator-spring/src/main/java/io/microsphere/redis/replicator/spring/RedisCommandReplicator.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-replicator-spring/src/main/java/io/microsphere/redis/replicator/spring/RedisCommandReplicator.java)

## Overview

Redis Command Replicator

### Declaration

```java
public class RedisCommandReplicator implements ApplicationListener<RedisCommandReplicatedEvent>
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
import io.microsphere.redis.replicator.spring.RedisCommandReplicator;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `onApplicationEvent` |  |

## See Also

- `RedisCommandReplicatedEvent`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
