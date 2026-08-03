# RedisConfigurationPropertyChangedEvent

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.event` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/event/RedisConfigurationPropertyChangedEvent.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/event/RedisConfigurationPropertyChangedEvent.java)

## Overview

Spring `ApplicationContextEvent` fired when one or more Microsphere Redis configuration
properties (prefixed with `microsphere.redis.`) have changed at runtime, typically as
a result of a Spring Cloud `org.springframework.cloud.context.environment.EnvironmentChangeEvent`.

### Example Usage
<pre>{@code
  // Listen for Redis configuration changes:

### Declaration

```java
public class RedisConfigurationPropertyChangedEvent extends ApplicationContextEvent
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
// Listen for Redis configuration changes:
  @Component
  public class MyRedisConfigListener
          implements ApplicationListener<RedisConfigurationPropertyChangedEvent> {

      @Override
      public void onApplicationEvent(RedisConfigurationPropertyChangedEvent event) {
          if (event.hasProperty("microsphere.redis.enabled")) {
              boolean enabled = event.getRedisConfiguration().isEnabled();
              System.out.println("Redis interceptor enabled: " + enabled);
          }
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
import io.microsphere.redis.spring.event.RedisConfigurationPropertyChangedEvent;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getEnvironment` | Creates a new `RedisConfigurationPropertyChangedEvent`. |
| `getPropertyNames` | Returns the set of Microsphere Redis property names that changed. |
| `hasProperty` | Returns `true` if the given property name is among the changed properties. |
| `getRedisConfiguration` | Retrieves the `RedisConfiguration` bean from the event's application context source. |

### Method Details

#### `getEnvironment`

```java
public Environment getEnvironment()
```

Creates a new `RedisConfigurationPropertyChangedEvent`.

#### `getPropertyNames`

```java
public Set<String> getPropertyNames()
```

Returns the set of Microsphere Redis property names that changed.

#### `hasProperty`

```java
public boolean hasProperty(String propertyName)
```

Returns `true` if the given property name is among the changed properties.

#### `getRedisConfiguration`

```java
public RedisConfiguration getRedisConfiguration()
```

Retrieves the `RedisConfiguration` bean from the event's application context source.

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
