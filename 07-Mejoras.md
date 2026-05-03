# 🚀 Mejoras y Recomendaciones

Roadmap de optimizaciones para mejorar el rendimiento del sistema basado en los hallazgos de las pruebas.

---

## 🎯 Resumen Ejecutivo de Mejoras

| Prioridad | Mejora | Impacto Esperado | Esfuerzo | ROI |
|-----------|--------|------------------|----------|-----|
| **P0 (Crítico)** | Migrar a PostgreSQL | p95: -40% | Alto (2-3 días) | ⭐⭐⭐⭐⭐ |
| **P0 (Crítico)** | Aumentar pool de conexiones | p95: -25% | Bajo (15 min) | ⭐⭐⭐⭐⭐ |
| **P1 (Alto)** | Agregar índices en BD | p95: -15% | Medio (2h) | ⭐⭐⭐⭐ |
| **P1 (Alto)** | Configurar Thread Pool | Throughput: +20% | Bajo (30 min) | ⭐⭐⭐⭐ |
| **P2 (Medio)** | Optimizar JVM (heap, GC) | p95: -10% | Medio (4h) | ⭐⭐⭐ |
| **P2 (Medio)** | Implementar caché | Throughput: +50% | Alto (1-2 días) | ⭐⭐⭐⭐ |
| **P3 (Bajo)** | Monitoreo APM | Visibilidad | Medio (1 día) | ⭐⭐⭐ |
| **P3 (Bajo)** | Async Processing | Latencia: -30% | Alto (3-5 días) | ⭐⭐⭐ |

---

## 🔥 Prioridad P0 - Quick Wins Críticos

### 1. Migrar de H2 a PostgreSQL

**Problema**: H2 Database tiene limitaciones de concurrencia (mono-thread para escrituras) que causan el "dip de rendimiento".

**Impacto Actual**:
- Load Test (60 VUs): p95 = 687.9 ms
- Eficiencia: 44% (vs 100% esperado)
- 18 errores HTTP 500

**Impacto Esperado**:
- Load Test p95: 687.9 ms → **~400 ms** (-42%)
- Eficiencia: 44% → **~80%** (+36 puntos)
- Errores HTTP 500: 18 → **0**

**Implementación**:

#### Paso 1: Configurar PostgreSQL con Docker

```yaml
# docker-compose.yml
version: '3.8'
services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: registraduria
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_INITDB_ARGS: "-c shared_buffers=256MB -c max_connections=200"
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    command: >
      postgres
      -c shared_buffers=256MB
      -c effective_cache_size=1GB
      -c maintenance_work_mem=64MB
      -c checkpoint_completion_target=0.9
      -c wal_buffers=16MB
      -c default_statistics_target=100
      -c random_page_cost=1.1
      -c work_mem=10MB
      -c min_wal_size=1GB
      -c max_wal_size=4GB

volumes:
  postgres_data:
```

#### Paso 2: Actualizar application.properties

```properties
# application-prod.properties

# PostgreSQL Configuration
spring.datasource.url=jdbc:postgresql://localhost:5432/registraduria
spring.datasource.username=admin
spring.datasource.password=${DB_PASSWORD}
spring.datasource.driver-class-name=org.postgresql.Driver

# HikariCP Pool (optimizado para PostgreSQL)
spring.datasource.hikari.maximum-pool-size=50
spring.datasource.hikari.minimum-idle=10
spring.datasource.hikari.connection-timeout=20000
spring.datasource.hikari.idle-timeout=300000
spring.datasource.hikari.max-lifetime=1200000
spring.datasource.hikari.leak-detection-threshold=60000

# JPA / Hibernate
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
spring.jpa.properties.hibernate.jdbc.batch_size=20
spring.jpa.properties.hibernate.order_inserts=true
spring.jpa.properties.hibernate.order_updates=true
spring.jpa.properties.hibernate.jdbc.batch_versioned_data=true
```

#### Paso 3: Agregar Dependencia Maven

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

#### Paso 4: Ejecutar y Validar

```bash
# Levantar PostgreSQL
docker-compose up -d postgres

# Verificar conexión
psql -h localhost -U admin -d registraduria -c "SELECT version();"

# Ejecutar aplicación
java -jar target/registraduria.jar --spring.profiles.active=prod

# Re-ejecutar Load Test
python perf/scripts/run_perf_tests.py --scenario load --vus 60 --duration 120
```

