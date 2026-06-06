# RedisAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-redis-spring-boot` | **Package:** `io.microsphere.redis.spring.boot.autoconfigure` | **Since:** `1.0.0`

> **Source:** [`microsphere-redis-spring-boot/src/main/java/io/microsphere/redis/spring/boot/autoconfigure/RedisAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-redis/blob/main/microsphere-redis-spring-boot/src/main/java/io/microsphere/redis/spring/boot/autoconfigure/RedisAutoConfiguration.java)

## Overview

Microsphere Redis Auto Configuration.



This configuration class is activated when Redis is available in the application context.
It is configured to run after Spring Boot's default `RedisAutoConfiguration` to allow
for custom overrides or extensions of the default Redis setup.


### Example Usage
<pre>{@code
// In your Spring Boot application, simply include this starter in your dependencies.
// The auto-configuration will automatically set up Redis beans if Redis is available.

### Declaration

```java
public class RedisAutoConfiguration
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
// In your Spring Boot application, simply include this starter in your dependencies.
// The auto-configuration will automatically set up Redis beans if Redis is available.

@SpringBootApplication
public class MyApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-redis-spring-boot</artifactId>
    <version>${microsphere-redis.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-redis-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-redis#getting-started) guide.

### Import

```java
import io.microsphere.redis.spring.boot.autoconfigure.RedisAutoConfiguration;
```

## See Also

- `RedisInitializer`
- `EnableRedisInterceptor`

---

*This documentation was auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis).*
