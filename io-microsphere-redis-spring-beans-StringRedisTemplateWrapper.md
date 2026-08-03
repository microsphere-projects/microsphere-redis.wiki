# StringRedisTemplateWrapper

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.beans` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/beans/StringRedisTemplateWrapper.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/beans/StringRedisTemplateWrapper.java)

## Overview

A transparent `StringRedisTemplate` subclass that intercepts every Redis connection by wrapping
it in a JDK-proxy created by
`RedisConnectionFactoryProxyBeanPostProcessor#newProxyRedisConnection`.
Interception is only active when `RedisContext#isEnabled()` returns `true`.
All configuration (serializers, connection factory, etc.) is copied from the delegate template.

### Example Usage
<pre>`// Typically created by RedisTemplateWrapperBeanPostProcessor, but can be instantiated directly:
  StringRedisTemplate delegate = applicationContext.getBean(StringRedisTemplate.class);
  RedisContext redisContext = applicationContext.getBean(RedisContext.BEAN_NAME, RedisContext.class);
  StringRedisTemplateWrapper wrapper =
          new StringRedisTemplateWrapper("stringRedisTemplate", delegate, redisContext);

  // Use the wrapper exactly like a regular StringRedisTemplate
  wrapper.opsForValue().set("key", "value");
`</pre>

### Declaration

```java
public class StringRedisTemplateWrapper extends StringRedisTemplate implements DelegatingWrapper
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
  StringRedisTemplate delegate = applicationContext.getBean(StringRedisTemplate.class);
  RedisContext redisContext = applicationContext.getBean(RedisContext.BEAN_NAME, RedisContext.class);
  StringRedisTemplateWrapper wrapper =
          new StringRedisTemplateWrapper("stringRedisTemplate", delegate, redisContext);

  // Use the wrapper exactly like a regular StringRedisTemplate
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
import io.microsphere.redis.spring.beans.StringRedisTemplateWrapper;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `isEnabled` | Creates a new `StringRedisTemplateWrapper` that delegates all operations to the given |
| `getRedisContext` | Returns the `RedisContext` associated with this wrapper. |
| `getDelegate` | {@inheritDoc} |
| `getBeanName` | Returns the Spring bean name under which the wrapped `StringRedisTemplate` is registered. |

### Method Details

#### `isEnabled`

```java
public boolean isEnabled()
```

Creates a new `StringRedisTemplateWrapper` that delegates all operations to the given
`delegate` and copies its configuration (connection factory, serializers, etc.).

#### `getRedisContext`

```java
public RedisContext getRedisContext()
```

Returns the `RedisContext` associated with this wrapper.

#### `getDelegate`

```java
public Object getDelegate()
```

{@inheritDoc}
Returns the wrapped `StringRedisTemplate` delegate.

#### `getBeanName`

```java
public String getBeanName()
```

Returns the Spring bean name under which the wrapped `StringRedisTemplate` is registered.

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
