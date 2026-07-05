# RedisCommandEventSerializer

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.serializer` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/serializer/RedisCommandEventSerializer.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/serializer/RedisCommandEventSerializer.java)

## Overview

`RedisSerializer` for `RedisCommandEvent` that supports multiple wire-format
versions via an internal `VersionedRedisSerializer` enum:

  - `#VERSION_DEFAULT` (`0`) – encodes interface name, method name, and
      parameter types as strings.
  - `#VERSION_V1` (`1`) – encodes the method as a compact 4-byte integer
      index looked up from `io.microsphere.redis.spring.metadata.SpringRedisMetadataRepository`.




The version byte is written as the first byte during serialization and read back during
deserialization to select the correct decoder.

### Example Usage
<pre>`RedisCommandEventSerializer serializer = new RedisCommandEventSerializer();

  // Serialize using the version embedded in the event
  RedisCommandEvent event = ...; // from EventPublishingRedisCommandInterceptor
  byte[] bytes = serializer.serialize(event);

  // Deserialize back
  RedisCommandEvent restored = serializer.deserialize(bytes);
  System.out.println(restored.getMethodName());

  // Use the pre-built singleton (VERSION_DEFAULT)
  RedisSerializer defaultSerializer =
          RedisCommandEventSerializer.DEFAULT_REDIS_COMMAND_EVENT_REDIS_SERIALIZER;
`</pre>

### Declaration

```java
public class RedisCommandEventSerializer extends AbstractSerializer<RedisCommandEvent>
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

```java
RedisCommandEventSerializer serializer = new RedisCommandEventSerializer();

  // Serialize using the version embedded in the event
  RedisCommandEvent event = ...; // from EventPublishingRedisCommandInterceptor
  byte[] bytes = serializer.serialize(event);

  // Deserialize back
  RedisCommandEvent restored = serializer.deserialize(bytes);
  System.out.println(restored.getMethodName());

  // Use the pre-built singleton (VERSION_DEFAULT)
  RedisSerializer<RedisCommandEvent> defaultSerializer =
          RedisCommandEventSerializer.DEFAULT_REDIS_COMMAND_EVENT_REDIS_SERIALIZER;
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
import io.microsphere.redis.spring.serializer.RedisCommandEventSerializer;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `serialize` |  |
| `deserialize` |  |

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
