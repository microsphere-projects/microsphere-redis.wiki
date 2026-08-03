# RedisTemplateWrapper

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.beans` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/beans/RedisTemplateWrapper.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/beans/RedisTemplateWrapper.java)

## Overview

A transparent `RedisTemplate` subclass that intercepts every Redis connection by wrapping
it in a JDK-proxy created by
`RedisConnectionFactoryProxyBeanPostProcessor#newProxyRedisConnection`.
Interception is only active when `RedisContext#isEnabled()` returns `true`.

### Example Usage
<pre>`// Typically created by RedisTemplateWrapperBeanPostProcessor, but can be instantiated directly:
  RedisTemplate delegate = applicationContext.getBean("redisTemplate", RedisTemplate.class);
  RedisContext redisContext = applicationContext.getBean(RedisContext.BEAN_NAME, RedisContext.class);
  RedisTemplateWrapper wrapper =
          new RedisTemplateWrapper<>("redisTemplate", delegate, redisContext);

  // Use the wrapper exactly like a regular RedisTemplate
  wrapper.opsForValue().set("key", "value");
`</pre>

### Declaration

```java
public class RedisTemplateWrapper<K, V> extends RedisTemplate<K, V> implements DelegatingWrapper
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
// Typically created by RedisTemplateWrapperBeanPostProcessor, but can be instantiated directly:
  RedisTemplate<String, Object> delegate = applicationContext.getBean("redisTemplate", RedisTemplate.class);
  RedisContext redisContext = applicationContext.getBean(RedisContext.BEAN_NAME, RedisContext.class);
  RedisTemplateWrapper<String, Object> wrapper =
          new RedisTemplateWrapper<>("redisTemplate", delegate, redisContext);

  // Use the wrapper exactly like a regular RedisTemplate
  wrapper.opsForValue().set("key", "value");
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
import io.microsphere.redis.spring.beans.RedisTemplateWrapper;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `isEnabled` | Creates a new `RedisTemplateWrapper` that delegates all operations to the given |
| `getBeanName` | Returns the Spring bean name under which the wrapped `RedisTemplate` is registered. |
| `getRedisContext` | Returns the `RedisContext` associated with this wrapper. |
| `getDelegate` |  |

### Method Details

#### `isEnabled`

```java
public boolean isEnabled()
```

Creates a new `RedisTemplateWrapper` that delegates all operations to the given
`delegate` template and copies its configuration (connection factory, serializers, etc.).

#### `getBeanName`

```java
public String getBeanName()
```

Returns the Spring bean name under which the wrapped `RedisTemplate` is registered.

#### `getRedisContext`

```java
public RedisContext getRedisContext()
```

Returns the `RedisContext` associated with this wrapper.

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