**Resultado Esperado**:
```
Load Test (60 VUs × 120s) - PostgreSQL
✅ p95: ~400 ms (vs 687.9 ms con H2) - MEJORA DEL 42%
✅ HTTP 500: 0 (vs 18 con H2)
✅ Throughput: ~240 RPS (vs 160.7 con H2) - MEJORA DEL 49%
```

**Esfuerzo**: Alto (2-3 días para migración completa + testing)  
**ROI**: ⭐⭐⭐⭐⭐ Muy Alto

---

### 2. Aumentar Pool de Conexiones

**Problema**: Pool size default de HikariCP es 10 conexiones, insuficiente para 60+ VUs concurrentes.

**Impacto Actual**:
- Con 60 VUs, pool se satura → timeouts → HTTP 500
- Latencias se disparan esperando conexiones disponibles

**Configuración Actual**:
```properties
# Default (no configurado)
spring.datasource.hikari.maximum-pool-size=10
```

**Configuración Recomendada**:

```properties
# application.properties

# Fórmula: pool_size = Tn × (Cm – 1) + 1
# Donde:
#   Tn = Número de threads (200 en Tomcat)
#   Cm = Número de conexiones concurrentes por thread (típicamente 1-2)
# Resultado: 200 × (1) + 1 = ~50-100

spring.datasource.hikari.maximum-pool-size=50
spring.datasource.hikari.minimum-idle=10
spring.datasource.hikari.connection-timeout=20000
spring.datasource.hikari.idle-timeout=300000
spring.datasource.hikari.max-lifetime=1200000

# Configurar leak detection para debug
spring.datasource.hikari.leak-detection-threshold=60000
```

**Validación**:

```bash
# Agregar métricas de HikariCP
# application.properties
management.endpoints.web.exposure.include=health,metrics,hikaricp
management.metrics.export.prometheus.enabled=true

# Consultar métricas en runtime
curl http://localhost:8080/actuator/metrics/hikaricp.connections.active
curl http://localhost:8080/actuator/metrics/hikaricp.connections.usage
```

**Impacto Esperado**:
- Errores HTTP 500: 18 → **0**
- p95 latency: 687.9 ms → **~520 ms** (-25%)
- Pool wait time: reducido en 80%

**Esfuerzo**: Bajo (15 minutos)  
**ROI**: ⭐⭐⭐⭐⭐ Muy Alto (quick win)

---

## ⚡ Prioridad P1 - Alto Impacto

### 3. Agregar Índices en Base de Datos

**Problema**: Consultas de validación (ej: buscar por `documentId`) hacen full table scan.

**Análisis de Query**:

```sql
-- Query actual (sin índice)
EXPLAIN ANALYZE SELECT * FROM person WHERE document_id = '1234567890';

-- Resultado:
-- Seq Scan on person (cost=0.00..1.12 rows=1 width=100) (actual time=0.250..0.252)
-- Planning Time: 0.150 ms
-- Execution Time: 0.300 ms ← Aumenta con tabla grande
```

**Índices Recomendados**:

```sql
-- Índice único en documentId (PK)
CREATE UNIQUE INDEX idx_person_document_id ON person(document_id);

-- Índice compuesto para búsquedas por nombre
CREATE INDEX idx_person_name ON person(last_name, first_name);

-- Índice para filtros frecuentes
CREATE INDEX idx_person_birth_date ON person(birth_date) WHERE birth_date IS NOT NULL;

-- Índice parcial para votantes activos
CREATE INDEX idx_voter_active ON voter(person_id) WHERE status = 'ACTIVE';

-- Analizar tablas para actualizar estadísticas
ANALYZE person;
ANALYZE voter;
```

**Validación del Impacto**:

```sql
-- Query con índice
EXPLAIN ANALYZE SELECT * FROM person WHERE document_id = '1234567890';

-- Resultado esperado:
-- Index Scan using idx_person_document_id on person (cost=0.28..8.29 rows=1) (actual time=0.010..0.012)
-- Planning Time: 0.050 ms
-- Execution Time: 0.015 ms ← Mejora de 20×
```

**Implementación en Spring Boot**:

```java
// entity/Person.java
@Entity
@Table(name = "person", indexes = {
    @Index(name = "idx_person_document_id", columnList = "documentId", unique = true),
    @Index(name = "idx_person_name", columnList = "lastName, firstName")
})
public class Person {
    @Id
    @Column(unique = true, nullable = false)
    private String documentId;
    
    // ...
}
```

