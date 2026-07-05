# SpringRedisMetadataRepository

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.metadata` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/metadata/SpringRedisMetadataRepository.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/metadata/SpringRedisMetadataRepository.java)

## Overview

Static repository and cache for all Spring Data Redis method metadata loaded from the
`META-INF/spring-data-redis-metadata.yaml` YAML descriptors.
Provides lookup methods to resolve `MethodInfo`, check whether a method is a Redis
write command, and obtain the binding function for a Redis command sub-interface.



The repository is eagerly initialised in a static initializer by calling `#initCache()`.

### Example Usage
<pre>`// Trigger initialization (no-op if already done via static block):
  SpringRedisMetadataRepository.init();

  // Check whether a method is a write command
  Method method = RedisStringCommands.class.getMethod("set", byte[].class, byte[].class);
  boolean write = SpringRedisMetadataRepository.isWriteCommandMethod(method); // true

  // Resolve a method by index
  Integer index = SpringRedisMetadataRepository.getMethodIndex(method);
  Method resolved = SpringRedisMetadataRepository.getRedisCommandMethod(index);

  // Get the parameter metadata list for a write command
  List params = SpringRedisMetadataRepository.getWriteParameterMetadataList(method);
`</pre>

### Declaration

```java
public abstract class SpringRedisMetadataRepository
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
// Trigger initialization (no-op if already done via static block):
  SpringRedisMetadataRepository.init();

  // Check whether a method is a write command
  Method method = RedisStringCommands.class.getMethod("set", byte[].class, byte[].class);
  boolean write = SpringRedisMetadataRepository.isWriteCommandMethod(method); // true

  // Resolve a method by index
  Integer index = SpringRedisMetadataRepository.getMethodIndex(method);
  Method resolved = SpringRedisMetadataRepository.getRedisCommandMethod(index);

  // Get the parameter metadata list for a write command
  List<ParameterMetadata> params = SpringRedisMetadataRepository.getWriteParameterMetadataList(method);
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
import io.microsphere.redis.spring.metadata.SpringRedisMetadataRepository;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `init` | Interface Class name and `Class` object cache (reduces class loading performance cost) from |
| `getMethodIndex` | Returns the numeric method index for the given `Method`, or `null` if not found. |
| `getRedisCommandMethod` | Returns the `Method` associated with the given numeric method index, or `null` if not found. |
| `getRedisCommandMethod` | Returns the `Method` identified by interface name, method name, and parameter types, |
| `isWriteCommandMethod` | Returns `true` if the given method is a known Redis *write* command. |
| `getWriteParameterMetadataList` | Returns the `ParameterMetadata` list for the given method if it is a write command, |
| `getWriteCommandMethod` | Returns the write command `Method` identified by interface name, method name, and parameter types, |
| `getRedisCommandInterfaceClass` | Gets the `RedisCommands` command interface for the specified Class name `Class` |

### Method Details

#### `init`

```java
public static void init()
```

Interface Class name and `Class` object cache (reduces class loading performance cost) from
`RedisConnection`.
/
static final Map> redisCommandInterfacesCache = getAllInterfaces(RedisConnection.class)
.stream()
.filter(SpringRedisCommandUtils::isRedisCommandsInterface)
.collect(toMap(Class::getName, t -> t));

/**
Command interface class name and `RedisConnection` command object function
(such as: `RedisConnection#keyCommands()`) binding
/
static final Map> redisCommandBindings = newHashMap(32);

/**
MethodInfo cache

    - If the `MethodMetadata#getIndex() Method Index` is a key, the value is `MethodInfo`.
    - If the `Method` is a key, the value is `MethodInfo`.
    - If the `RedisCommandUtils#buildMethodId(Method) Method Id` is a key, the value is `MethodInfo`.

/
static final Map methodInfoCache = newHashMap(4 * 1024);

static {
initCache();
}

/**
Triggers initialization of the Redis metadata repository.
The static initializer already calls `#initCache()` eagerly,
so this method is effectively a no-op, but is provided for explicit bootstrapping.

#### `getMethodIndex`

```java
public static Integer getMethodIndex(Method redisCommandMethod)
```

Returns the numeric method index for the given `Method`, or `null` if not found.

#### `getRedisCommandMethod`

```java
public static Method getRedisCommandMethod(int methodIndex)
```

Returns the `Method` associated with the given numeric method index, or `null` if not found.

#### `getRedisCommandMethod`

```java
public static Method getRedisCommandMethod(String interfaceName, String methodName, String... parameterTypes)
```

Returns the `Method` identified by interface name, method name, and parameter types,
or `null` if not found.

#### `isWriteCommandMethod`

```java
public static boolean isWriteCommandMethod(Method method)
```

Returns `true` if the given method is a known Redis *write* command.

#### `getWriteParameterMetadataList`

```java
public static List<ParameterMetadata> getWriteParameterMetadataList(Method method)
```

Returns the `ParameterMetadata` list for the given method if it is a write command,
or `null` if it is not a write command or is unknown.

#### `getWriteCommandMethod`

```java
public static Method getWriteCommandMethod(String interfaceName, String methodName, String... parameterTypes)
```

Returns the write command `Method` identified by interface name, method name, and parameter types,
or `null` if not found or if the method is not a write command.

#### `getRedisCommandInterfaceClass`

```java
public static Class<?> getRedisCommandInterfaceClass(String interfaceName)
```

Gets the `RedisCommands` command interface for the specified Class name `Class`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
