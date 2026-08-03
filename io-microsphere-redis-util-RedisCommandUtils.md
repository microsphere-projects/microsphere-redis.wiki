# RedisCommandUtils

**Type:** `Class` | **Module:** `microsphere-redis-core` | **Package:** `io.microsphere.redis.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-core/src/main/java/io/microsphere/redis/util/RedisCommandUtils.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-core/src/main/java/io/microsphere/redis/util/RedisCommandUtils.java)

## Overview

Utility class for Redis Command related operations, including:

  - Checking whether a command name is a valid Redis command or a write command
  - Building method identifiers (id), numeric indexes, and method signatures
  - Building `ParameterMetadata` lists from `Method` reflection data


### Example Usage
<pre>`// Check if a command is a Redis command or write command
  boolean isCmd   = RedisCommandUtils.isRedisCommand("SET");      // true
  boolean isWrite = RedisCommandUtils.isRedisWriteCommand("GET"); // false

  // Build a method id from a reflected Method
  Method method = RedisStringCommands.class.getMethod("set", byte[].class, byte[].class);
  String id     = RedisCommandUtils.buildMethodId(method);
  // e.g. "org.springframework.data.redis.connection.RedisStringCommands.set([B,[B)"

  // Build a numeric index from the method id hash
  int index = RedisCommandUtils.buildMethodIndex(method); // abs(id.hashCode())

  // Build ParameterMetadata list
  List params = RedisCommandUtils.buildParameterMetadataList(method);
`</pre>

### Declaration

```java
public abstract class RedisCommandUtils implements Utils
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
// Check if a command is a Redis command or write command
  boolean isCmd   = RedisCommandUtils.isRedisCommand("SET");      // true
  boolean isWrite = RedisCommandUtils.isRedisWriteCommand("GET"); // false

  // Build a method id from a reflected Method
  Method method = RedisStringCommands.class.getMethod("set", byte[].class, byte[].class);
  String id     = RedisCommandUtils.buildMethodId(method);
  // e.g. "org.springframework.data.redis.connection.RedisStringCommands.set([B,[B)"

  // Build a numeric index from the method id hash
  int index = RedisCommandUtils.buildMethodIndex(method); // abs(id.hashCode())

  // Build ParameterMetadata list
  List<ParameterMetadata> params = RedisCommandUtils.buildParameterMetadataList(method);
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
import io.microsphere.redis.util.RedisCommandUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getRedisCommands` | The resource path for Redis Commands |
| `getRedisWriteCommands` | Returns the immutable, sorted set of Redis write command names loaded from |
| `isRedisCommand` | Returns `true` if the given command name is a known Redis command. |
| `isRedisWriteCommand` | Returns `true` if the given command name is a Redis write command. |
| `buildMethodId` | Builds a unique string identifier for the given `Method`, in the form |
| `buildMethodId` | Builds a method id using the declaring class, method name and parameter types. |
| `buildMethodId` | Builds a method id using class name, method name and parameter type classes. |
| `buildMethodId` | Builds a method id using class name, method name and parameter type names. |
| `buildMethodSignature` | Builds a method signature string (without the class name prefix) for the given `Method`. |
| `buildMethodSignature` | Builds a method signature string using the method name and parameter type classes. |
| `buildMethodSignature` | Builds a method signature string using the method name and parameter class names. |
| `buildMethodIndex` | Builds a positive numeric index for the given `Method` (absolute value of the method id hash code). |
| `buildMethodIndex` | Builds a numeric index using the declaring class, method name, and parameter type classes. |
| `buildMethodIndex` | Builds a numeric index using the class name, method name, and parameter type classes. |
| `buildMethodIndex` | Builds a numeric index using the class name, method name, and parameter type names. |
| `buildParameterMetadataList` | Builds an immutable list of `ParameterMetadata` for all parameters of the given `Method`. |
| `buildParameterMetadataList` | Builds an immutable list of `ParameterMetadata` for the given `Method` using |
| `getParameterClassNames` | Converts an array of `Class` objects to an array of their fully-qualified class name strings. |

### Method Details

#### `getRedisCommands`

```java
public static Set<String> getRedisCommands()
```

The resource path for Redis Commands
/
public static final String REDIS_COMMANDS_RESOURCE = "META-INF/redis-commands";

/**
The resource path for Redis Write Commands
/
public static final String REDIS_WRITE_COMMANDS_RESOURCE = "META-INF/redis-write-commands";

static final ThrowableFunction> LOAD_REDIS_COMMANDS_FUNCTION = inputStream -> {
String content = copyToString(inputStream);
String[] lines = split(content, LINE_SEPARATOR);
Set redisCommands = new TreeSet<>();
for (String line : lines) {
if (line.startsWith(SHARP)) { // Comment line
continue;
}
redisCommands.add(line);
logger.trace("Redis Command : {} ", line);
}
return unmodifiableSet(redisCommands);
};

#### `getRedisWriteCommands`

```java
public static Set<String> getRedisWriteCommands()
```

Returns the immutable, sorted set of Redis write command names loaded from
`#REDIS_WRITE_COMMANDS_RESOURCE` on the classpath.

