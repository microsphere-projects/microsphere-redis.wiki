# AbstractSerializer

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.serializer` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/serializer/AbstractSerializer.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/serializer/AbstractSerializer.java)

## Overview

Convenience base class for `RedisSerializer` implementations that handles null-safety
and fixed-length byte-array validation, delegating the actual encode/decode logic to
`#doSerialize(Object)` and `#doDeserialize(byte[])`.



The expected serialized byte-array length is determined by `#calcBytesLength()`.
Sub-classes that always produce arrays of a fixed size (e.g. 4 bytes for `Integer`)
should override this method to return that size; those with variable-length output should
return `#UNBOUND_BYTES_LENGTH`.

### Example Usage
<pre>{@code
  public class IntegerSerializer extends AbstractSerializer {

      public static final IntegerSerializer INTEGER_SERIALIZER = new IntegerSerializer();

### Declaration

```java
public abstract class AbstractSerializer<T> implements RedisSerializer<T>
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
public class IntegerSerializer extends AbstractSerializer<Integer> {

      public static final IntegerSerializer INTEGER_SERIALIZER = new IntegerSerializer();

      @Override
      protected int calcBytesLength() {
          return INTEGER_BYTES_LENGTH; // 4
      }

      @Override
      protected byte[] doSerialize(Integer value) {
          ByteBuffer buffer = ByteBuffer.allocate(INTEGER_BYTES_LENGTH);
          buffer.putInt(value);
          return buffer.array();
      }

      @Override
      protected Integer doDeserialize(byte[] bytes) {
          return ByteBuffer.wrap(bytes).getInt();
      }
  }

  byte[] bytes = INTEGER_SERIALIZER.serialize(42);  // 4-byte big-endian int
  int value   = INTEGER_SERIALIZER.deserialize(bytes); // 42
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
import io.microsphere.redis.spring.serializer.AbstractSerializer;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getParameterizedType` | Resolves the serializable type parameter `T` via reflection and pre-calculates |
| `getParameterizedClass` | Returns the raw `Class` for the generic type parameter `T`. |
| `getBytesLength` | Returns the expected length of the serialized byte array, or `#UNBOUND_BYTES_LENGTH` |

### Method Details

#### `getParameterizedType`

```java
public ResolvableType getParameterizedType()
```

Resolves the serializable type parameter `T` via reflection and pre-calculates
the expected serialized byte-array length.
/
public AbstractSerializer() {
this.type = resolvableType();
this.targetType = (Class) type.resolve();
this.bytesLength = calcBytesLength();
}

#### `getParameterizedClass`

```java
public Class<T> getParameterizedClass()
```

Returns the raw `Class` for the generic type parameter `T`.
Delegates to `#getTargetType()`.

#### `getBytesLength`

```java
public int getBytesLength()
```

Returns the expected length of the serialized byte array, or `#UNBOUND_BYTES_LENGTH`
if variable-length serialization is used.

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
