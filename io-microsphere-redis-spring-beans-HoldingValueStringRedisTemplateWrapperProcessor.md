# HoldingValueStringRedisTemplateWrapperProcessor

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.beans` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/beans/HoldingValueStringRedisTemplateWrapperProcessor.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/beans/HoldingValueStringRedisTemplateWrapperProcessor.java)

## Overview

`WrapperProcessor` for `StringRedisTemplateWrapper` that installs
`HoldingValueRedisSerializerWrapper`s on the key, value, hash-key, and hash-value
serializers of the template so that original Java objects and their serialized byte arrays
are kept in the thread-local `io.microsphere.redis.util.ValueHolder` during command
execution.

### Example Usage
<pre>`// Registered automatically via WrapperProcessors; can be applied manually in tests:
  HoldingValueStringRedisTemplateWrapperProcessor processor =
          new HoldingValueStringRedisTemplateWrapperProcessor();
  StringRedisTemplateWrapper wrapper = ...;
  wrapper = processor.process(wrapper);
  // The wrapper's serializers now record raw bytes in ValueHolder during serialization
`</pre>

### Declaration

```java
public class HoldingValueStringRedisTemplateWrapperProcessor implements WrapperProcessor<StringRedisTemplateWrapper>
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
  HoldingValueStringRedisTemplateWrapperProcessor processor =
          new HoldingValueStringRedisTemplateWrapperProcessor();
  StringRedisTemplateWrapper wrapper = ...;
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
import io.microsphere.redis.spring.beans.HoldingValueStringRedisTemplateWrapperProcessor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `process` | Wraps all serializers of the given `StringRedisTemplateWrapper` with |

### Method Details

#### `process`

```java
public StringRedisTemplateWrapper process(StringRedisTemplateWrapper wrapper)
```

Wraps all serializers of the given `StringRedisTemplateWrapper` with
`HoldingValueRedisSerializerWrapper` instances and returns the (unmodified) wrapper.

## See Also

- `HoldingValueRedisSerializerWrapper`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
