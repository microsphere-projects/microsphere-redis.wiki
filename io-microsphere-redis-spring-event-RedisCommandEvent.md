# RedisCommandEvent

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.event` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/event/RedisCommandEvent.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/event/RedisCommandEvent.java)

## Overview

Spring `ApplicationEvent` that captures a single Redis command invocation together with
its method, arguments, source bean name, and application name.  Published by
`io.microsphere.redis.spring.interceptor.EventPublishingRedisCommandInterceptor` after
each intercepted Redis command.

### Example Usage
<pre>`// Build from a RedisMethodContext inside an interceptor:
  RedisCommandEvent event = new RedisCommandEvent(redisMethodContext);

  // Build via the fluent Builder:
  Method method = RedisStringCommands.class.getMethod("set", byte[].class, byte[].class);
  RedisCommandEvent event = RedisCommandEvent.Builder
          .source(redisConnectionFactory)
          .applicationName("my-app")
          .sourceBeanName("redisTemplate")
          .method(method)
          .args(key, value)
          .build();

  System.out.println(event.getMethodName());    // "set"
  System.out.println(event.getApplicationName()); // "my-app"
  System.out.println(event.getParameterCount()); // 2
`</pre>

### Declaration

```java
public class RedisCommandEvent extends ApplicationEvent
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
// Build from a RedisMethodContext inside an interceptor:
  RedisCommandEvent event = new RedisCommandEvent(redisMethodContext);

  // Build via the fluent Builder:
  Method method = RedisStringCommands.class.getMethod("set", byte[].class, byte[].class);
  RedisCommandEvent event = RedisCommandEvent.Builder
          .source(redisConnectionFactory)
          .applicationName("my-app")
          .sourceBeanName("redisTemplate")
          .method(method)
          .args(key, value)
          .build();

  System.out.println(event.getMethodName());    // "set"
  System.out.println(event.getApplicationName()); // "my-app"
  System.out.println(event.getParameterCount()); // 2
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
import io.microsphere.redis.spring.event.RedisCommandEvent;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getMethod` | Creates a `RedisCommandEvent` from the given `RedisMethodContext`. |
| `getInterfaceName` |  |
| `getMethodName` | Returns the simple name of the intercepted Redis command method. |
| `getParameterTypes` | Returns the parameter types of the intercepted method, lazily cached from the `Method` reflection data. |
| `getParameterCount` | Returns the number of parameters of the intercepted Redis command method, lazily cached. |
| `getArgs` | Returns the actual arguments passed to the intercepted Redis command. |
| `getArg` | Returns the argument at the specified zero-based position. |
| `getApplicationName` |  |
| `getSourceBeanName` | Source Bean name (non-serialized field, initialized by the consumer) |
| `setSerializationVersion` | Sets the serialization version used when this event is serialized (e.g. for messaging). |
| `getSerializationVersion` | Returns the serialization version of this event. |

### Method Details

#### `getMethod`

```java
public Method getMethod()
```

Creates a `RedisCommandEvent` from the given `RedisMethodContext`.

#### `getMethodName`

```java
public String getMethodName()
```

Returns the simple name of the intercepted Redis command method.

#### `getParameterTypes`

```java
public Class<?>[] getParameterTypes()
```

Returns the parameter types of the intercepted method, lazily cached from the `Method` reflection data.

#### `getParameterCount`

```java
public int getParameterCount()
```

Returns the number of parameters of the intercepted Redis command method, lazily cached.

#### `getArgs`

```java
public Object[] getArgs()
```

Returns the actual arguments passed to the intercepted Redis command.

#### `getArg`

```java
public Object getArg(int index)
```

Returns the argument at the specified zero-based position.

#### `getSourceBeanName`

```java
public String getSourceBeanName()
```

Source Bean name (non-serialized field, initialized by the consumer)

#### `setSerializationVersion`

```java
public void setSerializationVersion(byte serializationVersion)
```

Sets the serialization version used when this event is serialized (e.g. for messaging).

## See Also

- `RedisCommands`
- `RedisKeyCommands`
- `RedisStringCommands`
- `RedisListCommands`
- `RedisSetCommands`
- `RedisZSetCommands`
- `RedisHashCommands`
- `RedisTxCommands`
- `RedisPubSubCommands`
- `RedisConnectionCommands`
- `RedisServerCommands`
- `RedisScriptingCommands`
- `RedisGeoCommands`
- `RedisHyperLogLogCommands`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
