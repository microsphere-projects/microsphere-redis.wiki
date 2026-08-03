# RedisConnectionFactoryProxyBeanPostProcessor

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.beans` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/beans/RedisConnectionFactoryProxyBeanPostProcessor.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/beans/RedisConnectionFactoryProxyBeanPostProcessor.java)

## Overview

`BeanPostProcessor` that wraps every `RedisConnectionFactory` bean in an AOP proxy
so that each call to `RedisConnectionFactory#getConnection()` returns a JDK dynamic proxy
that implements both `RedisConnection` and `DelegatingWrapper`.  The proxy delegates
all calls to an `InterceptingRedisConnectionInvocationHandler`, enabling transparent
interception of Redis commands.



Registered by `io.microsphere.redis.spring.annotation.RedisInterceptorBeanDefinitionRegistrar`
when no explicit `org.springframework.data.redis.core.RedisTemplate` bean names are specified
via `io.microsphere.redis.spring.annotation.EnableRedisInterceptor#wrapRedisTemplates()`.

### Example Usage
<pre>`// Registered automatically by @EnableRedisInterceptor when wrapRedisTemplates is empty.
  // Manual registration in a BeanFactory:
  ConfigurableBeanFactory beanFactory = ...;
  beanFactory.addBeanPostProcessor(new RedisConnectionFactoryProxyBeanPostProcessor(beanFactory));

  // Retrieve the raw (pre-proxy) RedisConnectionFactory for a bean named "redisConnectionFactory"
  RedisConnectionFactory raw =
      RedisConnectionFactoryProxyBeanPostProcessor.getRawRedisConnectionFactory(beanFactory, "redisConnectionFactory");
`</pre>

### Declaration

```java
public class RedisConnectionFactoryProxyBeanPostProcessor extends GenericBeanPostProcessorAdapter<RedisConnectionFactory>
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
// Registered automatically by @EnableRedisInterceptor when wrapRedisTemplates is empty.
  // Manual registration in a BeanFactory:
  ConfigurableBeanFactory beanFactory = ...;
  beanFactory.addBeanPostProcessor(new RedisConnectionFactoryProxyBeanPostProcessor(beanFactory));

  // Retrieve the raw (pre-proxy) RedisConnectionFactory for a bean named "redisConnectionFactory"
  RedisConnectionFactory raw =
      RedisConnectionFactoryProxyBeanPostProcessor.getRawRedisConnectionFactory(beanFactory, "redisConnectionFactory");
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
import io.microsphere.redis.spring.beans.RedisConnectionFactoryProxyBeanPostProcessor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `newProxyRedisConnection` | Creates a new `RedisConnectionFactoryProxyBeanPostProcessor` bound to the given bean factory. |
| `getRawRedisConnectionFactory` | Retrieves the original (pre-proxy) `RedisConnectionFactory` for the given bean name. |

### Method Details

#### `newProxyRedisConnection`

```java
public static RedisConnection newProxyRedisConnection(RedisConnection connection, RedisContext redisContext,
                                                          Object sourceBean, String sourceBeanName)
```

Creates a new `RedisConnectionFactoryProxyBeanPostProcessor` bound to the given bean factory.

#### `getRawRedisConnectionFactory`

```java
public static RedisConnectionFactory getRawRedisConnectionFactory(ConfigurableBeanFactory beanFactory, String beanName)
```

Retrieves the original (pre-proxy) `RedisConnectionFactory` for the given bean name.
Falls back to resolving the bean from the factory if the attribute was never stored.

## See Also

- `RedisConnectionFactory`
- `ReactiveRedisConnectionFactory`
- `RedisConnection`
- `DelegatingWrapper`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
