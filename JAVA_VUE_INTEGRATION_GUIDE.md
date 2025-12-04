# 📋 Java后端+Vue前端接入Observability Platform指南

## 🎯 概述

本指南详细说明如何将Java Spring Boot后端和Vue.js前端应用接入现有的observability-platform，实现完整的**Metrics + Logs + Traces**三合一监控。

### 🏗️ 平台架构概览

```
┌─────────────────┐    ┌──────────────┐    ┌─────────────────┐
│ Java Backend    │───▶│  Prometheus  │───▶│     Grafana     │
│ (Spring Boot)   │    │   (Metrics)  │    │ (Visualization) │
└─────────────────┘    └──────────────┘    └─────────────────┘
         │                                          ▲
         ▼                                          │
┌─────────────────┐    ┌──────────────┐            │
│ Application     │───▶│     Loki     │────────────┘
│ Logs (JSON)     │    │   (Logs)     │
└─────────────────┘    └──────────────┘
         ▲                     ▲
         │                     │
┌─────────────────┐    ┌──────────────┐
│    Promtail     │────┘     Tempo     │
│ (Log Collector) │         (Traces)   │
└─────────────────┘    └──────────────┘
                               ▲
                               │
                    ┌─────────────────┐
                    │ Vue Frontend +  │
                    │ Java Backend    │
                    │ (OTLP Traces)   │
                    └─────────────────┘
```

### 📊 平台组件与端点

| 组件 | 内部端点 | 外部端点 | 功能 |
|------|----------|----------|------|
| **Prometheus** | `http://prometheus:9090` | `http://116.198.36.76:9090` | 指标采集存储 |
| **Grafana** | `http://grafana:3000` | `http://114.67.245.213:3000` | 统一可视化 |
| **Loki** | `http://loki:3100` | - | 日志聚合存储 |
| **Tempo** | `http://tempo:3200`<br/>`http://tempo:4317` (gRPC)<br/>`http://tempo:4318` (HTTP) | - | 分布式链路追踪 |
| **Promtail** | - | - | 日志收集代理 |

---

## 🚀 第一部分：Java后端接入

### 1.1 Maven依赖配置

在你的Java Spring Boot项目的`pom.xml`中添加以下依赖：

```xml
<properties>
    <spring-boot.version>3.2.0</spring-boot.version>
    <micrometer.version>1.12.0</micrometer.version>
    <opentelemetry.version>1.32.0</opentelemetry.version>
</properties>

<dependencies>
    <!-- Spring Boot Actuator - 健康检查和指标暴露 -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>
    
    <!-- Micrometer Prometheus - Prometheus指标格式 -->
    <dependency>
        <groupId>io.micrometer</groupId>
        <artifactId>micrometer-registry-prometheus</artifactId>
    </dependency>
    
    <!-- OpenTelemetry - 分布式链路追踪 -->
    <dependency>
        <groupId>io.opentelemetry</groupId>
        <artifactId>opentelemetry-api</artifactId>
        <version>${opentelemetry.version}</version>
    </dependency>
    
    <!-- Logback JSON编码器 - 结构化日志 -->
    <dependency>
        <groupId>net.logstash.logback</groupId>
        <artifactId>logstash-logback-encoder</artifactId>
        <version>7.4</version>
    </dependency>
    
    <!-- OpenTelemetry自动注入 (推荐) -->
    <dependency>
        <groupId>io.opentelemetry.instrumentation</groupId>
        <artifactId>opentelemetry-spring-boot-starter</artifactId>
        <version>1.32.0-alpha</version>
    </dependency>
</dependencies>
```

### 1.2 应用配置文件

#### `application.yml`

```yaml
server:
  port: 8080

# Spring应用信息
spring:
  application:
    name: demo-java-service
  profiles:
    active: dev

# Actuator配置 - 暴露Prometheus指标端点
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
      base-path: /actuator
  endpoint:
    health:
      show-details: always
    prometheus:
      enabled: true
  metrics:
    export:
      prometheus:
        enabled: true
    tags:
      application: ${spring.application.name}
      environment: ${spring.profiles.active}
    distribution:
      percentiles-histogram:
        http.server.requests: true
      slo:
        http.server.requests: 50ms,100ms,200ms,500ms

# 日志配置
logging:
  level:
    com.example: DEBUG
    org.springframework.web: INFO
  pattern:
    console: "%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level [%X{traceId:-},%X{spanId:-}] %logger{36} - %msg%n"

# OpenTelemetry配置
otel:
  service:
    name: ${spring.application.name}
  exporter:
    otlp:
      endpoint: http://tempo:4318  # Tempo OTLP HTTP端点
      protocol: http/protobuf
  traces:
    exporter: otlp
  metrics:
    exporter: none  # 使用Micrometer+Prometheus而不是OTLP
```

### 1.3 结构化日志配置

