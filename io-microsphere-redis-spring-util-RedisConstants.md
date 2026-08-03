# RedisConstants

**Type:** `Interface` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/util/RedisConstants.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/util/RedisConstants.java)

## Overview

Constants interface for the Microsphere Redis Spring integration, grouping all
configuration property names, their default values, and well-known Spring bean names.

### Example Usage
<pre>`// Check whether Microsphere Redis is enabled via the environment
  boolean enabled = environment.getProperty(
          RedisConstants.MICROSPHERE_REDIS_ENABLED_PROPERTY_NAME, Boolean.class,
          RedisConstants.DEFAULT_MICROSPHERE_REDIS_ENABLED);

  // Resolve the standard RedisTemplate bean
  RedisTemplate template = beanFactory.getBean(
          RedisConstants.REDIS_TEMPLATE_BEAN_NAME, RedisTemplate.class);
`</pre>

### Declaration

```java
public interface RedisConstants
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
// Check whether Microsphere Redis is enabled via the environment
  boolean enabled = environment.getProperty(
          RedisConstants.MICROSPHERE_REDIS_ENABLED_PROPERTY_NAME, Boolean.class,
          RedisConstants.DEFAULT_MICROSPHERE_REDIS_ENABLED);

  // Resolve the standard RedisTemplate bean
  RedisTemplate<?, ?> template = beanFactory.getBean(
          RedisConstants.REDIS_TEMPLATE_BEAN_NAME, RedisTemplate.class);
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
import io.microsphere.redis.spring.util.RedisConstants;
```

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
