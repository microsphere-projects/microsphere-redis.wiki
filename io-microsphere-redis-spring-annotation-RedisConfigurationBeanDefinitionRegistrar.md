# RedisConfigurationBeanDefinitionRegistrar

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/annotation/RedisConfigurationBeanDefinitionRegistrar.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/annotation/RedisConfigurationBeanDefinitionRegistrar.java)

## Overview

`ImportBeanDefinitionRegistrar` implementation that programmatically registers the
`RedisConfiguration` bean and, when the Spring Cloud Environment is available,
also registers the `PropagatingRedisConfigurationPropertyChangedEventApplicationListener`.
This registrar is triggered by the `EnableRedisConfiguration` annotation via
its `Import` meta-annotation.

### Example Usage
<pre>`// Applied automatically when @EnableRedisConfiguration is present on a @Configuration class.
  // Manual registration (e.g. in tests):
  BeanDefinitionRegistry registry = ...; // e.g. GenericApplicationContext
  RedisConfigurationBeanDefinitionRegistrar registrar = new RedisConfigurationBeanDefinitionRegistrar();
  registrar.setBeanClassLoader(getClass().getClassLoader());
  registrar.registerBeanDefinitions(registry);
`</pre>

### Declaration

```java
class RedisConfigurationBeanDefinitionRegistrar implements ImportBeanDefinitionRegistrar, BeanClassLoaderAware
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
// Applied automatically when @EnableRedisConfiguration is present on a @Configuration class.
  // Manual registration (e.g. in tests):
  BeanDefinitionRegistry registry = ...; // e.g. GenericApplicationContext
  RedisConfigurationBeanDefinitionRegistrar registrar = new RedisConfigurationBeanDefinitionRegistrar();
  registrar.setBeanClassLoader(getClass().getClassLoader());
  registrar.registerBeanDefinitions(registry);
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
import io.microsphere.redis.spring.annotation.RedisConfigurationBeanDefinitionRegistrar;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `registerBeanDefinitions` |  |
| `registerBeanDefinitions` | Registers `RedisConfiguration` and, when a compatible Spring Cloud Environment is on the |
| `setBeanClassLoader` |  |

### Method Details

#### `registerBeanDefinitions`

```java
public void registerBeanDefinitions(BeanDefinitionRegistry registry)
```

Registers `RedisConfiguration` and, when a compatible Spring Cloud Environment is on the
classpath, the `PropagatingRedisConfigurationPropertyChangedEventApplicationListener`.

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
