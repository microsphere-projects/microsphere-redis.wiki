# RedisMetadata

**Type:** `Class` | **Module:** `microsphere-redis-core` | **Package:** `io.microsphere.redis.metadata` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-core/src/main/java/io/microsphere/redis/metadata/RedisMetadata.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-core/src/main/java/io/microsphere/redis/metadata/RedisMetadata.java)

## Overview

Top-level container for Redis metadata that groups a version string and a list of
`MethodMetadata` instances.  Typically deserialized from YAML resources located at
`META-INF/spring-data-redis-metadata.yaml` on the classpath.

### Example Usage
<pre>`RedisMetadata metadata = new RedisMetadata();
  metadata.setVersion("1.0.0");

  MethodMetadata method = new MethodMetadata();
  method.setMethodName("set");
  method.setCommands(new String[]{"SET"`);
  method.setWrite(true);
  metadata.getMethods().add(method);

  System.out.println(metadata.getVersion());        // "1.0.0"
  System.out.println(metadata.getMethods().size()); // 1

  // Merge two instances
  RedisMetadata other = new RedisMetadata();
  other.setVersion("2.0.0");
  metadata.merge(other);
  System.out.println(metadata.getVersion());        // "2.0.0"
}</pre>

### Declaration

```java
public class RedisMetadata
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
RedisMetadata metadata = new RedisMetadata();
  metadata.setVersion("1.0.0");

  MethodMetadata method = new MethodMetadata();
  method.setMethodName("set");
  method.setCommands(new String[]{"SET"});
  method.setWrite(true);
  metadata.getMethods().add(method);

  System.out.println(metadata.getVersion());        // "1.0.0"
  System.out.println(metadata.getMethods().size()); // 1

  // Merge two instances
  RedisMetadata other = new RedisMetadata();
  other.setVersion("2.0.0");
  metadata.merge(other);
  System.out.println(metadata.getVersion());        // "2.0.0"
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
import io.microsphere.redis.metadata.RedisMetadata;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getVersion` | Returns the schema/data version string of this metadata (e.g. `"1.0.0"`). |
| `setVersion` | Sets the version string. |
| `getMethods` | Returns the list of `MethodMetadata` entries, lazily initializing it to an empty |
| `setMethods` | Sets the list of `MethodMetadata`. |
| `merge` | Merges another `RedisMetadata` into this instance by adopting the other's version |

### Method Details

#### `getVersion`

```java
public String getVersion()
```

Returns the schema/data version string of this metadata (e.g. `"1.0.0"`).

#### `getMethods`

```java
public List<MethodMetadata> getMethods()
```

Returns the list of `MethodMetadata` entries, lazily initializing it to an empty
`java.util.LinkedList` if not yet set.

#### `merge`

```java
public RedisMetadata merge(RedisMetadata another)
```

Merges another `RedisMetadata` into this instance by adopting the other's version
string and appending all of its method metadata entries to this instance's list.

## See Also

- `MethodMetadata`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
