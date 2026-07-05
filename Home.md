# Microsphere Redis - API Documentation

Welcome to the **Microsphere Redis** wiki! This documentation is auto-generated from the project source code and provides detailed information about each Java component.

## Project Information

- **Current Version:** `0.2.11-SNAPSHOT`
- **Java Compatibility:** Java 17, Java 21, Java 25
- **License:** Apache License 2.0
- **Repository:** [microsphere-projects/microsphere-redis](https://github.com/microsphere-projects/microsphere-redis)

## Modules

### microsphere-redis-core

**`io.microsphere.redis.metadata`**

- 📦 [MethodInfo](io-microsphere-redis-metadata-MethodInfo) - Class - Since 1.0.0
- 📦 [MethodMetadata](io-microsphere-redis-metadata-MethodMetadata) - Class - Since 1.0.0
- 📦 [Parameter](io-microsphere-redis-metadata-Parameter) - Class - Since 1.0.0
- 📦 [ParameterMetadata](io-microsphere-redis-metadata-ParameterMetadata) - Class - Since 1.0.0
- 📦 [RedisMetadata](io-microsphere-redis-metadata-RedisMetadata) - Class - Since 1.0.0
- 🔌 [RedisMetadataLoader](io-microsphere-redis-metadata-RedisMetadataLoader) - Interface - Since 1.0.0

**`io.microsphere.redis.util`**

- 📦 [RedisCommandUtils](io-microsphere-redis-util-RedisCommandUtils) - Class - Since 1.0.0
- 📦 [RedisUtils](io-microsphere-redis-util-RedisUtils) - Class - Since 1.0.0
- 📦 [ValueHolder](io-microsphere-redis-util-ValueHolder) - Class - Since 1.0.0

### microsphere-redis-generator

**`io.microsphere.redis.generator.doclet`**

- 📦 [SpringDataRedisMetadataGenerationDoclet](io-microsphere-redis-generator-doclet-SpringDataRedisMetadataGenerationDoclet) - Class - Since 1.0.0
- 📦 [StandardOption](io-microsphere-redis-generator-doclet-StandardOption) - Class - Since 1.0.0

**`io.microsphere.redis.generator.doclet.logging`**

- 📦 [ReporterLoggerAdapter](io-microsphere-redis-generator-doclet-logging-ReporterLoggerAdapter) - Class - Since 1.0.0

**`io.microsphere.redis.generator.metadata`**

- 📦 [SpringDataRedisMetadataGenerator](io-microsphere-redis-generator-metadata-SpringDataRedisMetadataGenerator) - Class - Since 1.0.0

### microsphere-redis-replicator-spring

**`io.microsphere.redis.replicator.spring`**

- 📦 [RedisCommandReplicator](io-microsphere-redis-replicator-spring-RedisCommandReplicator) - Class - Since 1.0.0
- 📦 [RedisReplicatorInitializer](io-microsphere-redis-replicator-spring-RedisReplicatorInitializer) - Class - Since 1.0.0
- 🔌 [RedisReplicatorModuleInitializer](io-microsphere-redis-replicator-spring-RedisReplicatorModuleInitializer) - Interface - Since 1.0.0

**`io.microsphere.redis.replicator.spring.config`**

- 📦 [RedisReplicatorConfiguration](io-microsphere-redis-replicator-spring-config-RedisReplicatorConfiguration) - Class - Since 1.0.0

**`io.microsphere.redis.replicator.spring.event`**

- 📦 [RedisCommandReplicatedEvent](io-microsphere-redis-replicator-spring-event-RedisCommandReplicatedEvent) - Class - Since 1.0.0

**`io.microsphere.redis.replicator.spring.kafka`**

- 📦 [KafkaRedisReplicatorConfiguration](io-microsphere-redis-replicator-spring-kafka-KafkaRedisReplicatorConfiguration) - Class - Since 1.0.0
- 📦 [KafkaRedisReplicatorModuleInitializer](io-microsphere-redis-replicator-spring-kafka-KafkaRedisReplicatorModuleInitializer) - Class - Since 1.0.0

**`io.microsphere.redis.replicator.spring.kafka.consumer`**

- 📦 [KafkaConsumerRedisReplicatorConfiguration](io-microsphere-redis-replicator-spring-kafka-consumer-KafkaConsumerRedisReplicatorConfiguration) - Class - Since 1.0.0

**`io.microsphere.redis.replicator.spring.kafka.producer`**

- 📦 [KafkaProducerRedisCommandEventListener](io-microsphere-redis-replicator-spring-kafka-producer-KafkaProducerRedisCommandEventListener) - Class - Since 1.0.0
- 📦 [KafkaProducerRedisReplicatorConfiguration](io-microsphere-redis-replicator-spring-kafka-producer-KafkaProducerRedisReplicatorConfiguration) - Class - Since 1.0.0
- 🔌 [RedisComandEventPartitioner](io-microsphere-redis-replicator-spring-kafka-producer-RedisComandEventPartitioner) - Interface - Since 1.0.0

### microsphere-redis-spring

**`io.microsphere.redis.spring.annotation`**

- 🏷️ [EnableRedisConfiguration](io-microsphere-redis-spring-annotation-EnableRedisConfiguration) - Annotation - Since 1.0.0
- 🏷️ [EnableRedisContext](io-microsphere-redis-spring-annotation-EnableRedisContext) - Annotation - Since 1.0.0
- 🏷️ [EnableRedisInterceptor](io-microsphere-redis-spring-annotation-EnableRedisInterceptor) - Annotation - Since 1.0.0
- 📦 [RedisConfigurationBeanDefinitionRegistrar](io-microsphere-redis-spring-annotation-RedisConfigurationBeanDefinitionRegistrar) - Class - Since 1.0.0
- 📦 [RedisContextBeanDefinitionRegistrar](io-microsphere-redis-spring-annotation-RedisContextBeanDefinitionRegistrar) - Class - Since 1.0.0
- 📦 [RedisInterceptorBeanDefinitionRegistrar](io-microsphere-redis-spring-annotation-RedisInterceptorBeanDefinitionRegistrar) - Class - Since 1.0.0

**`io.microsphere.redis.spring.beans`**

- 📦 [HoldingValueRedisTemplateWrapperProcessor](io-microsphere-redis-spring-beans-HoldingValueRedisTemplateWrapperProcessor) - Class - Since 1.0.0
- 📦 [HoldingValueStringRedisTemplateWrapperProcessor](io-microsphere-redis-spring-beans-HoldingValueStringRedisTemplateWrapperProcessor) - Class - Since 1.0.0
- 📦 [RedisConnectionFactoryProxyBeanPostProcessor](io-microsphere-redis-spring-beans-RedisConnectionFactoryProxyBeanPostProcessor) - Class - Since 1.0.0
- 📦 [RedisTemplateWrapper](io-microsphere-redis-spring-beans-RedisTemplateWrapper) - Class - Since 1.0.0
- 📦 [RedisTemplateWrapperBeanPostProcessor](io-microsphere-redis-spring-beans-RedisTemplateWrapperBeanPostProcessor) - Class - Since 1.0.0
- 📦 [StringRedisTemplateWrapper](io-microsphere-redis-spring-beans-StringRedisTemplateWrapper) - Class - Since 1.0.0
- 📦 [WrapperProcessors](io-microsphere-redis-spring-beans-WrapperProcessors) - Class - Since 1.0.0

**`io.microsphere.redis.spring.config`**

- 📦 [RedisConfiguration](io-microsphere-redis-spring-config-RedisConfiguration) - Class - Since 1.0.0

**`io.microsphere.redis.spring.connection.dynamic`**

- 📦 [DynamicRedisConnectionFactory](io-microsphere-redis-spring-connection-dynamic-DynamicRedisConnectionFactory) - Class - Since 1.0.0

**`io.microsphere.redis.spring.connection.dynamic.web`**

- 📦 [DynamicRedisConnectionFactoryCleanerListener](io-microsphere-redis-spring-connection-dynamic-web-DynamicRedisConnectionFactoryCleanerListener) - Class - Since 1.0.0

**`io.microsphere.redis.spring.context`**

- 📦 [RedisContext](io-microsphere-redis-spring-context-RedisContext) - Class - Since 1.0.0
- 📦 [RedisInitializer](io-microsphere-redis-spring-context-RedisInitializer) - Class - Since 1.0.0
- 📦 [RedisInterceptorModuleInitializer](io-microsphere-redis-spring-context-RedisInterceptorModuleInitializer) - Class - Since 1.0.0
- 🔌 [RedisModuleInitializer](io-microsphere-redis-spring-context-RedisModuleInitializer) - Interface - Since 1.0.0

**`io.microsphere.redis.spring.event`**

- 📦 [RedisCommandEvent](io-microsphere-redis-spring-event-RedisCommandEvent) - Class - Since 1.0.0
- 📦 [RedisConfigurationPropertyChangedEvent](io-microsphere-redis-spring-event-RedisConfigurationPropertyChangedEvent) - Class - Since 1.0.0
- 📦 [RedisOperationEvent](io-microsphere-redis-spring-event-RedisOperationEvent) - Class - Since 1.0.0

**`io.microsphere.redis.spring.interceptor`**

- 📦 [EventPublishingRedisCommandInterceptor](io-microsphere-redis-spring-interceptor-EventPublishingRedisCommandInterceptor) - Class - Since 1.0.0
- 📦 [InterceptingRedisConnectionInvocationHandler](io-microsphere-redis-spring-interceptor-InterceptingRedisConnectionInvocationHandler) - Class - Since 1.0.0
- 🔌 [RedisCommandInterceptor](io-microsphere-redis-spring-interceptor-RedisCommandInterceptor) - Interface - Since 1.0.0
- 🔌 [RedisConnectionInterceptor](io-microsphere-redis-spring-interceptor-RedisConnectionInterceptor) - Interface - Since 1.0.0
- 📦 [RedisMethodContext](io-microsphere-redis-spring-interceptor-RedisMethodContext) - Class - Since 1.0.0
- 🔌 [RedisMethodInterceptor](io-microsphere-redis-spring-interceptor-RedisMethodInterceptor) - Interface - Since 1.0.0

**`io.microsphere.redis.spring.metadata`**

- 📦 [SpringRedisMetadataLoader](io-microsphere-redis-spring-metadata-SpringRedisMetadataLoader) - Class - Since 1.0.0
- 📦 [SpringRedisMetadataRepository](io-microsphere-redis-spring-metadata-SpringRedisMetadataRepository) - Class - Since 1.0.0

**`io.microsphere.redis.spring.serializer`**

- 📦 [AbstractSerializer](io-microsphere-redis-spring-serializer-AbstractSerializer) - Class - Since 1.0.0
- 📦 [BooleanSerializer](io-microsphere-redis-spring-serializer-BooleanSerializer) - Class - Since 1.0.0
- 📦 [BoundarySerializer](io-microsphere-redis-spring-serializer-BoundarySerializer) - Class - Since 1.0.0
- 📦 [ByteArraySerializer](io-microsphere-redis-spring-serializer-ByteArraySerializer) - Class - Since 1.0.0
- 📦 [DoubleSerializer](io-microsphere-redis-spring-serializer-DoubleSerializer) - Class - Since 1.0.0
- 📦 [EnumSerializer](io-microsphere-redis-spring-serializer-EnumSerializer) - Class - Since 1.0.0
- 📦 [ExpirationSerializer](io-microsphere-redis-spring-serializer-ExpirationSerializer) - Class - Since 1.0.0
- 📦 [GeoLocationSerializer](io-microsphere-redis-spring-serializer-GeoLocationSerializer) - Class - Since 1.0.0
- 📦 [HoldingValueRedisSerializerWrapper](io-microsphere-redis-spring-serializer-HoldingValueRedisSerializerWrapper) - Class - Since 1.0.0
- 📦 [IntegerSerializer](io-microsphere-redis-spring-serializer-IntegerSerializer) - Class - Since 1.0.0
- 📦 [LongSerializer](io-microsphere-redis-spring-serializer-LongSerializer) - Class - Since 1.0.0
- 📦 [PointSerializer](io-microsphere-redis-spring-serializer-PointSerializer) - Class - Since 1.0.0
- 📦 [RangeModel](io-microsphere-redis-spring-serializer-RangeModel) - Class - Since 1.0.0
- 📦 [RangeSerializer](io-microsphere-redis-spring-serializer-RangeSerializer) - Class - Since 1.0.0
- 📦 [RedisCommandEventSerializer](io-microsphere-redis-spring-serializer-RedisCommandEventSerializer) - Class - Since 1.0.0
- 📦 [RedisZSetCommandsRangeSerializer](io-microsphere-redis-spring-serializer-RedisZSetCommandsRangeSerializer) - Class - Since 1.0.0
- 📦 [Serializers](io-microsphere-redis-spring-serializer-Serializers) - Class - Since 1.0.0
- 📦 [ShortSerializer](io-microsphere-redis-spring-serializer-ShortSerializer) - Class - Since 1.0.0
- 📦 [SortParametersSerializer](io-microsphere-redis-spring-serializer-SortParametersSerializer) - Class - Since 1.0.0
- 📦 [WeightsSerializer](io-microsphere-redis-spring-serializer-WeightsSerializer) - Class - Since 1.0.0

**`io.microsphere.redis.spring.util`**

- 🔌 [RedisConstants](io-microsphere-redis-spring-util-RedisConstants) - Interface - Since 1.0.0
- 📦 [RedisSpringUtils](io-microsphere-redis-spring-util-RedisSpringUtils) - Class - Since 1.0.0
- 📦 [SpringRedisCommandUtils](io-microsphere-redis-spring-util-SpringRedisCommandUtils) - Class - Since 1.0.0

### microsphere-redis-spring-boot

**`io.microsphere.redis.spring.boot.autoconfigure.condition`**

- 🏷️ [ConditionalOnRedisAvailable](io-microsphere-redis-spring-boot-autoconfigure-condition-ConditionalOnRedisAvailable) - Annotation - Since 1.0.0
- 🏷️ [ConditionalOnRedisEnabled](io-microsphere-redis-spring-boot-autoconfigure-condition-ConditionalOnRedisEnabled) - Annotation - Since 1.0.0
- 🏷️ [ConditionalOnRedisInterceptorEnabled](io-microsphere-redis-spring-boot-autoconfigure-condition-ConditionalOnRedisInterceptorEnabled) - Annotation - Since 1.0.0

### microsphere-redis-spring-cloud

**`io.microsphere.redis.spring.cloud.autoconfigure`**

- 📦 [RedisCloudAutoConfiguration](io-microsphere-redis-spring-cloud-autoconfigure-RedisCloudAutoConfiguration) - Class - Since 1.0.0

**`io.microsphere.redis.spring.cloud.event`**

- 📦 [PropagatingRedisConfigurationPropertyChangedEventApplicationListener](io-microsphere-redis-spring-cloud-event-PropagatingRedisConfigurationPropertyChangedEventApplicationListener) - Class - Since 1.0.0

### microsphere-redis-spring-test

**`io.microsphere.redis.spring.test`**

- 📦 [AbstractRedisTest](io-microsphere-redis-spring-test-AbstractRedisTest) - Class - Since 1.0.0

**`io.microsphere.redis.spring.test.config`**

- 📦 [RedisConfig](io-microsphere-redis-spring-test-config-RedisConfig) - Class - Since 1.0.0

## Quick Links

- [Getting Started](https://github.com/microsphere-projects/microsphere-redis#getting-started)
- [Building from Source](https://github.com/microsphere-projects/microsphere-redis#building-from-source)
- [Contributing](https://github.com/microsphere-projects/microsphere-redis#contributing)
- [JavaDoc](https://javadoc.io/doc/io.github.microsphere-projects)

---

*This wiki is auto-generated from the source code of [microsphere-redis](https://github.com/microsphere-projects/microsphere-redis). To update, trigger the `wiki-publish` workflow.*
