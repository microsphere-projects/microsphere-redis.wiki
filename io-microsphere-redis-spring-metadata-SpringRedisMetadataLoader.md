# SpringRedisMetadataLoader

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.metadata` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/metadata/SpringRedisMetadataLoader.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/metadata/SpringRedisMetadataLoader.java)

## Overview

`RedisMetadataLoader` implementation for Spring Data Redis that reads all YAML files at
`#SPRING_REDIS_METADATA_RESOURCE` from the classpath, parses each one with SnakeYAML
into a `RedisMetadata` instance, and merges them into a single result.



Registered as a service provider via `META-INF/services/io.microsphere.redis.metadata.RedisMetadataLoader`.

### Example Usage
<pre>`// Invoked automatically by RedisMetadataLoader.loadAll():
  SpringRedisMetadataLoader loader = new SpringRedisMetadataLoader();
  RedisMetadata metadata = loader.load();
  System.out.println(metadata.getVersion());
  System.out.println(metadata.getMethods().size());
`</pre>

### Declaration

```java
public class SpringRedisMetadataLoader implements RedisMetadataLoader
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
// Invoked automatically by RedisMetadataLoader.loadAll():
  SpringRedisMetadataLoader loader = new SpringRedisMetadataLoader();
  RedisMetadata metadata = loader.load();
  System.out.println(metadata.getVersion());
  System.out.println(metadata.getMethods().size());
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
import io.microsphere.redis.spring.metadata.SpringRedisMetadataLoader;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `load` | Classpath resource path of the Spring Data Redis method metadata YAML file. |

### Method Details

#### `load`

```java
public RedisMetadata load()
```

Classpath resource path of the Spring Data Redis method metadata YAML file.
/
public static final String SPRING_REDIS_METADATA_RESOURCE = "META-INF/spring-data-redis-metadata.yaml";

/**
Loads and merges all `RedisMetadata` instances found at
`#SPRING_REDIS_METADATA_RESOURCE` on the classpath.

## See Also

- `RedisMetadataLoader`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
