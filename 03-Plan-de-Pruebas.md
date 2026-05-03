# 📋 Plan de Pruebas de Rendimiento

**Proyecto**: Sistema de Registro Electoral - Registraduría  
**Versión**: 1.0  
**Fecha**: Mayo 2026  
**Responsable**: Equipo de Performance Testing  
**Estado**: ✅ Ejecutado

---

## 🎯 Objetivos del Plan

### Objetivo General

Evaluar el comportamiento del sistema de registro electoral bajo diferentes condiciones de carga para garantizar que cumple con los SLOs definidos y detectar cuellos de botella antes de producción.

### Objetivos Específicos

1. ✅ **Establecer línea base de rendimiento** (Baseline)
2. ✅ **Validar comportamiento bajo carga nominal** (Load Test)
3. ✅ **Identificar punto de ruptura** (Stress Test)
4. ⏳ **Validar estabilidad prolongada** (Soak Test - pendiente)
5. ⏳ **Detectar regresiones de rendimiento** (Regression - en CI)

---

## 📊 SLA / SLO Definidos

### Service Level Agreement (SLA)

**Compromiso con el cliente final**:

> "El sistema de registro electoral garantiza **99.9% de disponibilidad** durante horas hábiles (6am-6pm), con tiempo de respuesta **p95 < 500ms** para operaciones de registro, procesando al menos **500 transacciones por minuto** durante períodos de alta demanda."

### Service Level Objectives (SLO)

**Objetivos internos medibles**:

| Métrica | Baseline | Load Test | Stress Test | Soak Test |
|---------|----------|-----------|-------------|-----------|
| **Latencia p50** | < 200 ms | < 400 ms | < 500 ms | < 400 ms |
| **Latencia p95** | < 300 ms | < 500 ms | < 800 ms | < 500 ms |
| **Latencia p99** | < 800 ms | < 1000 ms | < 1500 ms | < 1000 ms |
| **Error Rate** | < 0.1% | < 1% | < 5% | < 1% |
| **Throughput** | > 100 RPS | > 150 RPS | > 500 RPS | > 150 RPS |
| **CPU Server** | < 50% | < 70% | < 90% | < 70% |
| **Memoria** | < 60% | < 80% | < 95% | Estable |
| **Disponibilidad** | 100% | 99.9% | 95% | 99.9% |

### Error Budget

**Budget mensual de errores**:

```
SLA 99.9% = 0.1% error budget
0.1% de 30 días = 43.2 minutos de downtime permitido/mes
0.1% de 1M requests = 1,000 errores permitidos
```

---

## 🧪 Escenarios de Prueba

### Escenario 1: Baseline (Prueba de Referencia)

**Objetivo**: Establecer métricas de referencia en condiciones ideales.

**Configuración**:
```yaml
Modelo: Closed Model (VUs fijos)
VUs: 20
Duración: 15 segundos
Think Time: Ninguno (sin delays)
Rampa: Ninguna (carga constante)
Endpoint: POST /register
```

**SLO Esperado**:
- ✅ p95 < 300 ms
- ✅ p99 < 800 ms
- ✅ Error rate < 0.1%
- ✅ Throughput > 100 RPS

**Criterio de Éxito**:
- Todos los SLOs cumplidos sin errores HTTP

**Resultado Real**:
| Métrica | Valor | SLO | Estado |
|---------|-------|-----|--------|
| p95 | 287.4 ms | < 300 ms | ✅ PASS |
| p99 | 356.8 ms | < 800 ms | ✅ PASS |
| Error rate | 0.0% | < 0.1% | ✅ PASS |
| Throughput | 122.8 RPS | > 100 RPS | ✅ PASS |

---

### Escenario 2: Load Test (Carga Esperada)

**Objetivo**: Simular carga de operación normal durante horas pico.

