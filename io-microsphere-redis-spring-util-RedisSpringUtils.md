# RedisSpringUtils

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/util/RedisSpringUtils.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/util/RedisSpringUtils.java)

## Overview

Utility class for the Microsphere Redis Spring integration.  Provides helper methods for:

  - Reading Redis-related configuration properties from the Spring `Environment`
  - Looking up `RedisTemplate` and `RedisConnectionFactory` beans in the
      application context
  - Finding `RedisCommandInterceptor` and `RedisConnectionInterceptor` beans
  - Resolving the set of `RedisTemplate` bean names to wrap


### Example Usage
<pre>`// Check if Redis interception is enabled
  boolean enabled = RedisSpringUtils.isMicrosphereRedisEnabled(environment);

  // Find all RedisTemplate bean names
  Set names = RedisSpringUtils.findRedisTemplateBeanNames(beanFactory);

  // Resolve the set of beans to wrap from config or annotation attributes
  Set toWrap = RedisSpringUtils.getWrappedRedisTemplateBeanNames(
          beanFactory, environment, "redisTemplate", "stringRedisTemplate");

  // Unwrap a proxy RedisConnection back to the real connection
  RedisConnection raw = RedisSpringUtils.getRawRedisConnection(proxiedConnection);
`</pre>

### Declaration

```java
public abstract class RedisSpringUtils implements Utils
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
// Check if Redis interception is enabled
  boolean enabled = RedisSpringUtils.isMicrosphereRedisEnabled(environment);

  // Find all RedisTemplate bean names
  Set<String> names = RedisSpringUtils.findRedisTemplateBeanNames(beanFactory);

  // Resolve the set of beans to wrap from config or annotation attributes
  Set<String> toWrap = RedisSpringUtils.getWrappedRedisTemplateBeanNames(
          beanFactory, environment, "redisTemplate", "stringRedisTemplate");

  // Unwrap a proxy RedisConnection back to the real connection
  RedisConnection raw = RedisSpringUtils.getRawRedisConnection(proxiedConnection);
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
import io.microsphere.redis.spring.util.RedisSpringUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getApplicationName` | Get the application name from the `Environment` |
| `isMicrosphereRedisEnabled` | Test Microsphere Redis enabled or not. |
| `isMicrosphereRedisCommandEventExposed` | Test Microsphere Redis Command Event exposed or not. |
| `isMicrosphereRedisInterceptorEnabled` | Test Microsphere Redis Interceptor enabled or not. |
| `getWrappedRedisTemplateBeanNames` | Get the wrapped RedisTemplate bean names from the Spring container. |
| `findRedisTemplateBeanNames` | Find the `RedisTemplate` bean |
| `findRedisConnectionFactoryBeanNames` | Find the bean names from the `BeanDefinition` of `RedisConnectionFactory` |
| `findRedisCommandInterceptors` | Find the `RedisCommandInterceptor` Beans from the `BeanFactory` |
| `findRedisConnectionInterceptors` | Find the `RedisConnectionInterceptor` Beans from the `BeanFactory` |
| `getRawRedisConnection` | Resolve the wrapped `RedisTemplate` Bean Names |
| `getBoolean` | Reads a boolean configuration property from the Spring `Environment`, logs the |

### Method Details

#### `getApplicationName`

```java
public static String getApplicationName(Environment environment)
```

Get the application name from the `Environment`

#### `isMicrosphereRedisCommandEventExposed`

```java
public static boolean isMicrosphereRedisCommandEventExposed(Environment environment)
```

Test Microsphere Redis Command Event exposed or not.

#### `getWrappedRedisTemplateBeanNames`

```java
public static Set<String> getWrappedRedisTemplateBeanNames(ConfigurableListableBeanFactory beanFactory,
                                                               Environment environment, String... wrapRedisTemplates)
```

Get the wrapped RedisTemplate bean names from the Spring container.

#### `findRedisConnectionFactoryBeanNames`

```java
public static Set<String> findRedisConnectionFactoryBeanNames(ConfigurableListableBeanFactory beanFactory)
```

Find the bean names from the `BeanDefinition` of `RedisConnectionFactory`

#### `findRedisCommandInterceptors`

```java
public static List<RedisCommandInterceptor> findRedisCommandInterceptors(ListableBeanFactory beanFactory)
```

Find the `RedisCommandInterceptor` Beans from the `BeanFactory`

#### `findRedisConnectionInterceptors`

```java
public static List<RedisConnectionInterceptor> findRedisConnectionInterceptors(ListableBeanFactory beanFactory)
```

Find the `RedisConnectionInterceptor` Beans from the `BeanFactory`

#### `getRawRedisConnection`

```java
public static RedisConnection getRawRedisConnection(@Nonnull RedisConnection redisConnection)
```

Resolve the wrapped `RedisTemplate` Bean Names

#### `getBoolean`

```java
public static boolean getBoolean(Environment environment, String propertyName, boolean defaultValue, String feature, String statusIfTrue)
```

Reads a boolean configuration property from the Spring `Environment`, logs the
resolved value, and returns it.

## See Also

- `Utils`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
