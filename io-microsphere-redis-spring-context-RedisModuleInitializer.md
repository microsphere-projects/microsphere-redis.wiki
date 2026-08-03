# RedisModuleInitializer

**Type:** `Interface` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.context` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/context/RedisModuleInitializer.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/context/RedisModuleInitializer.java)

## Overview

SPI interface for Microsphere Redis module initializers discovered and invoked by
`RedisInitializer` during application context initialization.  Implementations
are loaded via `org.springframework.core.io.support.SpringFactoriesLoader` and
sorted by `Ordered` precedence before being conditionally applied.

### Example Usage
<pre>`// Implement a custom module initializer (registered via spring.factories):
  public class MyRedisModuleInitializer implements RedisModuleInitializer {

      public boolean supports(ConfigurableApplicationContext context, BeanDefinitionRegistry registry) {
          return context.getEnvironment().getProperty("my.redis.module.enabled", boolean.class, false);
      `

      public void initialize(ConfigurableApplicationContext context, BeanDefinitionRegistry registry) {
          BeanRegistrar.registerBeanDefinition(registry, MyRedisBeanProcessor.class);
      }

      public int getOrder() { return Ordered.LOWEST_PRECEDENCE; }
  }
}</pre>

### Declaration

```java
public interface RedisModuleInitializer extends Ordered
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
// Implement a custom module initializer (registered via spring.factories):
  public class MyRedisModuleInitializer implements RedisModuleInitializer {

      public boolean supports(ConfigurableApplicationContext context, BeanDefinitionRegistry registry) {
          return context.getEnvironment().getProperty("my.redis.module.enabled", boolean.class, false);
      }

      public void initialize(ConfigurableApplicationContext context, BeanDefinitionRegistry registry) {
          BeanRegistrar.registerBeanDefinition(registry, MyRedisBeanProcessor.class);
      }

      public int getOrder() { return Ordered.LOWEST_PRECEDENCE; }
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
import io.microsphere.redis.spring.context.RedisModuleInitializer;
```

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
