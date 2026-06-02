# PropagatingRedisConfigurationPropertyChangedEventApplicationListener

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.event` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/event/PropagatingRedisConfigurationPropertyChangedEventApplicationListener.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/event/PropagatingRedisConfigurationPropertyChangedEventApplicationListener.java)

## Overview

Spring `SmartApplicationListener` that listens for
`EnvironmentChangeEvent`s (from Spring Cloud) and republishes
the changed property names as a `RedisConfigurationPropertyChangedEvent` on the application
context, filtered to properties whose names start with the prefix
`microsphere.redis.`.



Only registered when Spring Cloud's `EnvironmentChangeEvent` class is available on the
classpath (checked via `#supports(ClassLoader)`).

### Example Usage
<pre>{@code
  // Automatically registered by RedisConfigurationBeanDefinitionRegistrar when supported.
  // Can be checked at configuration time:
  boolean supported = PropagatingRedisConfigurationPropertyChangedEventApplicationListener
          .supports(getClass().getClassLoader());

  // Listening for the propagated event:

### Declaration

```java
public class PropagatingRedisConfigurationPropertyChangedEventApplicationListener implements SmartApplicationListener, BeanClassLoaderAware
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
// Automatically registered by RedisConfigurationBeanDefinitionRegistrar when supported.
  // Can be checked at configuration time:
  boolean supported = PropagatingRedisConfigurationPropertyChangedEventApplicationListener
          .supports(getClass().getClassLoader());

  // Listening for the propagated event:
  @Component
  public class MyListener implements ApplicationListener<RedisConfigurationPropertyChangedEvent> {
      public void onApplicationEvent(RedisConfigurationPropertyChangedEvent event) {
          System.out.println("Changed Redis properties: " + event.getPropertyNames());
      }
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
import io.microsphere.redis.spring.event.PropagatingRedisConfigurationPropertyChangedEventApplicationListener;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `supports` | Creates a listener that re-publishes Redis-property-change events onto the given context. |

### Method Details

#### `supports`

```java
public static boolean supports(ClassLoader classLoader)
```

Creates a listener that re-publishes Redis-property-change events onto the given context.

## See Also

- `RedisConfigurationPropertyChangedEvent`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