#### `logback-spring.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <include resource="org/springframework/boot/logging/logback/defaults.xml"/>
    
    <!-- 控制台输出 - JSON格式 -->
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="net.logstash.logback.encoder.LogstashEncoder">
            <customFields>{"service":"demo-java-service"}</customFields>
            <fieldNames>
                <timestamp>@timestamp</timestamp>
                <message>message</message>
                <level>level</level>
                <thread>thread</thread>
                <logger>logger</logger>
            </fieldNames>
            <!-- 包含OpenTelemetry TraceId和SpanId -->
            <includeContext>true</includeContext>
            <includeMdc>true</includeMdc>
        </encoder>
    </appender>
    
    <!-- 开发环境 - 同时输出可读格式 -->
    <springProfile name="dev">
        <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
            <encoder>
                <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level [%X{traceId:-},%X{spanId:-}] %logger{36} - %msg%n</pattern>
            </encoder>
        </appender>
        <root level="INFO">
            <appender-ref ref="CONSOLE"/>
            <appender-ref ref="STDOUT"/>
        </root>
    </springProfile>
    
    <!-- 生产环境 - 仅JSON输出 -->
    <springProfile name="!dev">
        <root level="INFO">
            <appender-ref ref="STDOUT"/>
        </root>
    </springProfile>
</configuration>
```

### 1.4 业务代码示例

#### 主应用类

```java
package com.example.observability;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

#### 控制器示例 - 包含自定义指标

```java
package com.example.observability.controller;

import io.micrometer.core.annotation.Timed;
import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.MeterRegistry;
import io.micrometer.core.instrument.Timer;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import java.util.concurrent.ThreadLocalRandom;

@RestController
@RequestMapping("/api")
public class DemoController {
    
    private static final Logger logger = LoggerFactory.getLogger(DemoController.class);
    
    private final Counter helloCounter;
    private final Counter errorCounter;
    private final Timer businessTimer;
    
    @Autowired
    public DemoController(MeterRegistry meterRegistry) {
        // 自定义业务指标
        this.helloCounter = Counter.builder("demo_hello_requests_total")
                .description("Total hello endpoint requests")
                .tag("endpoint", "hello")
                .register(meterRegistry);
                
        this.errorCounter = Counter.builder("demo_errors_total")
                .description("Total application errors")
                .register(meterRegistry);
                
        this.businessTimer = Timer.builder("demo_business_operation_duration")
                .description("Business operation execution time")
                .register(meterRegistry);
    }
    
    @GetMapping("/hello")
    @Timed(value = "demo_hello_duration", description = "Hello endpoint duration")
    public String hello(@RequestParam(defaultValue = "World") String name) {
        helloCounter.increment();
        logger.info("Hello endpoint called with name: {}", name);
        return "Hello, " + name + "!";
    }
    
    @GetMapping("/work")
    @Timed(value = "demo_work_duration", description = "Work endpoint duration")
    public String doWork() {
        return businessTimer.record(() -> {
            try {
                // 模拟业务处理时间
                int sleepTime = ThreadLocalRandom.current().nextInt(50, 200);
                Thread.sleep(sleepTime);
                
                logger.info("Work completed in {}ms", sleepTime);
                return "Work completed successfully";
            } catch (InterruptedException e) {
                logger.error("Work interrupted", e);
                errorCounter.increment();
                Thread.currentThread().interrupt();
                return "Work failed";
            }
        });
    }
    
    @GetMapping("/error")
    public String simulateError() {
        errorCounter.increment();
        logger.error("Simulated error occurred");
        throw new RuntimeException("This is a simulated error for testing");
    }
    
    @PostMapping("/vitals")
    public String receiveWebVitals(@RequestBody WebVitalsMetric metric) {
        logger.info("Received web vitals: name={}, value={}, rating={}", 
                   metric.getName(), metric.getValue(), metric.getRating());
        
        // 将前端性能指标转换为后端指标
        MeterRegistry registry = this.helloCounter.getId().getMeterRegistry();
        Timer.Sample.start(registry)
             .stop(Timer.builder("web_vitals_" + metric.getName().toLowerCase())
                      .tag("rating", metric.getRating())
                      .register(registry));
        
        return "Web vitals received";
    }
    
    // Web Vitals数据模型
    public static class WebVitalsMetric {
        private String name;
        private double value;
        private String rating;
        
        // Getters and Setters
        public String getName() { return name; }
        public void setName(String name) { this.name = name; }
        public double getValue() { return value; }
        public void setValue(double value) { this.value = value; }
        public String getRating() { return rating; }
        public void setRating(String rating) { this.rating = rating; }
    }
}
```

#### 服务层示例 - 包含链路追踪

```java
package com.example.observability.service;

import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.Tracer;
import io.opentelemetry.context.Scope;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestTemplate;

@Service
public class BusinessService {
    
    private static final Logger logger = LoggerFactory.getLogger(BusinessService.class);
    
    @Autowired
    private Tracer tracer;
    
    @Autowired
    private RestTemplate restTemplate;
    
    public String processBusinessLogic(String input) {
        // 创建自定义Span
        Span span = tracer.spanBuilder("business-processing")
                .setAttribute("input.length", input.length())
                .setAttribute("service.name", "demo-java-service")
                .startSpan();
        
        try (Scope scope = span.makeCurrent()) {
            logger.info("Starting business processing for input: {}", input);
            
            // 模拟数据库查询
            String dbResult = queryDatabase(input);
            
            // 模拟外部API调用
            String apiResult = callExternalApi(input);
            
            String result = "Processed: " + dbResult + " + " + apiResult;
            
            span.setAttribute("result.length", result.length());
            logger.info("Business processing completed successfully");
            
            return result;
        } catch (Exception e) {
            span.recordException(e);
            logger.error("Business processing failed", e);
            throw e;
        } finally {
            span.end();
        }
    }
    
    private String queryDatabase(String input) {
        Span span = tracer.spanBuilder("database-query")
                .setAttribute("db.operation", "SELECT")
                .setAttribute("db.table", "business_data")
                .startSpan();
        
        try (Scope scope = span.makeCurrent()) {
            // 模拟数据库延迟
            Thread.sleep(50);
            logger.debug("Database query executed for: {}", input);
            return "DB_" + input.toUpperCase();
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new RuntimeException("Database query interrupted", e);
        } finally {
            span.end();
        }
    }
    
    private String callExternalApi(String input) {
        Span span = tracer.spanBuilder("external-api-call")
                .setAttribute("http.method", "GET")
                .setAttribute("http.url", "https://api.example.com/data")
                .startSpan();
        
        try (Scope scope = span.makeCurrent()) {
            // 模拟API调用延迟
            Thread.sleep(100);
            logger.debug("External API called for: {}", input);
            return "API_" + input.toLowerCase();
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new RuntimeException("External API call interrupted", e);
        } finally {
            span.end();
        }
    }
}
```