**Impacto Esperado**:
- Query time: 0.3 ms → **0.015 ms** (-95%)
- p95 latency: 687.9 ms → **~580 ms** (-15%)
- Throughput: +10-15%

**Esfuerzo**: Medio (2 horas)  
**ROI**: ⭐⭐⭐⭐ Alto

---

### 4. Optimizar Thread Pool de Tomcat

**Problema**: Thread pool default puede ser insuficiente o mal configurado.

**Configuración Actual** (default):
```properties
# Implícito en Spring Boot
server.tomcat.threads.max=200
server.tomcat.threads.min-spare=10
server.tomcat.accept-count=100
```

**Configuración Recomendada**:

```properties
# application.properties

# Thread Pool
server.tomcat.threads.max=500
server.tomcat.threads.min-spare=50
server.tomcat.accept-count=200

# Configuración de Connector
server.tomcat.connection-timeout=20000
server.tomcat.max-connections=10000

# Keep-Alive
server.tomcat.max-keep-alive-requests=100
server.tomcat.keep-alive-timeout=60000

# Performance
server.tomcat.processor-cache=200
server.tomcat.max-http-header-size=8192
```

**Monitoreo**:

```bash
# Exponer métricas de Tomcat
curl http://localhost:8080/actuator/metrics/tomcat.threads.busy
curl http://localhost:8080/actuator/metrics/tomcat.threads.current
```

**Impacto Esperado**:
- Thread contention: reducido en 60%
- Throughput: +15-20%
- p95 latency: -5-10%

**Esfuerzo**: Bajo (30 minutos)  
**ROI**: ⭐⭐⭐⭐ Alto

---

## 🔧 Prioridad P2 - Mejoras de Mediano Plazo

### 5. Optimizar JVM (Heap y Garbage Collection)

**Problema**: GC pauses contribuyen a latencias outlier (max 1892.4 ms en Load Test).

**Configuración Actual**:
```bash
# Default JVM (sin flags explícitos)
java -jar registraduria.jar
```

**Configuración Recomendada**:

```bash
# JVM optimizado para aplicación de alto throughput
java -Xms2g \                    # Heap inicial 2GB
     -Xmx4g \                    # Heap máximo 4GB
     -XX:+UseG1GC \              # Usar G1 Garbage Collector
     -XX:MaxGCPauseMillis=200 \  # Target GC pause < 200ms
     -XX:G1HeapRegionSize=16M \  # Tamaño de región G1
     -XX:InitiatingHeapOccupancyPercent=45 \ # Iniciar concurrent GC temprano
     -XX:G1ReservePercent=10 \   # Reserva para evacuación
     -XX:+ParallelRefProcEnabled \ # Paralelizar procesamiento de referencias
     -Xlog:gc*:file=gc.log:time,uptime:filecount=5,filesize=10M \ # GC logging
     -XX:+HeapDumpOnOutOfMemoryError \ # Dump en OOM
     -XX:HeapDumpPath=/var/log/heapdump.hprof \
     -jar registraduria.jar
```

**Comparación de GC Strategies**:

| GC | Throughput | Latencia p99 | Pausas Max | Uso Recomendado |
|----|-----------|--------------|------------|-----------------|
| **G1GC** (recomendado) | Alto | Baja | <200ms | Aplicaciones con SLO de latencia |
| ZGC | Muy Alto | Muy Baja | <10ms | Aplicaciones críticas (requiere JDK 15+) |
| Parallel GC | Muy Alto | Alta | >500ms | Batch processing |
| Serial GC | Bajo | Muy Alta | >1s | Solo para desarrollo |

**Validar Mejora**:

```bash
# Analizar GC logs
jstat -gc <PID> 1000  # Cada segundo

# Visualizar con GC Viewer
java -jar gcviewer.jar gc.log
```

**Impacto Esperado**:
- GC pauses: 50-100ms → **<50ms**
- Latencia max: 1892.4 ms → **~800 ms** (-58%)
- p95 latency: -10%

**Esfuerzo**: Medio (4 horas de testing)  
**ROI**: ⭐⭐⭐ Medio

---

### 6. Implementar Caché con Redis

**Problema**: Validaciones repetitivas (ej: verificar duplicados) generan queries innecesarias.

**Escenario de Uso**:
- Cache de personas ya registradas
- Cache de resultados de validación
- TTL corto (5-10 minutos)

**Implementación**:

