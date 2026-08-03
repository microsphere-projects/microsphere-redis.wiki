# SpringDataRedisMetadataGenerator

**Type:** `Class` | **Module:** `microsphere-redis-generator` | **Package:** `io.microsphere.redis.generator.metadata` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-generator/src/main/java/io/microsphere/redis/generator/metadata/SpringDataRedisMetadataGenerator.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-generator/src/main/java/io/microsphere/redis/generator/metadata/SpringDataRedisMetadataGenerator.java)

## Overview

The Spring Data Redis Metadata Generator

### Declaration

```java
public class SpringDataRedisMetadataGenerator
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

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-redis-generator</artifactId>
    <version>${microsphere-redis.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-redis-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-redis#getting-started) guide.

### Import

```java
import io.microsphere.redis.generator.metadata.SpringDataRedisMetadataGenerator;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `main` |  |
| `postVisitDirectory` |  |
| `visitFileFailed` |  |
| `visitFile` |  |

## See Also

- `SpringDataRedisMetadataGenerationDoclet`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