### 1.5 配置类

```java
package com.example.observability.config;

import io.opentelemetry.api.OpenTelemetry;
import io.opentelemetry.api.trace.Tracer;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestTemplate;

@Configuration
public class ObservabilityConfig {
    
    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
    
    @Bean
    public Tracer tracer(OpenTelemetry openTelemetry) {
        return openTelemetry.getTracer("demo-java-service");
    }
}
```

---

## 🌐 第二部分：Vue前端接入

### 2.1 NPM依赖安装

在你的Vue.js项目中安装以下依赖：

```bash
# Web性能指标
npm install web-vitals

# OpenTelemetry Web追踪
npm install @opentelemetry/api
npm install @opentelemetry/sdk-trace-web
npm install @opentelemetry/auto-instrumentations-web
npm install @opentelemetry/exporter-trace-otlp-http
npm install @opentelemetry/instrumentation-fetch
npm install @opentelemetry/instrumentation-xml-http-request
npm install @opentelemetry/resources
npm install @opentelemetry/semantic-conventions

# Axios (用于HTTP请求)
npm install axios
```

### 2.2 OpenTelemetry初始化

#### `src/telemetry/telemetry.js`

```javascript
import { WebTracerProvider } from '@opentelemetry/sdk-trace-web';
import { Resource } from '@opentelemetry/resources';
import { SemanticResourceAttributes } from '@opentelemetry/semantic-conventions';
import { BatchSpanProcessor } from '@opentelemetry/sdk-trace-base';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http';
import { registerInstrumentations } from '@opentelemetry/instrumentation';
import { FetchInstrumentation } from '@opentelemetry/instrumentation-fetch';
import { XMLHttpRequestInstrumentation } from '@opentelemetry/instrumentation-xml-http-request';
import { trace } from '@opentelemetry/api';

// 初始化OpenTelemetry
export function initTelemetry() {
  // 创建资源
  const resource = new Resource({
    [SemanticResourceAttributes.SERVICE_NAME]: 'demo-vue-frontend',
    [SemanticResourceAttributes.SERVICE_VERSION]: '1.0.0',
    [SemanticResourceAttributes.DEPLOYMENT_ENVIRONMENT]: process.env.NODE_ENV || 'development',
  });

  // 创建TracerProvider
  const provider = new WebTracerProvider({
    resource: resource,
  });

  // 配置OTLP导出器 - 通过后端代理到Tempo
  const exporter = new OTLPTraceExporter({
    url: '/api/traces', // 后端代理端点
    headers: {
      'Content-Type': 'application/json',
    },
  });

  // 添加批量处理器
  provider.addSpanProcessor(new BatchSpanProcessor(exporter, {
    maxQueueSize: 100,
    scheduledDelayMillis: 500,
    exportTimeoutMillis: 30000,
    maxExportBatchSize: 10,
  }));

  // 注册provider
  provider.register();

  // 注册自动化仪表
  registerInstrumentations({
    instrumentations: [
      new FetchInstrumentation({
        propagateTraceHeaderCorsUrls: [
          /^https?:\/\/localhost/,
          /^https?:\/\/.*\.example\.com/,
        ],
        clearTimingResources: true,
        applyCustomAttributesOnSpan: (span, request, result) => {
          span.setAttribute('http.request_content_length', request.body?.length || 0);
          if (result instanceof Response) {
            span.setAttribute('http.response_content_length', 
              result.headers.get('content-length') || 0);
          }
        },
      }),
      new XMLHttpRequestInstrumentation({
        propagateTraceHeaderCorsUrls: [
          /^https?:\/\/localhost/,
          /^https?:\/\/.*\.example\.com/,
        ],
      }),
    ],
  });

  console.log('OpenTelemetry initialized for Vue frontend');
}

// 获取tracer实例
export function getTracer() {
  return trace.getTracer('demo-vue-frontend');
}
```

### 2.3 Web Vitals性能监控

#### `src/metrics/webVitals.js`