#### `isRedisCommand`

```java
public static boolean isRedisCommand(String command)
```

Returns `true` if the given command name is a known Redis command.

#### `isRedisWriteCommand`

```java
public static boolean isRedisWriteCommand(String command)
```

Returns `true` if the given command name is a Redis write command.

#### `buildMethodId`

```java
public static String buildMethodId(Method method)
```

Builds a unique string identifier for the given `Method`, in the form
`"fully.qualified.ClassName.methodName(param1Type,param2Type,...)"`.

#### `buildMethodId`

```java
public static String buildMethodId(Class<?> declaringClass, String methodName, Class<?>... parameterTypes)
```

Builds a method id using the declaring class, method name and parameter types.

#### `buildMethodId`

```java
public static String buildMethodId(String className, String methodName, Class<?>... parameterTypes)
```

Builds a method id using class name, method name and parameter type classes.

#### `buildMethodId`

```java
public static String buildMethodId(String className, String methodName, String... parameterTypes)
```

Builds a method id using class name, method name and parameter type names.

#### `buildMethodSignature`

```java
public static String buildMethodSignature(Method method)
```

Builds a method signature string (without the class name prefix) for the given `Method`.

#### `buildMethodSignature`

```java
public static String buildMethodSignature(String methodName, Class<?>... parameterTypes)
```

Builds a method signature string using the method name and parameter type classes.

#### `buildMethodSignature`

```java
public static String buildMethodSignature(String methodName, String... parameterClassNames)
```

Builds a method signature string using the method name and parameter class names.

#### `buildMethodIndex`

```java
public static int buildMethodIndex(Method method)
```

Builds a positive numeric index for the given `Method` (absolute value of the method id hash code).

#### `buildMethodIndex`

```java
public static int buildMethodIndex(Class<?> declaringClass, String methodName, Class<?>... parameterTypes)
```

Builds a numeric index using the declaring class, method name, and parameter type classes.

#### `buildMethodIndex`

```java
public static int buildMethodIndex(String className, String methodName, Class<?>... parameterTypes)
```

Builds a numeric index using the class name, method name, and parameter type classes.

#### `buildMethodIndex`

```java
public static int buildMethodIndex(String className, String methodName, String... parameterTypes)
```

Builds a numeric index using the class name, method name, and parameter type names.
The index is the absolute value of the method id's hash code.

#### `buildParameterMetadataList`

```java
public static List<ParameterMetadata> buildParameterMetadataList(Method method)
```

Builds an immutable list of `ParameterMetadata` for all parameters of the given `Method`.

#### `buildParameterMetadataList`

```java
public static List<ParameterMetadata> buildParameterMetadataList(Method method, Class<?>[] parameterTypes)
```

Builds an immutable list of `ParameterMetadata` for the given `Method` using
an explicitly provided array of parameter types (for cases where the method's declared types
differ from the runtime types to describe).

#### `getParameterClassNames`

```java
public static String[] getParameterClassNames(Class<?>... parameterTypes)
```

Converts an array of `Class` objects to an array of their fully-qualified class name strings.

## See Also

- `RedisUtils`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
