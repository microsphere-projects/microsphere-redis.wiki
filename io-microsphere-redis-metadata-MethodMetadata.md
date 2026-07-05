# MethodMetadata

**Type:** `Class` | **Module:** `microsphere-redis-core` | **Package:** `io.microsphere.redis.metadata` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-core/src/main/java/io/microsphere/redis/metadata/MethodMetadata.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-core/src/main/java/io/microsphere/redis/metadata/MethodMetadata.java)

## Overview

Method metadata that describes a Redis command method, including its declaring interface,
method name, parameter names and types, associated Redis commands, and whether it is a
write command.  Instances are typically deserialized from YAML resources bundled on the
classpath (e.g. `META-INF/spring-data-redis-metadata.yaml`).

### Example Usage
<pre>`MethodMetadata metadata = new MethodMetadata();
  metadata.setIndex(0);
  metadata.setInterfaceName("org.springframework.data.redis.connection.RedisStringCommands");
  metadata.setMethodName("set");
  metadata.setParameterNames(new String[]{"key", "value"`);
  metadata.setParameterTypes(new String[]{"[B", "[B"});
  metadata.setCommands(new String[]{"SET"});
  metadata.setWrite(true);

  System.out.println(metadata.getMethodName()); // "set"
  System.out.println(metadata.isWrite());       // true
}</pre>

### Declaration

```java
public class MethodMetadata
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
MethodMetadata metadata = new MethodMetadata();
  metadata.setIndex(0);
  metadata.setInterfaceName("org.springframework.data.redis.connection.RedisStringCommands");
  metadata.setMethodName("set");
  metadata.setParameterNames(new String[]{"key", "value"});
  metadata.setParameterTypes(new String[]{"[B", "[B"});
  metadata.setCommands(new String[]{"SET"});
  metadata.setWrite(true);

  System.out.println(metadata.getMethodName()); // "set"
  System.out.println(metadata.isWrite());       // true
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
import io.microsphere.redis.metadata.MethodMetadata;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getIndex` | Returns the numeric index that uniquely identifies this method (absolute hash of its id). |
| `setIndex` | Sets the numeric index for this method metadata. |
| `getInterfaceName` | Returns the fully-qualified name of the Redis command interface that declares this method. |
| `setInterfaceName` | Sets the fully-qualified interface class name for this method. |
| `getMethodName` | Returns the simple name of the method. |
| `setMethodName` | Sets the method name. |
| `getParameterNames` | Returns the parameter names of the method. |
| `setParameterNames` | Sets the parameter names for the method. |
| `getParameterTypes` | Returns the fully-qualified class names of the method parameter types. |
| `setParameterTypes` | Sets the parameter type class names. |
| `getCommands` | Returns the Redis command names associated with this method (e.g. `{"SET"`}). |
| `setCommands` | Sets the Redis command names associated with this method. |
| `isWrite` | Returns `true` if this method is a Redis write command. |
| `setWrite` | Sets whether this method is a Redis write command. |

### Method Details

#### `getIndex`

```java
public int getIndex()
```

Returns the numeric index that uniquely identifies this method (absolute hash of its id).

#### `getInterfaceName`

```java
public String getInterfaceName()
```

Returns the fully-qualified name of the Redis command interface that declares this method.

#### `setInterfaceName`

```java
public void setInterfaceName(String interfaceName)
```

Sets the fully-qualified interface class name for this method.

#### `getParameterTypes`

```java
public String[] getParameterTypes()
```

Returns the fully-qualified class names of the method parameter types.

#### `getCommands`

```java
public String[] getCommands()
```

Returns the Redis command names associated with this method (e.g. `{"SET"`}).

#### `setCommands`

```java
public void setCommands(String[] commands)
```

Sets the Redis command names associated with this method.

#### `isWrite`

```java
public boolean isWrite()
```

Returns `true` if this method is a Redis write command.

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