```javascript
import { onCLS, onFID, onFCP, onLCP, onTTFB } from 'web-vitals';
import axios from 'axios';

// Web Vitals配置
const webVitalsConfig = {
  // 上报到后端的端点
  endpoint: '/api/vitals',
  // 批量上报配置
  batchSize: 5,
  batchTimeout: 5000, // 5秒
};

// 指标缓存
let metricsBuffer = [];
let batchTimer = null;

// 发送指标到后端
function sendMetrics(metrics) {
  if (metrics.length === 0) return;

  axios.post(webVitalsConfig.endpoint, {
    metrics: metrics,
    timestamp: Date.now(),
    userAgent: navigator.userAgent,
    url: window.location.href,
  }).catch(error => {
    console.error('Failed to send web vitals:', error);
  });
}

// 批量发送指标
function flushMetrics() {
  if (metricsBuffer.length > 0) {
    sendMetrics([...metricsBuffer]);
    metricsBuffer = [];
  }
  batchTimer = null;
}

// 添加指标到缓冲区
function addMetric(metric) {
  metricsBuffer.push({
    name: metric.name,
    value: metric.value,
    rating: metric.rating,
    delta: metric.delta,
    id: metric.id,
    timestamp: Date.now(),
  });

  // 立即发送重要指标
  if (metric.name === 'CLS' && metric.rating === 'poor') {
    flushMetrics();
    return;
  }

  // 批量发送
  if (metricsBuffer.length >= webVitalsConfig.batchSize) {
    flushMetrics();
  } else if (!batchTimer) {
    batchTimer = setTimeout(flushMetrics, webVitalsConfig.batchTimeout);
  }
}

// 初始化Web Vitals监控
export function initWebVitals() {
  // Cumulative Layout Shift - 累积布局偏移
  onCLS(addMetric);
  
  // First Input Delay - 首次输入延迟
  onFID(addMetric);
  
  // First Contentful Paint - 首次内容绘制
  onFCP(addMetric);
  
  // Largest Contentful Paint - 最大内容绘制
  onLCP(addMetric);
  
  // Time to First Byte - 首字节时间
  onTTFB(addMetric);

  // 页面卸载时发送剩余指标
  window.addEventListener('beforeunload', () => {
    flushMetrics();
  });

  // 页面可见性变化时发送指标
  document.addEventListener('visibilitychange', () => {
    if (document.visibilityState === 'hidden') {
      flushMetrics();
    }
  });

  console.log('Web Vitals monitoring initialized');
}

// 自定义性能指标
export function recordCustomMetric(name, value, attributes = {}) {
  const metric = {
    name: `custom_${name}`,
    value: value,
    rating: value > 1000 ? 'poor' : value > 500 ? 'needs-improvement' : 'good',
    delta: value,
    id: `custom_${Date.now()}_${Math.random()}`,
    attributes: attributes,
  };
  
  addMetric(metric);
}
```

### 2.4 Vue应用集成

#### `src/main.js`

```javascript
import { createApp } from 'vue';
import App from './App.vue';
import router from './router';
import { initTelemetry } from './telemetry/telemetry';
import { initWebVitals } from './metrics/webVitals';

// 初始化可观测性
initTelemetry();
initWebVitals();

const app = createApp(App);

// 全局错误处理
app.config.errorHandler = (err, instance, info) => {
  console.error('Vue error:', err, info);
  
  // 发送错误到后端
  fetch('/api/errors', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      error: err.message,
      stack: err.stack,
      info: info,
      url: window.location.href,
      timestamp: Date.now(),
    }),
  }).catch(console.error);
};

app.use(router);
app.mount('#app');
```

#### `src/composables/useTracing.js`

```javascript
import { getTracer } from '../telemetry/telemetry';
import { recordCustomMetric } from '../metrics/webVitals';

export function useTracing() {
  const tracer = getTracer();

  // 创建自定义Span
  function createSpan(name, attributes = {}) {
    return tracer.startSpan(name, {
      attributes: {
        'component.type': 'vue-component',
        ...attributes,
      },
    });
  }

  // 追踪异步操作
  function traceAsync(name, asyncFn, attributes = {}) {
    const span = createSpan(name, attributes);
    const startTime = performance.now();

    return Promise.resolve(asyncFn())
      .then(result => {
        const duration = performance.now() - startTime;
        span.setAttribute('operation.duration', duration);
        span.setAttribute('operation.success', true);
        
        // 记录性能指标
        recordCustomMetric(`${name}_duration`, duration, attributes);
        
        return result;
      })
      .catch(error => {
        span.recordException(error);
        span.setAttribute('operation.success', false);
        throw error;
      })
      .finally(() => {
        span.end();
      });
  }

  // 追踪用户交互
  function traceUserInteraction(action, target, attributes = {}) {
    const span = createSpan('user-interaction', {
      'user.action': action,
      'user.target': target,
      ...attributes,
    });
    
    // 自动在短时间后结束span
    setTimeout(() => span.end(), 100);
  }

  return {
    createSpan,
    traceAsync,
    traceUserInteraction,
  };
}
```

### 2.5 Vue组件示例

#### `src/components/DemoComponent.vue`

