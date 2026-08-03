# Serializers

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.serializer` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/serializer/Serializers.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/serializer/Serializers.java)

## Overview

Static utility class that maintains a type-to-`RedisSerializer` registry and provides
helper methods for serializing/deserializing Redis command method parameters.



Built-in serializers are registered for primitive types, common collections, enumerations,
and Spring Data Redis types during static initialization.  Custom serializers can be contributed
via `spring.factories` (`RedisSerializer` key).

### Example Usage
<pre>`// Serialize a value using its inferred type
  byte[] bytes = Serializers.serialize("my-redis-key");

  // Serialize with an explicit type
  byte[] bytes2 = Serializers.serialize(42L, Long.class);

  // Deserialize by type name
  String key = (String) Serializers.deserialize(bytes, "java.lang.String");

  // Deserialize with a Class
  Long value = Serializers.deserialize(bytes2, Long.class);

  // Resolve the serializer for a specific type
  RedisSerializer longSerializer = Serializers.getSerializer(Long.class);
`</pre>

### Declaration

```java
public abstract class Serializers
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
// Serialize a value using its inferred type
  byte[] bytes = Serializers.serialize("my-redis-key");

  // Serialize with an explicit type
  byte[] bytes2 = Serializers.serialize(42L, Long.class);

  // Deserialize by type name
  String key = (String) Serializers.deserialize(bytes, "java.lang.String");

  // Deserialize with a Class
  Long value = Serializers.deserialize(bytes2, Long.class);

  // Resolve the serializer for a specific type
  RedisSerializer<Long> longSerializer = Serializers.getSerializer(Long.class);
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
import io.microsphere.redis.spring.serializer.Serializers;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getSerializer` | Generic parameterized `RedisSerializer` |
| `getSerializer` | Resolves the `RedisSerializer` for the given `Class`. |
| `getSerializer` | Resolves the `RedisSerializer` for the given fully-qualified type name. |
| `serializeRawParameter` | Serializes the value of a `Parameter` to a raw byte array, caching the result on |
| `defaultSerialize` | Serializes the given object using `#DEFAULT_SERIALIZER` (JDK serialization). |
| `defaultDeserialize` | Deserialize by `#DEFAULT_SERIALIZER` |
| `serialize` | Serializes the given object using the `RedisSerializer` registered for its runtime type. |
| `serialize` | Serializes the given object using the `RedisSerializer` registered for the given `type`. |
| `deserialize` | Deserializes `bytes` to an object using the `RedisSerializer` registered for |
| `deserialize` | Deserializes `bytes` to an instance of the given `Class`. |

### Method Details

#### `getSerializer`

```java
public static RedisSerializer<?> getSerializer(Object object)
```

Generic parameterized `RedisSerializer`
Key is the full name of the type, and Value is implemented as `RedisSerializer`
/
static final Map> typedSerializers = new HashMap<>(32);

static {
initializeBuiltinSerializers();
initializeParameterizedSerializers();
}

/**
Resolves the `RedisSerializer` for the runtime type of the given object.

#### `getSerializer`

```java
public static <T> RedisSerializer<T> getSerializer(Class<?> type)
```

Resolves the `RedisSerializer` for the given `Class`.

#### `getSerializer`

```java
public static RedisSerializer<?> getSerializer(String typeName)
```

Resolves the `RedisSerializer` for the given fully-qualified type name.
Falls back to `#DEFAULT_SERIALIZER` if no specific serializer is registered and
caches that default for future lookups.

#### `serializeRawParameter`

```java
public static byte[] serializeRawParameter(Parameter parameter)
```

Serializes the value of a `Parameter` to a raw byte array, caching the result on
the parameter object itself.  If the parameter already holds a raw value it is returned
directly without re-serializing.

#### `defaultSerialize`

```java
public static byte[] defaultSerialize(Object object)
```

Serializes the given object using `#DEFAULT_SERIALIZER` (JDK serialization).

#### `serialize`

```java
public static byte[] serialize(Object object)
```

Serializes the given object using the `RedisSerializer` registered for its runtime type.

#### `serialize`

```java
public static byte[] serialize(Object object, Class type)
```

Serializes the given object using the `RedisSerializer` registered for the given `type`.

#### `deserialize`

```java
public static Object deserialize(byte[] bytes, String parameterType)
```

Deserializes `bytes` to an object using the `RedisSerializer` registered for
the given type name.  Logs an error and returns `null` if no serializer is found.

#### `deserialize`

```java
public static <T> T deserialize(byte[] bytes, Class<T> type)
```

Deserializes `bytes` to an instance of the given `Class`.
Logs an error and returns `null` if the deserialized object is not assignable to `type`.

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
