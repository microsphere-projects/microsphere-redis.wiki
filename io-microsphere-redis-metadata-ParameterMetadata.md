# ParameterMetadata

**Type:** `Class` | **Module:** `microsphere-redis-core` | **Package:** `io.microsphere.redis.metadata` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-core/src/main/java/io/microsphere/redis/metadata/ParameterMetadata.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-core/src/main/java/io/microsphere/redis/metadata/ParameterMetadata.java)

## Overview

Immutable metadata describing a single parameter of a Redis command method,
including its position index, fully-qualified type name, and optional parameter name.

### Example Usage
<pre>`// Create with explicit name
  ParameterMetadata pm = new ParameterMetadata(0, "java.lang.String", "key");
  System.out.println(pm.getParameterIndex()); // 0
  System.out.println(pm.getParameterType());  // "java.lang.String"
  System.out.println(pm.getParameterName());  // "key"

  // Create with auto-generated name "arg0"
  ParameterMetadata pm2 = new ParameterMetadata(0, "java.lang.String");
  System.out.println(pm2.getParameterName()); // "arg0"
`</pre>

### Declaration

```java
public final class ParameterMetadata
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
// Create with explicit name
  ParameterMetadata pm = new ParameterMetadata(0, "java.lang.String", "key");
  System.out.println(pm.getParameterIndex()); // 0
  System.out.println(pm.getParameterType());  // "java.lang.String"
  System.out.println(pm.getParameterName());  // "key"

  // Create with auto-generated name "arg0"
  ParameterMetadata pm2 = new ParameterMetadata(0, "java.lang.String");
  System.out.println(pm2.getParameterName()); // "arg0"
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
import io.microsphere.redis.metadata.ParameterMetadata;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getParameterIndex` | Creates a `ParameterMetadata` with an auto-generated name `"argN"` where N is |
| `getParameterType` | Returns the fully-qualified type name of this parameter. |
| `getParameterName` | Returns the name of this parameter, or `null` if unavailable. |

### Method Details

#### `getParameterIndex`

```java
public int getParameterIndex()
```

Creates a `ParameterMetadata` with an auto-generated name `"argN"` where N is
the `parameterIndex`.

#### `getParameterType`

```java
public String getParameterType()
```

Returns the fully-qualified type name of this parameter.

#### `getParameterName`

```java
public String getParameterName()
```

Returns the name of this parameter, or `null` if unavailable.

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