```vue
<template>
  <div class="demo-component">
    <h2>Demo Component</h2>
    
    <button @click="handleClick" :disabled="loading">
      {{ loading ? 'Loading...' : 'Fetch Data' }}
    </button>
    
    <div v-if="data" class="data-display">
      <h3>Data:</h3>
      <pre>{{ data }}</pre>
    </div>
    
    <div v-if="error" class="error-display">
      <h3>Error:</h3>
      <p>{{ error }}</p>
    </div>
  </div>
</template>

<script>
import { ref } from 'vue';
import axios from 'axios';
import { useTracing } from '../composables/useTracing';
import { recordCustomMetric } from '../metrics/webVitals';

export default {
  name: 'DemoComponent',
  setup() {
    const { traceAsync, traceUserInteraction } = useTracing();
    
    const loading = ref(false);
    const data = ref(null);
    const error = ref(null);

    // 追踪数据获取操作
    const fetchData = async () => {
      return traceAsync('fetch-demo-data', async () => {
        const response = await axios.get('/api/work');
        return response.data;
      }, {
        'api.endpoint': '/api/work',
        'component.name': 'DemoComponent',
      });
    };

    // 处理按钮点击
    const handleClick = async () => {
      traceUserInteraction('click', 'fetch-data-button');
      
      loading.value = true;
      error.value = null;
      
      try {
        const startTime = performance.now();
        data.value = await fetchData();
        
        // 记录成功的请求时间
        const duration = performance.now() - startTime;
        recordCustomMetric('data_fetch_success', duration, {
          component: 'DemoComponent',
        });
        
      } catch (err) {
        error.value = err.message;
        
        // 记录错误
        recordCustomMetric('data_fetch_error', 1, {
          component: 'DemoComponent',
          error: err.message,
        });
        
        console.error('Failed to fetch data:', err);
      } finally {
        loading.value = false;
      }
    };

    return {
      loading,
      data,
      error,
      handleClick,
    };
  },
};
</script>

<style scoped>
.demo-component {
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 8px;
  margin: 20px 0;
}

.data-display, .error-display {
  margin-top: 20px;
  padding: 10px;
  border-radius: 4px;
}

.data-display {
  background-color: #f0f8ff;
  border: 1px solid #87ceeb;
}

.error-display {
  background-color: #ffe4e1;
  border: 1px solid #ff6b6b;
}

button {
  padding: 10px 20px;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button:disabled {
  background-color: #6c757d;
  cursor: not-allowed;
}
</style>
```

---

## 🐳 第三部分：Kubernetes部署配置

### 3.1 Java后端部署配置

#### `k8s/java-backend-deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-java-service
  namespace: default
  labels:
    app: demo-java-service
    component: backend
    observability: enabled
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-java-service
  template:
    metadata:
      labels:
        app: demo-java-service
        component: backend
        observability: enabled
      annotations:
        # Prometheus指标抓取配置
        prometheus.io/scrape: "true"
        prometheus.io/port: "8080"
        prometheus.io/path: "/actuator/prometheus"
    spec:
      containers:
      - name: java-app
        image: your-registry/demo-java-service:latest
        ports:
        - containerPort: 8080
          name: http
        env:
        # Spring配置
        - name: SPRING_PROFILES_ACTIVE
          value: "prod"
        - name: SPRING_APPLICATION_NAME
          value: "demo-java-service"
        
        # OpenTelemetry配置
        - name: OTEL_SERVICE_NAME
          value: "demo-java-service"
        - name: OTEL_EXPORTER_OTLP_ENDPOINT
          value: "http://tempo.monitoring.svc.cluster.local:4318"
        - name: OTEL_EXPORTER_OTLP_PROTOCOL
          value: "http/protobuf"
        - name: OTEL_TRACES_EXPORTER
          value: "otlp"
        - name: OTEL_METRICS_EXPORTER
          value: "none"
        - name: OTEL_PROPAGATORS
          value: "tracecontext,baggage"
        
        # JVM参数
        - name: JAVA_OPTS
          value: "-Xmx512m -Xms256m -javaagent:/opt/opentelemetry-javaagent.jar"
        
        # 健康检查
        livenessProbe:
          httpGet:
            path: /actuator/health
            port: 8080
          initialDelaySeconds: 60
          periodSeconds: 30
          timeoutSeconds: 10
        readinessProbe:
          httpGet:
            path: /actuator/health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 5
        
        # 资源限制
        resources:
          requests:
            memory: "256Mi"
            cpu: "200m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        
        # 安全上下文
        securityContext:
          runAsNonRoot: true
          runAsUser: 1000
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
        
        # 临时文件系统
        volumeMounts:
        - name: tmp
          mountPath: /tmp
        - name: logs
          mountPath: /var/log
      
      volumes:
      - name: tmp
        emptyDir: {}
      - name: logs
        emptyDir: {}
      
      # 服务账户
      serviceAccountName: default
      
      # 节点选择器（可选）
      nodeSelector:
        kubernetes.io/os: linux

---
apiVersion: v1
kind: Service
metadata:
  name: demo-java-service
  namespace: default
  labels:
    app: demo-java-service
    component: backend
spec:
  type: ClusterIP
  ports:
  - port: 8080
    targetPort: 8080
    protocol: TCP
    name: http
  selector:
    app: demo-java-service

---
# ServiceMonitor用于Prometheus自动发现
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: demo-java-service
  namespace: default
  labels:
    app: demo-java-service
    release: prometheus  # 必须匹配Prometheus Operator的标签选择器
spec:
  selector:
    matchLabels:
      app: demo-java-service
  namespaceSelector:
    matchNames:
    - default
  endpoints:
  - port: http
    path: /actuator/prometheus
    interval: 15s
    scrapeTimeout: 10s
    honorLabels: true
