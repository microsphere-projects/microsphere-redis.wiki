# WrapperProcessors

**Type:** `Class` | **Module:** `microsphere-redis-spring` | **Package:** `io.microsphere.redis.spring.beans` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/beans/WrapperProcessors.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring/src/main/java/io/microsphere/redis/spring/beans/WrapperProcessors.java)

## Overview

Composite registry of all `WrapperProcessor` beans available in the Spring
`org.springframework.beans.factory.BeanFactory`. On initialisation it discovers
every `WrapperProcessor` bean and builds an internal map from the wrapper type
(the first generic argument) to the ordered list of matching processor bean names.

### Example Usage
<pre>`// Retrieve from the application context via the canonical bean name
  WrapperProcessors wrapperProcessors = WrapperProcessors.get(applicationContext);

  // Apply all registered processors for a RedisTemplateWrapper
  RedisTemplateWrapper wrapper = new RedisTemplateWrapper("redisTemplate", delegate, redisContext);
  wrapper = wrapperProcessors.process(wrapper);
`</pre>

### Declaration

```java
public class WrapperProcessors implements InitializingBean, BeanFactoryAware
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

## Examples

```java
// Retrieve from the application context via the canonical bean name
  WrapperProcessors wrapperProcessors = WrapperProcessors.get(applicationContext);

  // Apply all registered processors for a RedisTemplateWrapper
  RedisTemplateWrapper wrapper = new RedisTemplateWrapper("redisTemplate", delegate, redisContext);
  wrapper = wrapperProcessors.process(wrapper);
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
import io.microsphere.redis.spring.beans.WrapperProcessors;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `process` | Applies all registered `WrapperProcessor` instances whose wrapper type matches the |
| `setBeanFactory` |  |
| `afterPropertiesSet` |  |
| `get` | Retrieves the singleton `WrapperProcessors` bean from the given |

### Method Details

#### `process`

```java
public <W extends Wrapper> W process(W wrapper)
```

Applies all registered `WrapperProcessor` instances whose wrapper type matches the
runtime type of `wrapper`, in annotation-order, and returns the (potentially
replaced) wrapper.

#### `get`

```java
public static WrapperProcessors get(BeanFactory beanFactory)
```

Retrieves the singleton `WrapperProcessors` bean from the given
`BeanFactory` using the canonical `#BEAN_NAME`.

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
