# RedisCommandReplicatedEvent

**Type:** `Class` | **Module:** `microsphere-redis-replicator-spring` | **Package:** `io.microsphere.redis.replicator.spring.event` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-replicator-spring/src/main/java/io/microsphere/redis/replicator/spring/event/RedisCommandReplicatedEvent.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-replicator-spring/src/main/java/io/microsphere/redis/replicator/spring/event/RedisCommandReplicatedEvent.java)

## Overview

Redis Command Replicated Event

### Declaration

```java
public class RedisCommandReplicatedEvent extends ApplicationEvent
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
import io.microsphere.redis.replicator.spring.event.RedisCommandReplicatedEvent;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getDomain` | Business domain (non-serialized field, initialized by the consumer) |
| `getSourceEvent` |  |

### Method Details

#### `getDomain`

```java
public String getDomain()
```

Business domain (non-serialized field, initialized by the consumer)
/
private transient final String domain;

public RedisCommandReplicatedEvent(RedisCommandEvent sourceEvent, String domain) {
super(sourceEvent);
this.domain = domain;
}

/**

## See Also

- `RedisCommandEvent`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