#### Paso 1: Agregar Dependencias

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>
```

#### Paso 2: Configurar Redis

```properties
# application.properties
spring.cache.type=redis
spring.redis.host=localhost
spring.redis.port=6379
spring.redis.timeout=2000
spring.redis.jedis.pool.max-active=50
spring.redis.jedis.pool.max-idle=10
```

#### Paso 3: Habilitar Caché

```java
// Application.java
@SpringBootApplication
@EnableCaching
public class RegistraduriaApplication {
    // ...
}

// service/PersonService.java
@Service
public class PersonService {
    
    @Cacheable(value = "persons", key = "#documentId")
    public Person findByDocumentId(String documentId) {
        return personRepository.findByDocumentId(documentId)
                .orElse(null);
    }
    
    @CacheEvict(value = "persons", key = "#person.documentId")
    public Person save(Person person) {
        return personRepository.save(person);
    }
}
```

**Impacto Esperado**:
- Cache hit rate: 70-80% (en carga repetitiva)
- Throughput: +50% (en escenarios con lecturas)
- p95 latency: -20-30% (si hay lecturas frecuentes)

**Limitación**: Beneficio es menor si solo hacemos escrituras (como en nuestros tests actuales).

**Esfuerzo**: Alto (1-2 días)  
**ROI**: ⭐⭐⭐⭐ Alto (si hay lecturas)

---

## 📊 Prioridad P3 - Observabilidad y Arquitectura

### 7. Implementar Monitoreo APM

**Objetivo**: Visibilidad completa del sistema en runtime.

**Stack Recomendado**:

#### Opción 1: Grafana + Prometheus (Open Source)

```yaml
# docker-compose.yml
services:
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=15d'

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana_data:/var/lib/grafana
```

```yaml
# prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'spring-boot'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['host.docker.internal:8080']
```

```properties
# application.properties
management.endpoints.web.exposure.include=health,metrics,prometheus
management.metrics.export.prometheus.enabled=true
```

**Dashboards Clave**:
- JVM Memory & GC
- HTTP Request Rate & Latency
- Database Connection Pool
- Thread Pool Utilization
- Error Rate by Endpoint

#### Opción 2: New Relic / Datadog (SaaS)

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.newrelic.agent.java</groupId>
    <artifactId>newrelic-api</artifactId>
    <version>8.0.0</version>
</dependency>
```

```bash
# Ejecutar con agente
java -javaagent:/path/to/newrelic.jar \
     -jar registraduria.jar
```

**Esfuerzo**: Medio (1 día)  
**ROI**: ⭐⭐⭐ Medio (visibilidad)

---

### 8. Procesamiento Asíncrono

**Problema**: Registro síncrono bloquea thread hasta completar DB write.

**Arquitectura Actual**:
```
Cliente → Controller → Service → DB → Response
         (bloqueado esperando DB)
```

**Arquitectura Propuesta**:
```
Cliente → Controller → Queue (Kafka/RabbitMQ) → Response (202 Accepted)
                          ↓
                       Worker → DB
```

**Implementación con RabbitMQ**:

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-amqp</artifactId>
</dependency>
```

```java
// controller/RegisterController.java
@PostMapping("/register")
public ResponseEntity<String> register(@RequestBody Person person) {
    String requestId = UUID.randomUUID().toString();
    rabbitTemplate.convertAndSend("registration.queue", person);
    return ResponseEntity.accepted()
            .body("{\"requestId\": \"" + requestId + "\", \"status\": \"PENDING\"}");
}

