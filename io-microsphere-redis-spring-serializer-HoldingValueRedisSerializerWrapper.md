# HoldingValueRedisSerializerWrapper

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.serializer` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/serializer/HoldingValueRedisSerializerWrapper.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/serializer/HoldingValueRedisSerializerWrapper.java)

## Overview

`RedisSerializer` decorator that transparently caches the bidirectional mapping
between Java objects and their serialized byte arrays in the thread-local
`ValueHolder`, so that the interceptor layer can later look up the original object
given the raw bytes and vice versa.

### Example Usage
<pre>`// Wrap an existing serializer
  RedisSerializer original = RedisSerializer.string();
  RedisSerializer wrapped  = HoldingValueRedisSerializerWrapper.wrap(original);

  // Serialization caches the mapping
  byte[] bytes = wrapped.serialize("hello");
  String back  = (String) ValueHolder.get().getValue(bytes); // "hello"

  // Wrap all serializers on a RedisTemplate at once
  HoldingValueRedisSerializerWrapper.wrap(redisTemplate);
`</pre>

### Declaration

```java
public class HoldingValueRedisSerializerWrapper<T> implements RedisSerializer<T>, DelegatingWrapper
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
// Wrap an existing serializer
  RedisSerializer<String> original = RedisSerializer.string();
  RedisSerializer<String> wrapped  = HoldingValueRedisSerializerWrapper.wrap(original);

  // Serialization caches the mapping
  byte[] bytes = wrapped.serialize("hello");
  String back  = (String) ValueHolder.get().getValue(bytes); // "hello"

  // Wrap all serializers on a RedisTemplate at once
  HoldingValueRedisSerializerWrapper.wrap(redisTemplate);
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
import io.microsphere.redis.spring.serializer.HoldingValueRedisSerializerWrapper;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `wrap` | Creates a wrapper around the given delegate serializer. |
| `wrap` | Wraps all serializers (default, key, value, hash-key, hash-value) on the given |

### Method Details

#### `wrap`

```java
public static <T> RedisSerializer<T> wrap(RedisSerializer<T> redisSerializer)
```

Creates a wrapper around the given delegate serializer.

#### `wrap`

```java
public static void wrap(RedisTemplate redisTemplate)
```

Wraps all serializers (default, key, value, hash-key, hash-value) on the given
`RedisTemplate` with `HoldingValueRedisSerializerWrapper` instances.

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
