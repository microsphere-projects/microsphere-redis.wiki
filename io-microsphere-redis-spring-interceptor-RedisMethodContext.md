# RedisMethodContext

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.interceptor` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/interceptor/RedisMethodContext.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/interceptor/RedisMethodContext.java)

## Overview

Execution context for a single intercepted Redis method call.  Encapsulates the target
Redis object, the reflected method, its arguments, timing data, the source bean info, and
a key-value attribute bag for sharing data between interceptor phases.



Instances are created by `InterceptingRedisConnectionInvocationHandler` and stored
in a thread-local for cross-interceptor access via `#get()` / `#set(RedisMethodContext)`.

### Example Usage
<pre>{@code
  // Inside a RedisCommandInterceptor:

### Declaration

```java
public class RedisMethodContext<T>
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
// Inside a RedisCommandInterceptor:
  @Override
  public void beforeExecute(RedisMethodContext<RedisCommands> context) throws Throwable {
      context.start(); // start nano-timer
      System.out.println("Command: " + context.getMethod().getName());
      System.out.println("Is write: " + context.isWriteMethod());
  }

  @Override
  public void afterExecute(RedisMethodContext<RedisCommands> context, Object result, Throwable failure) {
      context.stop();
      long ms = context.getDuration(TimeUnit.MILLISECONDS);
      System.out.println("Duration: " + ms + " ms, result=" + result);
  }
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
import io.microsphere.redis.spring.interceptor.RedisMethodContext;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getTarget` | Creates a `RedisMethodContext` without a source bean reference. |
| `getMethod` | Returns the reflected `Method` that was invoked on the target. |
| `getArgs` | Returns the actual arguments supplied to the invoked method. |
| `getSourceBean` | Returns the originating Spring bean (e.g. the `org.springframework.data.redis.core.RedisTemplate` |
| `getSourceBeanName` | Returns the Spring bean name of the originating bean. |
| `getRedisContext` | Returns the `RedisContext` associated with this method invocation. |
| `start` | Start and record the time in nano seconds, the initialized value is negative |
| `stop` | Stop and record the time in nano seconds, the initialized value is negative |
| `setAttribute` | Set the attribute into the current `RedisMethodContext context` |
| `getAttribute` | Get the attribute from the current `RedisMethodContext context` |
| `hasAttribute` | Has the attribute or not |
| `removeAttribute` | Remove the attribute from the current `RedisMethodContext context` |
| `getStartTimeNanos` | Get the attributes from the current `RedisMethodContext context` |
| `getDurationNanos` | Get the execution duration time of redis method in nano seconds |
| `getDuration` | Get the execution duration time of redis method in the specified `TimeUnit time unit` |
| `isWriteMethod` | Returns `true` if the intercepted method is a Redis write command. |
| `isWriteMethod` | Returns `true` if the intercepted method is a Redis write command, optionally |
| `getParameters` | Returns the `Parameter` array for the intercepted method, lazily initialising it |
| `getParameterCount` | Returns the number of parameters in the intercepted method (equivalent to |
| `getParameter` | Finds and returns the `Parameter` with the given parameter name, or |

### Method Details

#### `getTarget`

```java
public T getTarget()
```

Creates a `RedisMethodContext` without a source bean reference.

#### `getMethod`

```java
public Method getMethod()
```

Returns the reflected `Method` that was invoked on the target.

#### `getArgs`

```java
public Object[] getArgs()
```

Returns the actual arguments supplied to the invoked method.

#### `getSourceBean`

```java
public Object getSourceBean()
```

Returns the originating Spring bean (e.g. the `org.springframework.data.redis.core.RedisTemplate`
or the `org.springframework.data.redis.connection.RedisConnectionFactory`).

#### `getSourceBeanName`

```java
public String getSourceBeanName()
```

Returns the Spring bean name of the originating bean.

#### `getRedisContext`

```java
public RedisContext getRedisContext()
```

Returns the `RedisContext` associated with this method invocation.

#### `start`

```java
public void start()
```

Start and record the time in nano seconds, the initialized value is negative

#### `stop`

```java
public void stop()
```

Stop and record the time in nano seconds, the initialized value is negative

#### `setAttribute`

```java
public <T> void setAttribute(String name, T value)
```

Set the attribute into the current `RedisMethodContext context`

#### `getAttribute`

```java
public <T> T getAttribute(String name)
```

Get the attribute from the current `RedisMethodContext context`

#### `removeAttribute`

```java
public <T> T removeAttribute(String name)
```

Remove the attribute from the current `RedisMethodContext context`

#### `getStartTimeNanos`

```java
public long getStartTimeNanos()
```

Get the attributes from the current `RedisMethodContext context`

#### `getDurationNanos`

```java
public long getDurationNanos()
```

Get the execution duration time of redis method in nano seconds

#### `getDuration`

```java
public long getDuration(TimeUnit timeUnit)
```

Get the execution duration time of redis method in the specified `TimeUnit time unit`

#### `isWriteMethod`

```java
public boolean isWriteMethod()
```

Returns `true` if the intercepted method is a Redis write command.
The result is lazily resolved from the `io.microsphere.redis.spring.metadata.SpringRedisMetadataRepository`
or from initialized parameters when `isWriteMethod(true)` is called first.

#### `isWriteMethod`

```java
public boolean isWriteMethod(boolean initializedParameters)
```

Returns `true` if the intercepted method is a Redis write command, optionally
initialising parameter metadata (which also populates the `#getParameters()` result).

#### `getParameters`

```java
public Parameter[] getParameters()
```

Returns the `Parameter` array for the intercepted method, lazily initialising it
on the first call.

#### `getParameterCount`

```java
public int getParameterCount()
```

Returns the number of parameters in the intercepted method (equivalent to
`getParameters().length`).

#### `getParameter`

```java
public Parameter getParameter(Object parameterName)
```

Finds and returns the `Parameter` with the given parameter name, or
`null` if no parameter with that name is found.

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
