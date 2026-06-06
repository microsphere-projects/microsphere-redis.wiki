# RedisInitializer

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.context` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/context/RedisInitializer.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/context/RedisInitializer.java)

## Overview

Spring `ApplicationContextInitializer` that bootstraps the Microsphere Redis module
during application context initialization.  It loads all `RedisModuleInitializer`
implementations via `org.springframework.core.io.support.SpringFactoriesLoader`,
sorts them by `org.springframework.core.Ordered` precedence, and calls
`RedisModuleInitializer#initialize(ConfigurableApplicationContext, org.springframework.beans.factory.support.BeanDefinitionRegistry)`
on each one that `RedisModuleInitializer#supports supports` the current context.



Bootstrap contexts (detected by the presence of a Bootstrap property source) and contexts where
Microsphere Redis is disabled are skipped.

### Example Usage
<pre>`// Registered automatically via spring.factories / META-INF/spring/...factories:
  // org.springframework.context.ApplicationContextInitializer=\
  //   io.microsphere.redis.spring.context.RedisInitializer

  // Manual registration for tests:
  SpringApplication app = new SpringApplication(MyApp.class);
  app.addInitializers(new RedisInitializer());
  app.run(args);
`</pre>

### Declaration

```java
public class RedisInitializer implements ApplicationContextInitializer<ConfigurableApplicationContext>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.9-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// Registered automatically via spring.factories / META-INF/spring/...factories:
  // org.springframework.context.ApplicationContextInitializer=\
  //   io.microsphere.redis.spring.context.RedisInitializer

  // Manual registration for tests:
  SpringApplication app = new SpringApplication(MyApp.class);
  app.addInitializers(new RedisInitializer());
  app.run(args);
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
import io.microsphere.redis.spring.context.RedisInitializer;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `initialize` |  |

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
