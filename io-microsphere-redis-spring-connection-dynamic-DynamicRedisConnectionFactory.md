# DynamicRedisConnectionFactory

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.connection.dynamic` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/connection/dynamic/DynamicRedisConnectionFactory.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/connection/dynamic/DynamicRedisConnectionFactory.java)

## Overview

Dynamic `RedisConnectionFactory` Class

### Declaration

```java
public class DynamicRedisConnectionFactory implements RedisConnectionFactory, SmartInitializingSingleton,
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.11-SNAPSHOT`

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
    <artifactId>microsphere-redis-spring</artifactId>
    <version>${microsphere-redis.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-redis-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-redis#getting-started) guide.

### Import

```java
import io.microsphere.redis.spring.connection.dynamic.DynamicRedisConnectionFactory;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `switchTarget` | Default `RedisConnectionFactory` Bean name |
| `clearTarget` |  |
| `getTargetBeanName` |  |

### Method Details

#### `switchTarget`

```java
public static void switchTarget(String redisConnectionFactoryBeanName)
```

Default `RedisConnectionFactory` Bean name
/
public static final String DEFAULT_REDIS_CONNECTION_FACTORY_BEAN_NAME = "redisConnectionFactory";

private static final ThreadLocal beanNameHolder = new ThreadLocal<>();

private String beanName;

private ApplicationContext context;

private Map redisConnectionFactories;

private String defaultRedisConnectionFactoryBeanName = DEFAULT_REDIS_CONNECTION_FACTORY_BEAN_NAME;

private RedisConnectionFactory defaultRedisConnectionFactory;

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