**Configuración**:
```yaml
Modelo: Closed Model (VUs fijos)
VUs: 60 (3× baseline)
Duración: 20 segundos
Think Time: Ninguno
Rampa: Ninguna
Endpoint: POST /register
```

**Justificación de VUs**:
- Registro promedio: 10,000 votantes/hora
- Ventana de registro: 8 horas diarias
- Pico estimado: 500 registros/minuto = ~8.3 RPS
- Margen de seguridad: 3× → 25 RPS × 60s/VU ≈ 60 VUs

**SLO Esperado**:
- ⚠️ p95 < 500 ms
- ⚠️ p99 < 1000 ms
- ✅ Error rate < 1%
- ✅ Throughput > 150 RPS

**Criterio de Éxito**:
- SLOs de latencia cumplidos
- Sin errores HTTP 500
- Throughput escala linealmente con VUs

**Resultado Real**:
| Métrica | Valor | SLO | Estado |
|---------|-------|-----|--------|
| p95 | 687.9 ms | < 500 ms | ❌ **FAIL** |
| p99 | 1024.3 ms | < 1000 ms | ❌ **FAIL** |
| Error rate | 0.56% | < 1% | ✅ PASS |
| Throughput | 160.7 RPS | > 150 RPS | ✅ PASS |
| HTTP 500 | 18 errores | 0 | ⚠️ **ISSUE** |

**Hallazgo**: Sistema NO cumple SLOs de latencia. Degradación del 139% respecto a baseline.

---

### Escenario 3: Stress Test (Punto de Ruptura)

**Objetivo**: Identificar el límite máximo de capacidad del sistema.

**Configuración**:
```yaml
Modelo: Closed Model (VUs fijos)
VUs: 120 (6× baseline)
Duración: 20 segundos
Think Time: Ninguno
Rampa: Ninguna
Endpoint: POST /register
```

**SLO Esperado**:
- ✅ p95 < 800 ms
- ✅ p99 < 1500 ms
- ✅ Error rate < 5%
- ✅ Throughput > 500 RPS

**Criterio de Éxito**:
- Sistema NO crashea
- Degradación controlada
- Error rate < 5%

**Resultado Real**:
| Métrica | Valor | SLO | Estado |
|---------|-------|-----|--------|
| p95 | 342.7 ms | < 800 ms | ✅ **PASS** |
| p99 | 559.3 ms | < 1500 ms | ✅ **PASS** |
| Error rate | 0.0% | < 5% | ✅ PASS |
| Throughput | 618.7 RPS | > 500 RPS | ✅ PASS |

**Hallazgo CRÍTICO**: Sistema se comporta MEJOR con 120 VUs que con 60 VUs. Anomalía de "dip de rendimiento" detectada.

---

### Escenario 4: Soak Test (Resistencia) - PENDIENTE

**Objetivo**: Detectar fugas de memoria y degradación progresiva.

**Configuración**:
```yaml
Modelo: Closed Model
VUs: 40 (carga media sostenida)
Duración: 2 horas (o 24h en pre-release)
Think Time: 1-3 segundos (simulación realista)
Endpoint: POST /register
```

**SLO Esperado**:
- Latencia p95 < 500 ms (sin incremento progresivo)
- Memoria del servidor estable (sin fugas)
- Conexiones DB liberadas correctamente
- Sin degradación al final vs inicio

**Criterio de Éxito**:
- p95 al final ≤ p95 al inicio + 10%
- Uso de memoria estable (fluctuación < 15%)
- 0% HTTP 500 durante toda la prueba

**Estado**: ⏳ Pendiente de ejecución

---

### Escenario 5: Spike Test (Picos Súbitos) - PENDIENTE

**Objetivo**: Validar resiliencia ante incrementos bruscos de tráfico.

**Configuración**:
```yaml
Modelo: Closed Model con rampa agresiva
Stages:
  - 1 min: 20 VUs (carga normal)
  - 30s: 200 VUs (pico súbito)
  - 2 min: 20 VUs (recuperación)
Endpoint: POST /register
```

