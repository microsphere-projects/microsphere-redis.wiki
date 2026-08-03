# RedisUtils

**Type:** `Class` | **Module:** `microsphere-redis-core` | **Package:** `io.microsphere.redis.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-core/src/main/java/io/microsphere/redis/util/RedisUtils.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-core/src/main/java/io/microsphere/redis/util/RedisUtils.java)

## Overview

Core utility class for Redis resource loading. Provides helpers that locate classpath
resources by name, open their `InputStream`s, and convert them to arbitrary
target objects via a caller-supplied `ThrowableFunction`.

### Example Usage
<pre>`// Load a single classpath resource and parse it as a String
  String content = RedisUtils.loadResource(
      "META-INF/redis-commands",
      inputStream -> IOUtils.copyToString(inputStream)
  );

  // Load all classpath resources with the same name and collect their lines
  List allLines = RedisUtils.loadResources(
      "META-INF/redis-commands",
      inputStreams -> {
          List lines = new ArrayList<>();
          for (InputStream is : inputStreams) {
              lines.addAll(Arrays.asList(IOUtils.copyToString(is).split("\n")));
          `
          return lines;
      }
  );
}</pre>

### Declaration

```java
public abstract class RedisUtils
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
// Load a single classpath resource and parse it as a String
  String content = RedisUtils.loadResource(
      "META-INF/redis-commands",
      inputStream -> IOUtils.copyToString(inputStream)
  );

  // Load all classpath resources with the same name and collect their lines
  List<String> allLines = RedisUtils.loadResources(
      "META-INF/redis-commands",
      inputStreams -> {
          List<String> lines = new ArrayList<>();
          for (InputStream is : inputStreams) {
              lines.addAll(Arrays.asList(IOUtils.copyToString(is).split("\n")));
          }
          return lines;
      }
  );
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
import io.microsphere.redis.util.RedisUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `loadResource` | The default `ClassLoader` used for resource lookups (usually the thread-context or application class loader). |
| `loadResource` | Loads a single classpath resource using the specified `ClassLoader`, |
| `loadResources` | Loads all classpath resources with the given name using the `#CLASS_LOADER default class loader`, |
| `loadResources` | Loads all classpath resources with the given name using the specified `ClassLoader`, |

### Method Details

#### `loadResource`

```java
public static <T> T loadResource(String resourceName, ThrowableFunction<InputStream, T> inputStreamToTarget)
```

The default `ClassLoader` used for resource lookups (usually the thread-context or application class loader).
/
public static final ClassLoader CLASS_LOADER = getDefaultClassLoader();

/**
Loads a single classpath resource using the `#CLASS_LOADER default class loader`,
converts its `InputStream` to a target object via `inputStreamToTarget`, and returns it.

#### `loadResource`

```java
public static <T> T loadResource(ClassLoader classLoader, String resourceName, ThrowableFunction<InputStream, T> inputStreamToTarget)
```

Loads a single classpath resource using the specified `ClassLoader`,
converts its `InputStream` to a target object via `inputStreamToTarget`, and returns it.

#### `loadResources`

```java
public static <T> T loadResources(String resourceName, ThrowableFunction<List<InputStream>, T> inputStreamsToTarget)
```

Loads all classpath resources with the given name using the `#CLASS_LOADER default class loader`,
passes the list of their `InputStream`s to `inputStreamsToTarget`, and returns the result.
All streams are closed after the function returns.

#### `loadResources`

```java
public static <T> T loadResources(ClassLoader classLoader, String resourceName,
                                      ThrowableFunction<List<InputStream>, T> inputStreamsToTarget)
```

Loads all classpath resources with the given name using the specified `ClassLoader`,
passes the list of their `InputStream`s to `inputStreamsToTarget`, and returns the result.
All streams are closed after the function returns.

## See Also

- `RedisCommandUtils`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
