# KafkaConsumerRedisReplicatorConfiguration

**Type:** `Class` | **Module:** `microsphere-redis-replicator-spring` | **Package:** `io.microsphere.redis.replicator.spring.kafka.consumer` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-replicator-spring/src/main/java/io/microsphere/redis/replicator/spring/kafka/consumer/KafkaConsumerRedisReplicatorConfiguration.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-replicator-spring/src/main/java/io/microsphere/redis/replicator/spring/kafka/consumer/KafkaConsumerRedisReplicatorConfiguration.java)

## Overview

Kafka Consumer `KafkaRedisReplicatorConfiguration`

### Declaration

```java
public class KafkaConsumerRedisReplicatorConfiguration extends KafkaRedisReplicatorConfiguration implements ApplicationEventPublisherAware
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
import io.microsphere.redis.replicator.spring.kafka.consumer.KafkaConsumerRedisReplicatorConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `isKafkaConsumerEnabled` |  |
| `afterPropertiesSet` |  |
| `setApplicationEventPublisher` |  |
| `destroy` |  |

## See Also

- `KafkaRedisReplicatorConfiguration`
- `RedisReplicatorConfiguration`
- `RedisReplicatorInitializer`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
