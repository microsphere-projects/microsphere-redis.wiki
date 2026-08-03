# HoldingValueRedisTemplateWrapperProcessor

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.beans` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/beans/HoldingValueRedisTemplateWrapperProcessor.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/beans/HoldingValueRedisTemplateWrapperProcessor.java)

## Overview

`WrapperProcessor` for `RedisTemplateWrapper` that installs
`HoldingValueRedisSerializerWrapper`s on the key, value, hash-key, and hash-value
serializers of the template so that original Java objects and their serialized byte arrays
are kept in the thread-local `io.microsphere.redis.util.ValueHolder` during command
execution.

### Example Usage
<pre>`// Registered automatically via WrapperProcessors; can be applied manually in tests:
  HoldingValueRedisTemplateWrapperProcessor processor = new HoldingValueRedisTemplateWrapperProcessor();
  RedisTemplateWrapper wrapper = ...;
  wrapper = processor.process(wrapper);
  // The wrapper's serializers now record raw bytes in ValueHolder during serialization
`</pre>

### Declaration

```java
public class HoldingValueRedisTemplateWrapperProcessor implements WrapperProcessor<RedisTemplateWrapper>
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
// Registered automatically via WrapperProcessors; can be applied manually in tests:
  HoldingValueRedisTemplateWrapperProcessor processor = new HoldingValueRedisTemplateWrapperProcessor();
  RedisTemplateWrapper<String, Object> wrapper = ...;
  wrapper = processor.process(wrapper);
  // The wrapper's serializers now record raw bytes in ValueHolder during serialization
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
import io.microsphere.redis.spring.beans.HoldingValueRedisTemplateWrapperProcessor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `process` | Wraps all serializers of the given `RedisTemplateWrapper` with |

### Method Details

#### `process`

```java
public RedisTemplateWrapper process(RedisTemplateWrapper wrapper)
```

Wraps all serializers of the given `RedisTemplateWrapper` with
`HoldingValueRedisSerializerWrapper` instances and returns the (unmodified) wrapper.

## See Also

- `HoldingValueRedisSerializerWrapper`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