// worker/RegistrationWorker.java
@RabbitListener(queues = "registration.queue")
public void processRegistration(Person person) {
    personService.save(person);
    // Notificar resultado vía webhook/websocket
}
```

**Impacto Esperado**:
- Latencia percibida: -70% (respuesta inmediata)
- Throughput: +100% (no bloqueante)
- Resiliencia: mejor (retries automáticos)

**Trade-off**:
- Complejidad: aumenta significativamente
- Consistencia: eventual (no inmediata)
- Requiere: mecanismo de notificación de resultados

**Esfuerzo**: Alto (3-5 días)  
**ROI**: ⭐⭐⭐ Medio (solo si se necesita alta escalabilidad)

---

## 📋 Plan de Implementación

### Sprint 1 (Semana 1): Quick Wins

| Tarea | Responsable | Días | Blocker |
|-------|-------------|------|---------|
| ✅ Aumentar pool de conexiones | Backend | 0.5 | - |
| ✅ Configurar thread pool Tomcat | DevOps | 0.5 | - |
| 🔲 Agregar índices en BD | DBA | 1 | - |
| 🔲 Optimizar JVM (heap, GC) | DevOps | 1 | - |
| 🔲 Re-ejecutar Load Test | QA | 0.5 | Tareas anteriores |

**Resultado Esperado Sprint 1**:
- p95 latency: 687.9 ms → **~480 ms** (-30%)
- HTTP 500: 18 → **0**
- Throughput: 160.7 RPS → **~200 RPS** (+25%)

### Sprint 2 (Semana 2): Migración PostgreSQL

| Tarea | Responsable | Días | Blocker |
|-------|-------------|------|---------|
| 🔲 Setup PostgreSQL en Docker | DevOps | 0.5 | - |
| 🔲 Migrar esquema y datos | DBA | 1 | Setup completo |
| 🔲 Actualizar configuración app | Backend | 0.5 | Migración completa |
| 🔲 Testing funcional | QA | 1 | Config actualizada |
| 🔲 Re-ejecutar suite de performance | QA | 1 | Testing pass |

**Resultado Esperado Sprint 2**:
- p95 latency: ~480 ms → **~350 ms** (-27% adicional)
- Eficiencia: 44% → **~85%** (+41 puntos)
- Sistema: **GO** para producción

### Sprint 3 (Semana 3): Observabilidad

| Tarea | Responsable | Días | Blocker |
|-------|-------------|------|---------|
| 🔲 Setup Grafana + Prometheus | DevOps | 1 | - |
| 🔲 Configurar dashboards | DevOps | 1 | Setup completo |
| 🔲 Implementar alertas SLO | SRE | 1 | Dashboards listos |
| 🔲 Documentar runbooks | SRE | 1 | - |

**Resultado Esperado Sprint 3**:
- Visibilidad completa de métricas
- Alertas automáticas en violaciones de SLO
- MTTR reducido en 70%

---

## 🎯 Resultados Proyectados Finales

### Comparativa Before/After

| Métrica | Before (H2, sin tuning) | After (PostgreSQL + tuning) | Mejora |
|---------|-------------------------|------------------------------|--------|
| **Baseline p95** | 287.4 ms | ~250 ms | -13% |
| **Load p95** | 687.9 ms | **~350 ms** | **-49%** ✅ |
| **Stress p95** | 342.7 ms | ~280 ms | -18% |
| **HTTP 500 (Load)** | 18 | **0** | **-100%** ✅ |
| **Throughput (Load)** | 160.7 RPS | **~250 RPS** | **+56%** ✅ |
| **Eficiencia (Load)** | 44% | **~85%** | **+93%** ✅ |

### Cumplimiento de SLOs

```
┌─────────────────────────────────────────────┐
│ LOAD TEST - BEFORE                          │
│  ❌ p95 < 500 ms (687.9 ms, +37.6%)        │
│  ❌ p99 < 1000 ms (1024.3 ms, +2.4%)       │
│  ✅ Error rate < 1%                         │
│  ✅ Throughput > 150 RPS                    │
│                                              │
│ Resultado: FAIL (2/4 SLOs)                  │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│ LOAD TEST - AFTER (Proyectado)              │
│  ✅ p95 < 500 ms (~350 ms, -30%)           │
│  ✅ p99 < 1000 ms (~580 ms, -42%)          │
│  ✅ Error rate < 1% (0%)                    │
│  ✅ Throughput > 150 RPS (~250 RPS)        │
│                                              │
│ Resultado: PASS (4/4 SLOs) ✅              │
└─────────────────────────────────────────────┘
```

---

## 📚 Recursos y Referencias

- [PostgreSQL Performance Tuning](https://wiki.postgresql.org/wiki/Performance_Optimization)
- [HikariCP Configuration](https://github.com/brettwooldridge/HikariCP#configuration-knobs-baby)
- [Spring Boot Performance Tuning](https://spring.io/blog/2015/11/29/how-not-to-hate-spring-in-2016)
- [JVM Tuning Guide](https://docs.oracle.com/en/java/javase/17/gctuning/)
- [Grafana Best Practices](https://grafana.com/docs/grafana/latest/best-practices/)

---

[⬅️ Volver a Conclusiones](06-Conclusiones.md) | [➡️ Siguiente: Reflexión](08-Reflexion.md)