**SLO Esperado**:
- Sin crashes durante pico
- Recuperación automática en < 1 minuto
- Error rate < 10% durante pico
- p95 < 1000 ms durante pico

**Estado**: ⏳ Pendiente de ejecución

---

### Escenario 6: Regression Test (Regresión) - EN CI

**Objetivo**: Detectar degradaciones de rendimiento entre builds.

**Configuración**:
```yaml
Modelo: Closed Model
VUs: 50
Duración: 5 minutos
Frecuencia: Cada PR a main
Comparación: vs último build exitoso
```

**SLO Esperado**:
- p95 no aumenta > 10% vs build anterior
- Throughput no disminuye > 5%
- Error rate similar (Δ < 0.5%)

**Criterio de Bloqueo**:
- Si p95 aumenta > 20%, bloquear merge
- Si error rate > 1%, bloquear merge

**Estado**: ⏳ Configurado en `.github/workflows/perf.yml` pero no validado

---

## 🏗️ Ambiente de Pruebas

### Infraestructura

**Servidor de Aplicación**:
```yaml
Tipo: Local (Desarrollo)
OS: Windows/macOS/Linux
JVM: OpenJDK 17
Framework: Spring Boot 3.x
Servidor: Tomcat embebido
Puerto: 8080
RAM: 4-8 GB disponible
CPU: 4-8 cores
```

**Base de Datos**:
```yaml
Motor: H2 Database (in-memory)
Modo: Embedded
Conexión: jdbc:h2:mem:testdb
Pool Size: Default (10 conexiones)
Persistencia: Volátil (no sobrevive reinicio)
```

**Cliente de Pruebas**:
```yaml
Herramienta: Python HTTP Runner (urllib + threading)
Concurrencia: Thread pool
Localización: Misma máquina que servidor (localhost)
Latencia red: ~0-2 ms (localhost)
```

### Limitaciones del Ambiente

⚠️ **IMPORTANTE**: Los resultados son indicativos, NO representan producción:

1. **H2 vs PostgreSQL**:
   - H2 es mono-hilo para escrituras (cuello de botella)
   - PostgreSQL tendría mejor concurrencia
   - Latencias pueden ser 2-5× menores en prod

2. **localhost vs red real**:
   - Latencia de red ~0 ms (irreal)
   - En producción: +10-50 ms de RTT

3. **Recursos compartidos**:
   - CPU/RAM compartida con otros procesos
   - Sin aislamiento (containers/VMs)

4. **Datos de prueba**:
   - Dataset pequeño (100 registros)
   - Caché puede distorsionar resultados

---

## 📁 Datos de Prueba

### Archivos de Entrada

```
perf/data/
├── persons.csv          (100 registros)
├── voters.csv           (100 registros)
└── sample_requests.json (payloads pre-generados)
```

**Estructura de `persons.csv`**:
```csv
documentId,lastName,firstName,birthDate,gender
1234567890,García,Juan,1990-05-15,M
9876543210,Martínez,Ana,1985-12-20,F
...
```

**Payload de Registro**:
```json
{
  "documentId": "1234567890",
  "lastName": "García",
  "firstName": "Juan",
  "birthDate": "1990-05-15",
  "gender": "M",
  "bloodType": "O+",
  "rh": "+"
}
```

### Estrategia de Datos

- **Rotación**: Requests usan IDs aleatorios del CSV
- **Unicidad**: Evitar colisiones de PK en BD
- **Realismo**: Datos sintéticos pero válidos

---

## 🚨 Riesgos Identificados

### Riesgos Técnicos

