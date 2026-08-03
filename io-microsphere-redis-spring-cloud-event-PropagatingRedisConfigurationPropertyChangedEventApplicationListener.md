# PropagatingRedisConfigurationPropertyChangedEventApplicationListener

**Type:** `Class` | **Module:** `microsphere-redis-spring-cloud` | **Package:** `io.microsphere.redis.spring.cloud.event` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring-cloud/src/main/java/io/microsphere/redis/spring/cloud/event/PropagatingRedisConfigurationPropertyChangedEventApplicationListener.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring-cloud/src/main/java/io/microsphere/redis/spring/cloud/event/PropagatingRedisConfigurationPropertyChangedEventApplicationListener.java)

## Overview

Spring `ApplicationListener` that listens for `EnvironmentChangeEvent`s (from Spring Cloud) and
republishes the changed property names as a `RedisConfigurationPropertyChangedEvent` on the application
context, filtered to properties whose names start with the prefix `microsphere.redis.`.

### Declaration

```java
public class PropagatingRedisConfigurationPropertyChangedEventApplicationListener implements ApplicationListener<EnvironmentChangeEvent>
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

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-redis-spring-cloud</artifactId>
    <version>${microsphere-redis.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-redis-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-redis#getting-started) guide.

### Import

```java
import io.microsphere.redis.spring.cloud.event.PropagatingRedisConfigurationPropertyChangedEventApplicationListener;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `onApplicationEvent` |  |

## See Also

- `RedisConfigurationPropertyChangedEvent`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