```

### 3.2 Vue前端部署配置

#### `k8s/vue-frontend-deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-vue-frontend
  namespace: default
  labels:
    app: demo-vue-frontend
    component: frontend
    observability: enabled
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-vue-frontend
  template:
    metadata:
      labels:
        app: demo-vue-frontend
        component: frontend
        observability: enabled
    spec:
      containers:
      - name: vue-app
        image: your-registry/demo-vue-frontend:latest
        ports:
        - containerPort: 80
          name: http
        env:
        - name: NODE_ENV
          value: "production"
        - name: VUE_APP_API_BASE_URL
          value: "http://demo-java-service:8080"
        
        # 健康检查
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 30
          periodSeconds: 30
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 10
        
        # 资源限制
        resources:
          requests:
            memory: "64Mi"
            cpu: "50m"
          limits:
            memory: "128Mi"
            cpu: "100m"
        
        # 安全上下文
        securityContext:
          runAsNonRoot: true
          runAsUser: 101
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
        
        volumeMounts:
        - name: tmp
          mountPath: /tmp
        - name: cache
          mountPath: /var/cache/nginx
        - name: run
          mountPath: /var/run
      
      volumes:
      - name: tmp
        emptyDir: {}
      - name: cache
        emptyDir: {}
      - name: run
        emptyDir: {}

---
apiVersion: v1
kind: Service
metadata:
  name: demo-vue-frontend
  namespace: default
  labels:
    app: demo-vue-frontend
    component: frontend
spec:
  type: LoadBalancer
  ports:
  - port: 80
    targetPort: 80
    protocol: TCP
    name: http
  selector:
    app: demo-vue-frontend

---
# Ingress配置（可选）
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: demo-app-ingress
  namespace: default
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    nginx.ingress.kubernetes.io/ssl-redirect: "false"
spec:
  rules:
  - host: demo.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: demo-vue-frontend
            port:
              number: 80
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: demo-java-service
            port:
              number: 8080
```

### 3.3 配置文件部署

#### `k8s/configmap.yaml`

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: demo-app-config
  namespace: default
data:
  # Java应用配置
  application.yml: |
    server:
      port: 8080
    spring:
      application:
        name: demo-java-service
    management:
      endpoints:
        web:
          exposure:
            include: health,info,metrics,prometheus
      metrics:
        tags:
          application: demo-java-service
          environment: production
    logging:
      level:
        com.example: INFO
  
  # Nginx配置（用于Vue前端）
  nginx.conf: |
    server {
        listen 80;
        server_name localhost;
        root /usr/share/nginx/html;
        index index.html;
        
        # 前端路由支持
        location / {
            try_files $uri $uri/ /index.html;
        }
        
        # API代理到后端
        location /api/ {
            proxy_pass http://demo-java-service:8080/api/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
        
        # 健康检查端点
        location /health {
            access_log off;
            return 200 "healthy\n";
            add_header Content-Type text/plain;
        }
    }
```

---

## 📊 第四部分：Grafana可视化配置

### 4.1 访问Grafana

根据项目配置，Grafana访问信息：
- **地址**: http://114.67.245.213:3000
- **用户名**: admin
- **密码**: admin123

### 4.2 数据源验证

登录Grafana后，验证以下数据源已正确配置：

1. **Prometheus** - `http://prometheus:9090`
2. **Loki** - `http://loki:3100`  
3. **Tempo** - `http://tempo:3200`

### 4.3 推荐Dashboard导入

#### 基础设施监控

```bash
# Kubernetes集群监控
Dashboard ID: 315 - "Kubernetes cluster monitoring (via Prometheus)"

# Node Exporter监控
Dashboard ID: 1860 - "Node Exporter Full"

# JVM应用监控
Dashboard ID: 4701 - "JVM (Micrometer)"
```

#### 应用性能监控

```bash
# Spring Boot监控
Dashboard ID: 6756 - "Spring Boot Statistics"

# HTTP请求监控
Dashboard ID: 9628 - "HTTP Requests"
```

### 4.4 自定义Dashboard配置

#### Java应用Dashboard JSON配置示例

```json
{
  "dashboard": {
    "title": "Demo Java Service Dashboard",
    "panels": [
      {
        "title": "Request Rate",
        "type": "stat",
        "targets": [
          {
            "expr": "rate(demo_hello_requests_total[5m])",
            "legendFormat": "Requests/sec"
          }
        ]
      },
      {
        "title": "Response Time",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(demo_hello_duration_bucket[5m]))",
            "legendFormat": "95th percentile"
          },
          {
            "expr": "histogram_quantile(0.50, rate(demo_hello_duration_bucket[5m]))",
            "legendFormat": "50th percentile"
          }
        ]
      },
      {
        "title": "Error Rate",
        "type": "stat",
        "targets": [
          {
            "expr": "rate(demo_errors_total[5m])",
            "legendFormat": "Errors/sec"
          }
        ]
      },
      {
        "title": "JVM Memory Usage",
        "type": "graph",
        "targets": [
          {
            "expr": "jvm_memory_used_bytes{application=\"demo-java-service\"}",
            "legendFormat": "{{area}}"
          }
        ]
      }
    ]
  }
}
```

### 4.5 告警规则配置

#### `alerts/java-app-alerts.yml`

