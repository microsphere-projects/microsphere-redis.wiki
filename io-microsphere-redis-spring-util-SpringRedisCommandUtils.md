# SpringRedisCommandUtils

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/util/SpringRedisCommandUtils.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/util/SpringRedisCommandUtils.java)

## Overview

Utility class for Spring Data Redis command interface resolution and parameter initialisation.
Provides helpers for:

  - Resolving a Redis command sub-interface (e.g. `org.springframework.data.redis.connection.RedisStringCommands`)
      from a `RedisConnection` by interface name
  - Checking whether a class is a Redis command interface
  - Abbreviating / expanding interface class names
  - Initialising `io.microsphere.redis.metadata.Parameter` instances for a write command
      method call and serialising their values
  - Loading classes by name with a local cache


### Example Usage
<pre>`// Check whether a class is a Redis command sub-interface
  boolean isCmd = SpringRedisCommandUtils.isRedisCommandsInterface(RedisStringCommands.class); // true

  // Resolve the sub-command object from a RedisConnection by interface name
  Object stringCommands = SpringRedisCommandUtils.getRedisCommands(
          redisConnection, RedisConstants.REDIS_STRING_COMMANDS_INTERFACE_NAME);

  // Abbreviate the full interface name for compact wire format
  String simple = SpringRedisCommandUtils.resolveSimpleInterfaceName(
          "org.springframework.data.redis.connection.RedisStringCommands"); // "RedisStringCommands"

  // Expand an abbreviated name back to the full name
  String full = SpringRedisCommandUtils.resolveInterfaceName("RedisStringCommands");
  // "org.springframework.data.redis.connection.RedisStringCommands"
`</pre>

### Declaration

```java
public abstract class SpringRedisCommandUtils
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
// Check whether a class is a Redis command sub-interface
  boolean isCmd = SpringRedisCommandUtils.isRedisCommandsInterface(RedisStringCommands.class); // true

  // Resolve the sub-command object from a RedisConnection by interface name
  Object stringCommands = SpringRedisCommandUtils.getRedisCommands(
          redisConnection, RedisConstants.REDIS_STRING_COMMANDS_INTERFACE_NAME);

  // Abbreviate the full interface name for compact wire format
  String simple = SpringRedisCommandUtils.resolveSimpleInterfaceName(
          "org.springframework.data.redis.connection.RedisStringCommands"); // "RedisStringCommands"

  // Expand an abbreviated name back to the full name
  String full = SpringRedisCommandUtils.resolveInterfaceName("RedisStringCommands");
  // "org.springframework.data.redis.connection.RedisStringCommands"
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
import io.microsphere.redis.spring.util.SpringRedisCommandUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `resolveSimpleInterfaceName` | The package name of `RedisCommands` |
| `resolveInterfaceName` | Returns the fully-qualified form of a Redis command interface name by prepending |
| `isRedisCommandsInterface` | Returns `true` if the given class is a Redis command sub-interface (i.e. it is |
| `isRedisCommandsInterface` | Returns `true` if the given class name follows the Spring Data Redis command interface |
| `getRedisCommands` | Retrieves the Redis command sub-object (e.g. the result of |
| `buildCommandMethodId` | Builds the method id string for the Redis command method carried by the given event. |
| `initializeParameters` |  |
| `isRedisCommandsExecuteMethod` | Determine whether the method is the `RedisCommands#execute(String, byte[]...)` method |
| `loadClasses` | Loads an array of `Class` objects by their fully-qualified names, using the shared |
| `loadClass` | Loads a single `Class` by its fully-qualified name using the default |
| `loadClass` | Loads a single `Class` by name using the given `ClassLoader`, caching the |

### Method Details

#### `resolveSimpleInterfaceName`

```java
public static String resolveSimpleInterfaceName(String interfaceName)
```

The package name of `RedisCommands`
/
public static final String REDIS_COMMANDS_PACKAGE_NAME = "org.springframework.data.redis.connection.";

