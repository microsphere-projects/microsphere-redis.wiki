# RedisContext

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.context` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/context/RedisContext.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/context/RedisContext.java)

## Overview

Central Spring bean that aggregates all Redis infrastructure components for the Microsphere
Redis extension, including:

  - `RedisConfiguration` – environment-backed Redis settings
  - Discovered `RedisConnectionInterceptor` and `RedisCommandInterceptor` lists
  - Resolved bean names for all `RedisTemplate` and
      `org.springframework.data.redis.connection.RedisConnectionFactory` beans


### Example Usage
<pre>`// Retrieve the RedisContext from a BeanFactory / ApplicationContext
  RedisContext redisContext = RedisContext.get(applicationContext);

  // Check whether interception is currently active
  boolean enabled = redisContext.isEnabled();

  // Get the RedisConfiguration
  RedisConfiguration config = redisContext.getRedisConfiguration();

  // Find all interceptors
  List commandInterceptors = redisContext.getRedisCommandInterceptors();
`</pre>

### Declaration

```java
public class RedisContext implements SmartInitializingSingleton, ApplicationContextAware, BeanFactoryAware, BeanClassLoaderAware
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
// Retrieve the RedisContext from a BeanFactory / ApplicationContext
  RedisContext redisContext = RedisContext.get(applicationContext);

  // Check whether interception is currently active
  boolean enabled = redisContext.isEnabled();

  // Get the RedisConfiguration
  RedisConfiguration config = redisContext.getRedisConfiguration();

  // Find all interceptors
  List<RedisCommandInterceptor> commandInterceptors = redisContext.getRedisCommandInterceptors();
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
import io.microsphere.redis.spring.context.RedisContext;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `afterSingletonsInstantiated` |  |
| `getRedisConfiguration` | Returns the `RedisConfiguration` bean, resolving it lazily from the |
| `setBeanFactory` |  |
| `setApplicationContext` |  |
| `setBeanClassLoader` |  |
| `getBeanFactory` | Returns the `ConfigurableListableBeanFactory` associated with this context. |
| `getApplicationContext` | Returns the `ConfigurableApplicationContext` associated with this context. |
| `getClassLoader` | Returns the `ClassLoader` injected via `BeanClassLoaderAware`. |
| `getEnvironment` | Returns the `ConfigurableEnvironment` from the underlying `RedisConfiguration`. |
| `isEnabled` | Returns `true` when the Redis interceptor infrastructure is globally enabled |
| `getRedisTemplateBeanNames` | Finds and returns the `RedisTemplate` bean with the given name from the application context. |
| `getRedisConnectionFactoryBeanNames` | Returns the set of Spring bean names for all |
| `isCommandEventExposed` | Returns `true` if `io.microsphere.redis.spring.event.RedisCommandEvent` publishing |
| `getApplicationName` | Returns the application name from the underlying `RedisConfiguration`. |
| `getRedisConnectionInterceptors` | Returns the ordered list of `RedisConnectionInterceptor` beans registered in the context. |
| `getRedisCommandInterceptors` | Returns the ordered list of `RedisCommandInterceptor` beans registered in the context. |
| `get` | Retrieves the `RedisContext` bean from the given `BeanFactory`. |

### Method Details

#### `getRedisConfiguration`

```java
public RedisConfiguration getRedisConfiguration()
```

Returns the `RedisConfiguration` bean, resolving it lazily from the
`org.springframework.beans.factory.BeanFactory` on first access.

#### `getBeanFactory`

```java
public ConfigurableListableBeanFactory getBeanFactory()
```

Returns the `ConfigurableListableBeanFactory` associated with this context.

#### `getApplicationContext`

```java
public ConfigurableApplicationContext getApplicationContext()
```

Returns the `ConfigurableApplicationContext` associated with this context.

#### `getClassLoader`

```java
public ClassLoader getClassLoader()
```

Returns the `ClassLoader` injected via `BeanClassLoaderAware`.

#### `getEnvironment`

```java
public ConfigurableEnvironment getEnvironment()
```

Returns the `ConfigurableEnvironment` from the underlying `RedisConfiguration`.

#### `isEnabled`

```java
public boolean isEnabled()
```

Returns `true` when the Redis interceptor infrastructure is globally enabled
(controlled by the property `microsphere.redis.enabled`).

#### `getRedisTemplateBeanNames`

```java
public Set<String> getRedisTemplateBeanNames()
```

Finds and returns the `RedisTemplate` bean with the given name from the application context.

#### `getRedisConnectionFactoryBeanNames`

```java
public Set<String> getRedisConnectionFactoryBeanNames()
```

Returns the set of Spring bean names for all
`org.springframework.data.redis.connection.RedisConnectionFactory` beans discovered in the context.

#### `isCommandEventExposed`

```java
public boolean isCommandEventExposed()
```

Returns `true` if `io.microsphere.redis.spring.event.RedisCommandEvent` publishing
is enabled (controlled by `RedisConfiguration#isCommandEventExposed()`).

#### `getApplicationName`

```java
public String getApplicationName()
```

Returns the application name from the underlying `RedisConfiguration`.

#### `getRedisConnectionInterceptors`

```java
public List<RedisConnectionInterceptor> getRedisConnectionInterceptors()
```

Returns the ordered list of `RedisConnectionInterceptor` beans registered in the context.

#### `getRedisCommandInterceptors`

```java
public List<RedisCommandInterceptor> getRedisCommandInterceptors()
```

Returns the ordered list of `RedisCommandInterceptor` beans registered in the context.

#### `get`

```java
public static RedisContext get(BeanFactory beanFactory)
```

Retrieves the `RedisContext` bean from the given `BeanFactory`.

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