```yaml
groups:
- name: demo-java-service
  rules:
  - alert: HighErrorRate
    expr: rate(demo_errors_total[5m]) > 0.1
    for: 2m
    labels:
      severity: warning
      service: demo-java-service
    annotations:
      summary: "High error rate detected"
      description: "Error rate is {{ $value }} errors/sec for demo-java-service"
  
  - alert: HighResponseTime
    expr: histogram_quantile(0.95, rate(demo_hello_duration_bucket[5m])) > 1
    for: 5m
    labels:
      severity: warning
      service: demo-java-service
    annotations:
      summary: "High response time detected"
      description: "95th percentile response time is {{ $value }}s"
  
  - alert: ServiceDown
    expr: up{job="demo-java-service"} == 0
    for: 1m
    labels:
      severity: critical
      service: demo-java-service
    annotations:
      summary: "Service is down"
      description: "demo-java-service has been down for more than 1 minute"
```

---

## 🔍 第五部分：监控验证与故障排查

### 5.1 部署验证清单

#### 5.1.1 Java后端验证

```bash
# 1. 检查Pod状态
kubectl get pods -l app=demo-java-service

# 2. 检查服务端点
kubectl get svc demo-java-service

# 3. 验证健康检查
kubectl exec -it <java-pod> -- curl localhost:8080/actuator/health

# 4. 验证Prometheus指标
kubectl exec -it <java-pod> -- curl localhost:8080/actuator/prometheus

# 5. 检查日志
kubectl logs -l app=demo-java-service --tail=100
```

#### 5.1.2 Vue前端验证

```bash
# 1. 检查Pod状态
kubectl get pods -l app=demo-vue-frontend

# 2. 检查服务端点
kubectl get svc demo-vue-frontend

# 3. 验证前端访问
curl http://<frontend-service-ip>/

# 4. 检查日志
kubectl logs -l app=demo-vue-frontend --tail=100
```

#### 5.1.3 监控数据验证

```bash
# 1. 验证Prometheus targets
curl http://116.198.36.76:9090/api/v1/targets

# 2. 查询应用指标
curl -G http://116.198.36.76:9090/api/v1/query \
  --data-urlencode 'query=demo_hello_requests_total'

# 3. 验证日志采集
# 在Grafana Loki中执行查询: {app="demo-java-service"}

# 4. 验证链路追踪
# 在Grafana Tempo中查询: serviceName="demo-java-service"
```

### 5.2 常见问题排查

#### 5.2.1 指标采集问题

**问题**: Prometheus无法抓取应用指标

**排查步骤**:
```bash
# 1. 检查ServiceMonitor配置
kubectl get servicemonitor demo-java-service -o yaml

# 2. 检查Prometheus配置
kubectl logs -n monitoring prometheus-0 | grep demo-java-service

# 3. 验证网络连通性
kubectl exec -n monitoring prometheus-0 -- \
  wget -qO- http://demo-java-service.default.svc.cluster.local:8080/actuator/prometheus
```

**解决方案**:
- 确认ServiceMonitor的`release: prometheus`标签
- 验证Service端口和路径配置
- 检查网络策略是否阻止访问

#### 5.2.2 日志采集问题

**问题**: Loki中看不到应用日志

**排查步骤**:
```bash
# 1. 检查Promtail状态
kubectl get pods -n monitoring -l app=promtail

# 2. 检查Promtail日志
kubectl logs -n monitoring -l app=promtail | grep ERROR

# 3. 验证日志格式
kubectl logs demo-java-service-xxx | head -5
```

**解决方案**:
- 确认Pod标签符合Promtail采集规则
- 验证日志输出到stdout
- 检查日志格式是否为JSON

#### 5.2.3 链路追踪问题

**问题**: Tempo中没有链路数据

**排查步骤**:
```bash
# 1. 检查Tempo服务
kubectl get svc -n monitoring tempo

# 2. 检查应用OpenTelemetry配置
kubectl exec demo-java-service-xxx -- env | grep OTEL

# 3. 验证网络连通性
kubectl exec demo-java-service-xxx -- \
  curl -v http://tempo.monitoring.svc.cluster.local:4318/v1/traces
```

**解决方案**:
- 验证OTLP端点配置
- 检查OpenTelemetry依赖版本
- 确认网络策略允许访问Tempo

### 5.3 性能优化建议

#### 5.3.1 指标优化

```yaml
# 减少指标基数
management:
  metrics:
    tags:
      # 避免高基数标签
      instance: ${HOSTNAME}
    distribution:
      # 优化直方图配置
      percentiles-histogram:
        http.server.requests: true
      slo:
        http.server.requests: 50ms,100ms,200ms,500ms,1s,2s
```

#### 5.3.2 日志优化

```xml
<!-- 异步日志配置 -->
<appender name="ASYNC_STDOUT" class="ch.qos.logback.classic.AsyncAppender">
  <appender-ref ref="STDOUT"/>
  <queueSize>512</queueSize>
  <discardingThreshold>0</discardingThreshold>
  <includeCallerData>false</includeCallerData>
</appender>
```

#### 5.3.3 追踪优化

```yaml
# 采样配置
otel:
  traces:
    sampler:
      probability: 0.1  # 10%采样率
  exporter:
    otlp:
      compression: gzip
```

---

## 📚 第六部分：最佳实践与扩展

### 6.1 监控最佳实践

#### 6.1.1 指标设计原则

1. **四个黄金信号**
   - **延迟**: 请求处理时间
   - **流量**: 每秒请求数
   - **错误**: 错误率
   - **饱和度**: 资源使用率

