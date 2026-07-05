# Parameter

**Type:** `Class` | **Module:** `microsphere-redis-core` | **Package:** `io.microsphere.redis.metadata` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-core/src/main/java/io/microsphere/redis/metadata/Parameter.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-core/src/main/java/io/microsphere/redis/metadata/Parameter.java)

## Overview

Encapsulates a single parameter of a Redis command method, holding both the
Java object value, its `ParameterMetadata`, and an optional serialized
raw byte representation.

### Example Usage
<pre>`ParameterMetadata metadata = new ParameterMetadata(0, "java.lang.String", "key");
  Parameter parameter = new Parameter("my-key", metadata);
  parameter.setRawValue("my-key".getBytes(StandardCharsets.UTF_8));

  Object value = parameter.getValue();           // "my-key"
  int index = parameter.getParameterIndex();     // 0
  String type = parameter.getParameterType();    // "java.lang.String"
  byte[] raw = parameter.getRawValue();          // UTF-8 bytes of "my-key"
`</pre>

### Declaration

```java
public class Parameter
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
ParameterMetadata metadata = new ParameterMetadata(0, "java.lang.String", "key");
  Parameter parameter = new Parameter("my-key", metadata);
  parameter.setRawValue("my-key".getBytes(StandardCharsets.UTF_8));

  Object value = parameter.getValue();           // "my-key"
  int index = parameter.getParameterIndex();     // 0
  String type = parameter.getParameterType();    // "java.lang.String"
  byte[] raw = parameter.getRawValue();          // UTF-8 bytes of "my-key"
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
import io.microsphere.redis.metadata.Parameter;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getValue` | Creates a `Parameter` with the given value and metadata. |
| `getMetadata` | Returns the `ParameterMetadata` associated with this parameter. |
| `getRawValue` | Returns the serialized raw byte array representation of this parameter value, if available. |
| `setRawValue` | Sets the serialized raw byte array representation of this parameter value. |
| `getParameterIndex` | Returns the zero-based index position of this parameter in the method signature. |
| `getParameterType` | Returns the fully-qualified type name of this parameter. |

### Method Details

#### `getValue`

```java
public Object getValue()
```

Creates a `Parameter` with the given value and metadata.

#### `getMetadata`

```java
public ParameterMetadata getMetadata()
```

Returns the `ParameterMetadata` associated with this parameter.

#### `getRawValue`

```java
public byte[] getRawValue()
```

Returns the serialized raw byte array representation of this parameter value, if available.

#### `setRawValue`

```java
public void setRawValue(@Nullable byte[] rawValue)
```

Sets the serialized raw byte array representation of this parameter value.

#### `getParameterIndex`

```java
public int getParameterIndex()
```

Returns the zero-based index position of this parameter in the method signature.

#### `getParameterType`

```java
public String getParameterType()
```

Returns the fully-qualified type name of this parameter.

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
