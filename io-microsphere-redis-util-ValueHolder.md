# ValueHolder

**Type:** `Class` | **Module:** `microsphere-redis-core` | **Package:** `io.microsphere.redis.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-core/src/main/java/io/microsphere/redis/util/ValueHolder.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-core/src/main/java/io/microsphere/redis/util/ValueHolder.java)

## Overview

Thread-local holder that maintains a bidirectional cache between Java objects and their
raw byte-array (`RawValue`) representations.  During a Redis serialization cycle
(e.g. inside a `org.springframework.data.redis.serializer.RedisSerializer`), the
original value and its serialized bytes are stored so the interceptor layer can later
look up the original object given the raw bytes, and vice versa.

### Example Usage
<pre>`// Inside a serializer wrapper – store value with its raw bytes
  Object value = "my-redis-value";
  byte[] rawBytes = redisSerializer.serialize(value);
  ValueHolder.get().set(value, rawBytes);

  // Later, retrieve the original value from raw bytes
  Object resolved = ValueHolder.get().getValue(rawBytes); // "my-redis-value"

  // Or retrieve the raw bytes from the original value
  byte[] raw = ValueHolder.get().getRawValue(value);

  // Clean up the thread-local state after each request / command execution
  ValueHolder.clear();
`</pre>

### Declaration

```java
public class ValueHolder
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
// Inside a serializer wrapper – store value with its raw bytes
  Object value = "my-redis-value";
  byte[] rawBytes = redisSerializer.serialize(value);
  ValueHolder.get().set(value, rawBytes);

  // Later, retrieve the original value from raw bytes
  Object resolved = ValueHolder.get().getValue(rawBytes); // "my-redis-value"

  // Or retrieve the raw bytes from the original value
  byte[] raw = ValueHolder.get().getRawValue(value);

  // Clean up the thread-local state after each request / command execution
  ValueHolder.clear();
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-redis-core</artifactId>
    <version>${microsphere-redis.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-redis-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-redis#getting-started) guide.

### Import

```java
import io.microsphere.redis.util.ValueHolder;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `set` | Creates a `ValueHolder` with an internal cache sized to `initialCapacity * 2` |
| `getValue` | Retrieves the original Java object associated with the given raw byte array. |
| `getRawValue` | Retrieves the raw byte array associated with the given Java object. |
| `get` | Returns the `ValueHolder` bound to the current thread, creating a new instance |
| `clear` | Removes the `ValueHolder` from the current thread, releasing all cached mappings |

### Method Details

#### `set`

```java
public void set(Object value, byte[] rawValue)
```

Creates a `ValueHolder` with an internal cache sized to `initialCapacity * 2`
(to accommodate both directions of the bidirectional mapping).

#### `getValue`

```java
public Object getValue(byte[] rawValue)
```

Retrieves the original Java object associated with the given raw byte array.

#### `getRawValue`

```java
public byte[] getRawValue(Object value)
```

Retrieves the raw byte array associated with the given Java object.

#### `get`

```java
public static ValueHolder get()
```

Returns the `ValueHolder` bound to the current thread, creating a new instance
(with initial capacity 4) if one does not yet exist.

#### `clear`

```java
public static void clear()
```

Removes the `ValueHolder` from the current thread, releasing all cached mappings
and avoiding memory leaks in thread-pool environments.

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
