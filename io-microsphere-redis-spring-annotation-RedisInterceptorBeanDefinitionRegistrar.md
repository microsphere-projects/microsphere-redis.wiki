# RedisInterceptorBeanDefinitionRegistrar

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/annotation/RedisInterceptorBeanDefinitionRegistrar.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/annotation/RedisInterceptorBeanDefinitionRegistrar.java)

## Overview

`ImportBeanDefinitionRegistrar` implementation that processes the attributes of
`EnableRedisInterceptor` and registers the appropriate interceptor infrastructure beans:

  - `io.microsphere.redis.spring.beans.RedisTemplateWrapperBeanPostProcessor` when
      specific `org.springframework.data.redis.core.RedisTemplate` bean names are specified
  - `io.microsphere.redis.spring.beans.RedisConnectionFactoryProxyBeanPostProcessor` when
      no template bean names are provided (intercepts all connections)
  - `io.microsphere.redis.spring.beans.WrapperProcessors` for wrapper chain management
  - `io.microsphere.redis.spring.interceptor.EventPublishingRedisCommandInterceptor` when
      `exposeCommandEvent = true`


### Example Usage
<pre>`// Triggered automatically by @EnableRedisInterceptor.
  // Direct usage in tests:
  RedisInterceptorBeanDefinitionRegistrar registrar = new RedisInterceptorBeanDefinitionRegistrar();
  registrar.setEnvironment(environment);
  registrar.registerBeanDefinitions(
      Set.of("redisTemplate"), // wrapRedisTemplateBeanNames
      true,                    // exposedCommandEvent
      registry
  );
`</pre>

### Declaration

```java
class RedisInterceptorBeanDefinitionRegistrar extends BeanCapableImportCandidate implements ImportBeanDefinitionRegistrar
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.7-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// Triggered automatically by @EnableRedisInterceptor.
  // Direct usage in tests:
  RedisInterceptorBeanDefinitionRegistrar registrar = new RedisInterceptorBeanDefinitionRegistrar();
  registrar.setEnvironment(environment);
  registrar.registerBeanDefinitions(
      Set.of("redisTemplate"), // wrapRedisTemplateBeanNames
      true,                    // exposedCommandEvent
      registry
  );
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
import io.microsphere.redis.spring.annotation.RedisInterceptorBeanDefinitionRegistrar;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `registerBeanDefinitions` |  |
| `registerBeanDefinitions` | Registers the interceptor infrastructure beans based on resolved template bean names and the |

### Method Details

#### `registerBeanDefinitions`

```java
public void registerBeanDefinitions(Set<String> wrappedRedisTemplateBeanNames, boolean exposedCommandEvent,
                                        BeanSource[] sources, BeanDefinitionRegistry registry)
```

Registers the interceptor infrastructure beans based on resolved template bean names and the
command-event exposure flag.

## See Also

- `EnableRedisInterceptor`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
