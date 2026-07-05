# RedisMetadataLoader

**Type:** `Interface` | **Module:** `microsphere-redis-core` | **Package:** `io.microsphere.redis.metadata` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-core/src/main/java/io/microsphere/redis/metadata/RedisMetadataLoader.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-core/src/main/java/io/microsphere/redis/metadata/RedisMetadataLoader.java)

## Overview

SPI interface for loading `RedisMetadata`. Implementations are discovered via
`java.util.ServiceLoader` from the classpath and contribute individual
`RedisMetadata` instances that are merged together by `#loadAll()`.

### Example Usage
<pre>`// Load all available RedisMetadata from all registered loaders on the classpath
  RedisMetadata allMetadata = RedisMetadataLoader.loadAll();
  System.out.println(allMetadata.getVersion());
  System.out.println(allMetadata.getMethods().size());

  // Implement a custom loader (registered via META-INF/services)
  public class MyRedisMetadataLoader implements RedisMetadataLoader {
      public RedisMetadata load() {
          RedisMetadata metadata = new RedisMetadata();
          metadata.setVersion("1.0.0");
          return metadata;
      `
  }
}</pre>

### Declaration

```java
public interface RedisMetadataLoader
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
// Load all available RedisMetadata from all registered loaders on the classpath
  RedisMetadata allMetadata = RedisMetadataLoader.loadAll();
  System.out.println(allMetadata.getVersion());
  System.out.println(allMetadata.getMethods().size());

  // Implement a custom loader (registered via META-INF/services)
  public class MyRedisMetadataLoader implements RedisMetadataLoader {
      public RedisMetadata load() {
          RedisMetadata metadata = new RedisMetadata();
          metadata.setVersion("1.0.0");
          return metadata;
      }
  }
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
import io.microsphere.redis.metadata.RedisMetadataLoader;
```

## See Also

- `RedisMetadata`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