/**
The interface class name of `org.springframework.data.redis.connection.RedisKeyCommands`
/
public static final String REDIS_KEY_COMMANDS_INTERFACE_NAME = "org.springframework.data.redis.connection.RedisKeyCommands";

/**
The interface class name of `org.springframework.data.redis.connection.RedisStringCommands`
/
public static final String REDIS_STRING_COMMANDS_INTERFACE_NAME = "org.springframework.data.redis.connection.RedisStringCommands";

/**
The interface class name of `org.springframework.data.redis.connection.RedisListCommands`
/
public static final String REDIS_LIST_COMMANDS_INTERFACE_NAME = "org.springframework.data.redis.connection.RedisListCommands";

/**
The interface class name of `org.springframework.data.redis.connection.RedisSetCommands`
/
public static final String REDIS_SET_COMMANDS_INTERFACE_NAME = "org.springframework.data.redis.connection.RedisSetCommands";

/**
The interface class name of `org.springframework.data.redis.connection.RedisZSetCommands`
/
public static final String REDIS_ZSET_COMMANDS_INTERFACE_NAME = "org.springframework.data.redis.connection.RedisZSetCommands";

/**
The interface class name of `org.springframework.data.redis.connection.RedisHashCommands`
/
public static final String REDIS_HASH_COMMANDS_INTERFACE_NAME = "org.springframework.data.redis.connection.RedisHashCommands";

/**
The interface class name of `org.springframework.data.redis.connection.RedisTxCommands`
/
public static final String REDIS_TX_COMMANDS_INTERFACE_NAME = "org.springframework.data.redis.connection.RedisTxCommands";

/**
The interface class name of `org.springframework.data.redis.connection.RedisPubSubCommands`
/
public static final String REDIS_PUB_SUB_COMMANDS_INTERFACE_NAME = "org.springframework.data.redis.connection.RedisPubSubCommands";

/**
The interface class name of `org.springframework.data.redis.connection.RedisConnectionCommands`
/
public static final String REDIS_CONNECTION_COMMANDS_INTERFACE_NAME = "org.springframework.data.redis.connection.RedisConnectionCommands";

/**
The interface class name of `org.springframework.data.redis.connection.RedisServerCommands`
/
public static final String REDIS_SERVER_COMMANDS_INTERFACE_NAME = "org.springframework.data.redis.connection.RedisServerCommands";

/**
The interface class name of `org.springframework.data.redis.connection.RedisStreamCommands`

*Since: Spring Data Redis 2.2*

#### `resolveInterfaceName`

```java
public static String resolveInterfaceName(String interfaceName)
```

Returns the fully-qualified form of a Redis command interface name by prepending
the `org.springframework.data.redis.connection.` package prefix when the name
contains no dot, or the original name otherwise.

#### `isRedisCommandsInterface`

```java
public static boolean isRedisCommandsInterface(Class<?> interfaceClass)
```

Returns `true` if the given class is a Redis command sub-interface (i.e. it is
an interface that either extends `RedisCommands` or has a name matching the
Spring Data Redis command interface naming convention).

#### `isRedisCommandsInterface`

```java
public static boolean isRedisCommandsInterface(String interfaceClassName)
```

Returns `true` if the given class name follows the Spring Data Redis command interface
naming convention (`Redis*Commands` or `Reactive*Commands` in the
`org.springframework.data.redis.connection` package).

#### `getRedisCommands`

```java
public static Object getRedisCommands(RedisConnection redisConnection, String interfaceName)
```

Retrieves the Redis command sub-object (e.g. the result of
`redisConnection.stringCommands()`) for the given interface name.  Falls back to
`RedisConnection#commands()` for unknown or null interface names.

#### `buildCommandMethodId`

```java
public static String buildCommandMethodId(RedisCommandEvent event)
```

Builds the method id string for the Redis command method carried by the given event.

#### `isRedisCommandsExecuteMethod`

```java
public static boolean isRedisCommandsExecuteMethod(Method method)
```

Determine whether the method is the `RedisCommands#execute(String, byte[]...)` method

#### `loadClasses`

```java
public static Class<?>[] loadClasses(String... classNames)
```

Loads an array of `Class` objects by their fully-qualified names, using the shared
`io.microsphere.redis.util.RedisUtils#CLASS_LOADER` and a local cache.

#### `loadClass`

```java
public static Class<?> loadClass(String className)
```

Loads a single `Class` by its fully-qualified name using the default
`io.microsphere.redis.util.RedisUtils#CLASS_LOADER`.

#### `loadClass`

```java
public static Class<?> loadClass(ClassLoader classLoader, String className)
```

Loads a single `Class` by name using the given `ClassLoader`, caching the
result to avoid repeated class-loading overhead.

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
