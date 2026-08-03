# RedisTemplateWrapperBeanPostProcessor

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.beans` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/beans/RedisTemplateWrapperBeanPostProcessor.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/beans/RedisTemplateWrapperBeanPostProcessor.java)

## Overview

`BeanPostProcessor` that replaces specific `RedisTemplate` and
`StringRedisTemplate` beans (identified by name) with intercepting wrapper
counterparts (`RedisTemplateWrapper` / `StringRedisTemplateWrapper`).
After creating the wrapper it applies all registered `WrapperProcessors`.



Registered by `io.microsphere.redis.spring.annotation.RedisInterceptorBeanDefinitionRegistrar`
when at least one template bean name is supplied to
`io.microsphere.redis.spring.annotation.EnableRedisInterceptor#wrapRedisTemplates()`.

### Example Usage
<pre>`// Applied automatically by @EnableRedisInterceptor; manual construction for tests:
  RedisTemplateWrapperBeanPostProcessor processor =
          new RedisTemplateWrapperBeanPostProcessor(Set.of("redisTemplate", "stringRedisTemplate"));

  Set wrappedNames = processor.getWrappedRedisTemplateBeanNames();
  // wrappedNames == {"redisTemplate", "stringRedisTemplate"`
}</pre>

### Declaration

```java
public class RedisTemplateWrapperBeanPostProcessor implements BeanPostProcessor, InitializingBean, ApplicationContextAware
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
// Applied automatically by @EnableRedisInterceptor; manual construction for tests:
  RedisTemplateWrapperBeanPostProcessor processor =
          new RedisTemplateWrapperBeanPostProcessor(Set.of("redisTemplate", "stringRedisTemplate"));

  Set<String> wrappedNames = processor.getWrappedRedisTemplateBeanNames();
  // wrappedNames == {"redisTemplate", "stringRedisTemplate"}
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
import io.microsphere.redis.spring.beans.RedisTemplateWrapperBeanPostProcessor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getWrappedRedisTemplateBeanNames` | Creates a processor that will wrap only the `RedisTemplate` beans whose names |

### Method Details

#### `getWrappedRedisTemplateBeanNames`

```java
public Set<String> getWrappedRedisTemplateBeanNames()
```

Creates a processor that will wrap only the `RedisTemplate` beans whose names
are contained in the given collection.

## See Also

- `RedisTemplateWrapper`
- `StringRedisTemplateWrapper`
- `BeanPostProcessor`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