2. **标签策略**
   - 避免高基数标签（如用户ID、请求ID）
   - 使用有意义的标签（环境、服务、版本）
   - 保持标签一致性

3. **指标命名规范**
   ```
   <namespace>_<subsystem>_<name>_<unit>
   例如: demo_http_requests_total
   ```

#### 6.1.2 日志最佳实践

1. **结构化日志**
   - 使用JSON格式
   - 包含必要的上下文信息
   - 避免敏感信息泄露

2. **日志级别管理**
   ```yaml
   logging:
     level:
       com.example: INFO
       org.springframework.web: WARN
       org.springframework.security: DEBUG
   ```

3. **关联追踪**
   - 在日志中包含traceId和spanId
   - 使用MDC传递上下文信息

#### 6.1.3 追踪最佳实践

1. **Span设计**
   - 为重要操作创建Span
   - 添加有意义的属性
   - 记录异常信息

2. **采样策略**
   - 生产环境使用适当的采样率
   - 对错误请求进行100%采样
   - 考虑自适应采样

### 6.2 扩展功能

#### 6.2.1 自定义指标

```java
@Component
public class CustomMetrics {
    
    private final Counter businessOperationCounter;
    private final Timer databaseQueryTimer;
    private final Gauge activeUsersGauge;
    
    public CustomMetrics(MeterRegistry registry) {
        this.businessOperationCounter = Counter.builder("business_operations_total")
            .description("Total business operations")
            .tag("type", "unknown")
            .register(registry);
            
        this.databaseQueryTimer = Timer.builder("database_query_duration")
            .description("Database query execution time")
            .register(registry);
            
        this.activeUsersGauge = Gauge.builder("active_users")
            .description("Number of active users")
            .register(registry, this, CustomMetrics::getActiveUserCount);
    }
    
    public void recordBusinessOperation(String type) {
        businessOperationCounter.increment(Tags.of("type", type));
    }
    
    public <T> T timeQuery(Supplier<T> querySupplier) {
        return databaseQueryTimer.record(querySupplier);
    }
    
    private double getActiveUserCount() {
        // 实现获取活跃用户数的逻辑
        return 0.0;
    }
}
```

#### 6.2.2 健康检查扩展

```java
@Component
public class CustomHealthIndicator implements HealthIndicator {
    
    @Override
    public Health health() {
        // 检查数据库连接
        if (isDatabaseHealthy()) {
            return Health.up()
                .withDetail("database", "Connected")
                .withDetail("connections", getConnectionCount())
                .build();
        } else {
            return Health.down()
                .withDetail("database", "Connection failed")
                .build();
        }
    }
    
    private boolean isDatabaseHealthy() {
        // 实现数据库健康检查逻辑
        return true;
    }
    
    private int getConnectionCount() {
        // 返回当前连接数
        return 10;
    }
}
```

### 6.3 安全考虑

#### 6.3.1 敏感信息处理

```java
@Component
public class LogSanitizer {
    
    private static final Pattern SENSITIVE_PATTERN = 
        Pattern.compile("(password|token|key)=[^\\s]+", Pattern.CASE_INSENSITIVE);
    
    public String sanitize(String message) {
        return SENSITIVE_PATTERN.matcher(message)
            .replaceAll("$1=***");
    }
}
```

#### 6.3.2 网络安全

```yaml
# NetworkPolicy示例
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: demo-app-netpol
spec:
  podSelector:
    matchLabels:
      app: demo-java-service
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: demo-vue-frontend
    ports:
    - protocol: TCP
      port: 8080
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          name: monitoring
    ports:
    - protocol: TCP
      port: 4318  # Tempo OTLP
```

---

## 🎯 总结

通过本指南，您已经学会了如何将Java Spring Boot后端和Vue.js前端应用完整接入observability-platform。主要包括：

### ✅ 已完成的集成

1. **Metrics指标监控**
   - Spring Boot Actuator + Micrometer + Prometheus
   - 自定义业务指标
   - ServiceMonitor自动发现

2. **Logs日志聚合**
   - 结构化JSON日志
   - Promtail自动采集
   - Loki存储和查询

3. **Traces链路追踪**
   - OpenTelemetry自动注入
   - 自定义Span创建
   - Tempo存储和分析

4. **前端性能监控**
   - Web Vitals指标
   - 用户交互追踪
   - 前后端链路关联

### 🚀 下一步行动

1. **部署应用**
   ```bash
   # 部署Java后端
   kubectl apply -f k8s/java-backend-deployment.yaml
   
   # 部署Vue前端
   kubectl apply -f k8s/vue-frontend-deployment.yaml
   
   # 验证部署
   kubectl get pods -l observability=enabled
   ```

2. **配置Grafana**
   - 访问 http://114.67.245.213:3000
   - 导入推荐的Dashboard
   - 配置告警规则

3. **验证监控**
   - 检查Prometheus targets
   - 查看Loki日志
   - 验证Tempo链路

### 📞 支持与帮助

如果在接入过程中遇到问题，可以：

1. 查看项目文档：`docs/GRAFANA_DASHBOARD_IMPORT_GUIDE.md`
2. 运行验证脚本：`scripts/validate-deployment.sh`
3. 检查平台状态：`scripts/validate-multi-env-config.sh`

现在您的应用已经具备了完整的可观测性能力！🎉