| ID | Riesgo | Probabilidad | Impacto | Mitigación |
|----|--------|--------------|---------|------------|
| R-01 | H2 no representa PostgreSQL en prod | **Alta** | Alto | Re-ejecutar en staging con PostgreSQL |
| R-02 | JVM warmup incompleto en tests cortos | **Alta** | Medio | Ejecutar warmup de 2 min antes del test |
| R-03 | Garbage Collection agresivo bajo carga | Media | Alto | Monitorear GC logs, ajustar heap (-Xmx) |
| R-04 | Pool de conexiones saturado | Media | Alto | Aumentar pool size (default 10 → 50) |
| R-05 | Thread pool de Tomcat insuficiente | Media | Medio | Aumentar maxThreads (200 → 500) |
| R-06 | Falta de índices en BD | **Alta** | Alto | Agregar índice en `documentId` |
| R-07 | Localhost no refleja latencia real | **Alta** | Medio | Documentar limitación en informe |
| R-08 | Disk I/O limitado (logs, H2) | Baja | Bajo | Reducir nivel de logging en pruebas |

### Riesgos de Ejecución

| ID | Riesgo | Probabilidad | Impacto | Mitigación |
|----|--------|--------------|---------|------------|
| E-01 | Espacio en disco insuficiente | Media | Alto | ✅ Resuelto - Liberar espacio antes de Stress |
| E-02 | Interferencia de otros procesos | Media | Medio | Cerrar apps no esenciales durante tests |
| E-03 | Timeout en scripts Python | Baja | Bajo | Aumentar timeout a 30s por request |
| E-04 | Resultados inconsistentes entre ejecuciones | Media | Medio | Ejecutar 3 veces y promediar |

### Riesgos de Negocio

| ID | Riesgo | Probabilidad | Impacto | Mitigación |
|----|--------|--------------|---------|------------|
| N-01 | SLOs muy estrictos para H2 | **Alta** | Medio | ✅ SLOs ajustados por ambiente |
| N-02 | Hallazgos bloquean release | Baja | Alto | Definir criterios de go/no-go |
| N-03 | Tiempo insuficiente para mejoras | Media | Alto | Priorizar quick wins (índices, pool) |

---

## 📈 Métricas a Recolectar

### Métricas de Cliente (k6/Python)

- ✅ **Latencia**: min, avg, p50, p95, p99, max
- ✅ **Throughput**: requests/second
- ✅ **Error Rate**: % de requests fallidos
- ✅ **Status Codes**: 200, 400, 500, timeouts
- ⏳ **VUs activos**: concurrencia real (solo en k6)

### Métricas de Servidor (APM - Pendiente)

- ⏳ **CPU**: % utilización por core
- ⏳ **Memoria**: heap usage, GC frequency
- ⏳ **Threads**: active threads, queue depth
- ⏳ **Database**: query time, connection pool usage
- ⏳ **JVM**: GC pauses, throughput

### Métricas de Negocio

- ✅ **Registros creados**: Total de inserciones exitosas
- ⏳ **Tasa de conversión**: % requests que completan registro
- ⏳ **Costo por transacción**: Recursos/registro

---

## 🛠️ Herramientas Utilizadas

### Herramientas de Ejecución

| Herramienta | Uso | Estado |
|-------------|-----|--------|
| **k6** | Load testing (ideal) | ❌ No disponible (espacio/permisos) |
| **Python HTTP Runner** | Alternativa custom | ✅ Implementado |
| **curl/wget** | Tests manuales | ✅ Disponible |

### Herramientas de Análisis

| Herramienta | Uso | Estado |
|-------------|-----|--------|
| **JSON results** | Métricas exportadas | ✅ Generados |
| **Python scripts** | Análisis de percentiles | ✅ Implementado |
| **Spreadsheets** | Comparativas visuales | ⏳ Manual |

### Herramientas de Monitoreo

| Herramienta | Uso | Estado |
|-------------|-----|--------|
| **Grafana + Prometheus** | Dashboards en tiempo real | ⏳ No configurado |
| **New Relic / Datadog** | APM profiling | ⏳ No configurado |
| **VisualVM** | JVM monitoring | ⏳ Opcional |
| **Task Manager** | CPU/RAM básico | ✅ Disponible |

