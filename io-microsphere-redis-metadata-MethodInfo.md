# MethodInfo

**Type:** `Class` | **Module:** `microsphere-redis-core` | **Package:** `io.microsphere.redis.metadata` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-core/src/main/java/io/microsphere/redis/metadata/MethodInfo.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-core/src/main/java/io/microsphere/redis/metadata/MethodInfo.java)

## Overview

The `Method` Information class that combines a reflected `Method` with its associated
`MethodMetadata` and a list of `ParameterMetadata`.

### Example Usage
<pre>`// Find a method via reflection
  Method method = String.class.getMethod("toUpperCase", Locale.class);

  // Build MethodMetadata
  MethodMetadata methodMetadata = new MethodMetadata();
  methodMetadata.setIndex(buildMethodIndex(method));
  methodMetadata.setMethodName(method.getName());
  methodMetadata.setCommands(new String[]{"SET"`);
  methodMetadata.setWrite(true);

  // Build ParameterMetadata list
  List parameterMetadataList = buildParameterMetadataList(method);

  // Construct MethodInfo
  MethodInfo methodInfo = new MethodInfo(method, methodMetadata, parameterMetadataList);

  String id = methodInfo.getId();       // "java.lang.String.toUpperCase(java.util.Locale)"
  int index = methodInfo.getIndex();    // absolute hash of the id
  String name = methodInfo.getName();   // "toUpperCase"
}</pre>

### Declaration

```java
public class MethodInfo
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
// Find a method via reflection
  Method method = String.class.getMethod("toUpperCase", Locale.class);

  // Build MethodMetadata
  MethodMetadata methodMetadata = new MethodMetadata();
  methodMetadata.setIndex(buildMethodIndex(method));
  methodMetadata.setMethodName(method.getName());
  methodMetadata.setCommands(new String[]{"SET"});
  methodMetadata.setWrite(true);

  // Build ParameterMetadata list
  List<ParameterMetadata> parameterMetadataList = buildParameterMetadataList(method);

  // Construct MethodInfo
  MethodInfo methodInfo = new MethodInfo(method, methodMetadata, parameterMetadataList);

  String id = methodInfo.getId();       // "java.lang.String.toUpperCase(java.util.Locale)"
  int index = methodInfo.getIndex();    // absolute hash of the id
  String name = methodInfo.getName();   // "toUpperCase"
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
import io.microsphere.redis.metadata.MethodInfo;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getId` | Constructs a `MethodInfo` from the given `Method`, `MethodMetadata`, and parameter metadata list. |
| `getIndex` | Returns the numeric index of this method derived from `MethodMetadata#getIndex()`. |
| `getName` | Returns the simple name of the underlying `Method`. |
| `getMethod` | Returns the underlying reflected `Method`. |
| `getMethodMetadata` | Returns the associated `MethodMetadata` that carries YAML/generated metadata |
| `getParameterMetadataList` | Returns the immutable list of `ParameterMetadata` for each method parameter. |

### Method Details

#### `getId`

```java
public String getId()
```

Constructs a `MethodInfo` from the given `Method`, `MethodMetadata`, and parameter metadata list.

#### `getIndex`

```java
public int getIndex()
```

Returns the numeric index of this method derived from `MethodMetadata#getIndex()`.

#### `getName`

```java
public String getName()
```

Returns the simple name of the underlying `Method`.

#### `getMethodMetadata`

```java
public MethodMetadata getMethodMetadata()
```

Returns the associated `MethodMetadata` that carries YAML/generated metadata
(interface name, parameter names, Redis commands, write flag, etc.).

#### `getParameterMetadataList`

```java
public List<ParameterMetadata> getParameterMetadataList()
```

Returns the immutable list of `ParameterMetadata` for each method parameter.

## See Also

- `Method`
- `MethodMetadata`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