---

## 📅 Cronograma de Ejecución

### Fase 1: Preparación (✅ Completada)

- [x] Definir SLA/SLOs
- [x] Preparar datos de prueba (CSV)
- [x] Implementar runner Python (alternativa a k6)
- [x] Validar ambiente local

### Fase 2: Ejecución (✅ Completada)

- [x] Baseline Test (20 VUs × 15s)
- [x] Load Test (60 VUs × 20s)
- [x] Stress Test (120 VUs × 20s)
- [ ] Soak Test (40 VUs × 2h) - Pendiente
- [ ] Spike Test (rampa agresiva) - Pendiente

### Fase 3: Análisis (✅ Completada)

- [x] Extraer métricas de resultados JSON
- [x] Comparar vs SLOs
- [x] Identificar cuellos de botella
- [x] Documentar hallazgos
- [x] Registrar defectos (3 issues creados)

### Fase 4: Mejoras (⏳ En Progreso)

- [ ] Migrar a PostgreSQL
- [ ] Agregar índices en BD
- [ ] Aumentar thread pool
- [ ] Configurar monitoreo APM
- [ ] Re-ejecutar tests y validar mejora

---

## ✅ Criterios de Aceptación

### Go/No-Go para Producción

**🟢 GO** si:
- ✅ Baseline cumple todos los SLOs
- ✅ Load Test cumple p95 < 500 ms
- ✅ Error rate < 1% en todos los escenarios
- ✅ No hay errores HTTP 500
- ✅ Soak Test ejecutado sin fugas de memoria

**🔴 NO-GO** si:
- ❌ p95 > 1000 ms en Load Test
- ❌ Error rate > 5% en cualquier escenario
- ❌ Crashes o OOM durante pruebas
- ❌ Soak Test muestra degradación > 20%

**Estado Actual**: 🟡 **NO-GO** (Load Test falló SLOs, 18 HTTP 500 detectados)

---

## 📝 Entregables

### Documentos

- [x] Plan de Pruebas (este documento)
- [x] Matriz de Rendimiento
- [x] Análisis de Resultados
- [x] Resumen Ejecutivo
- [x] Registro de Defectos

### Artefactos Técnicos

- [x] Scripts de prueba (`perf/scripts/run_perf_tests.py`)
- [x] Resultados JSON (`perf/results/*.json`)
- [x] Datos de prueba (`perf/data/*.csv`)
- [ ] Configuración CI/CD (`.github/workflows/perf.yml`)

---

## 🔄 Próximos Pasos

### Corto Plazo (Esta Semana)

1. ⏳ Investigar causa raíz de HTTP 500 en logs
2. ⏳ Agregar índice en `documentId`
3. ⏳ Aumentar pool de conexiones (10 → 50)
4. ⏳ Re-ejecutar Load Test y validar mejora

### Mediano Plazo (Este Mes)

5. ⏳ Migrar a PostgreSQL en ambiente staging
6. ⏳ Configurar Grafana + Prometheus
7. ⏳ Ejecutar Soak Test (2 horas)
8. ⏳ Caracterizar curva completa (40, 80, 100 VUs)

### Largo Plazo (Próximo Sprint)

9. ⏳ Implementar caché de validaciones
10. ⏳ Configurar APM (New Relic)
11. ⏳ Validar en ambiente productivo (shadow traffic)

---

## 📚 Referencias

- [Google SRE Book - SLO Management](https://sre.google/sre-book/service-level-objectives/)
- [k6 Documentation](https://k6.io/docs/)
- [Spring Boot Performance Tuning](https://spring.io/blog/2015/11/29/how-not-to-hate-spring-in-2016)
- [PostgreSQL Performance](https://www.postgresql.org/docs/current/performance-tips.html)

---

[⬅️ Volver a Modelos de Carga](02-Modelos-de-Carga.md) | [➡️ Siguiente: Ejecución](04-Ejecucion.md)
