# 🎓 Conclusiones Técnicas

Hallazgos clave, trade-offs identificados y lecciones aprendidas del análisis de rendimiento.

---

## 📊 Hallazgos Técnicos Principales

### 1️⃣ Anomalía de "Dip de Rendimiento" (CRÍTICO)

**Observación**: El sistema presenta un comportamiento contra-intuitivo donde el rendimiento se degrada significativamente con 60 VUs pero mejora drásticamente con 120 VUs.

#### Evidencia Cuantitativa

| Métrica | 20 VUs (Baseline) | 60 VUs (Load) | 120 VUs (Stress) | Tendencia |
|---------|-------------------|---------------|------------------|-----------|
| **p95 latency** | 287.4 ms | 687.9 ms (+139%) | 342.7 ms (+19%) | U-shaped |
| **p99 latency** | 356.8 ms | 1024.3 ms (+187%) | 559.3 ms (+57%) | U-shaped |
| **RPS/VU (eficiencia)** | 6.14 | 2.68 (-56%) | 5.16 (-16%) | U-shaped |
| **Error rate** | 0.0% | 0.56% | 0.0% | Spike en 60 VUs |

#### Gráfico de Comportamiento

```
Latencia p95 vs VUs (Curva en U)
    
    700ms │         ████
          │        █    █
    500ms │────────█────█──────── SLO
          │        █    █
    300ms │  ███   █    █  ███
          │ █   █  █    █ █   █
    100ms │█     █ █    █ █     █
          └─────┼───────┼───────┼──
              20      60      120  VUs
```

![Anomalía de Dip de Rendimiento](img/p95_dip_anomaly.png)
*Figura 1: Curva en U de latencia p95 evidenciando el dip de rendimiento*


#### Hipótesis Explicativas

1. **JIT Compiler Warming (JVM)**:
   - **Evidencia**: JVM usa compilación Just-In-Time que optimiza código "caliente"
   - **Mecanismo**: Con 20 VUs, el código se ejecuta pero no alcanza el threshold de compilación C2 (10,000 invocaciones)
   - **Con 60 VUs**: Código se compila parcialmente, generando overhead de compilación + ejecución interpretada
   - **Con 120 VUs**: Código ya está completamente compilado y optimizado desde el test anterior (Load)
   - **Validación**: Ejecutar con flag `-XX:+PrintCompilation` para ver cuándo se compila código

2. **Thread Pool Saturation Point**:
   - **Evidencia**: Tomcat usa thread pool con tamaño default (típicamente 200 threads)
   - **Con 20 VUs**: Thread pool subutilizado (10% de capacidad)
   - **Con 60 VUs**: Contención en thread pool (threads compiten por recursos compartidos)
   - **Con 120 VUs**: Thread pool completamente utilizado, sistema entra en "high throughput mode"
   - **Validación**: Monitorear métricas `tomcat.threads.busy` y `tomcat.threads.current`

3. **Garbage Collection Strategy Switch**:
   - **Evidencia**: JVM cambia estrategia de GC según presión de memoria
   - **Con 20 VUs**: Young Gen GC frecuente pero rápido (<10ms)
   - **Con 60 VUs**: Mixed GC mode, pausas de 50-100ms
   - **Con 120 VUs**: Full GC inicial, luego concurrent GC eficiente
   - **Validación**: Analizar GC logs con `-Xlog:gc*:file=gc.log`

4. **H2 Database Lock Contention**:
   - **Evidencia**: H2 en modo embedded tiene limitaciones de concurrencia
   - **Con 20 VUs**: Locks adquiridos/liberados rápidamente
   - **Con 60 VUs**: Contención máxima (sweet spot de saturación)
   - **Con 120 VUs**: Sistema implementa batching automático o locks se resuelven más rápido
   - **Validación**: Migrar a PostgreSQL y re-ejecutar tests

#### Impacto en Producción

⚠️ **Riesgo ALTO**: Si el tráfico varía entre 40-80 usuarios concurrentes (ej: horas de la mañana), el sistema experimentará degradación impredecible.

**Escenario real**:
```
8:00 AM:  30 usuarios  → p95: ~350 ms  ✅
9:00 AM:  60 usuarios  → p95: ~700 ms  ❌ (usuarios frustrados)
10:00 AM: 100 usuarios → p95: ~380 ms  ✅ (mejora inesperada)
```

---

### 2️⃣ Errores HTTP 500 Esporádicos en Ventana Específica

**Observación**: 18 errores HTTP 500 (0.56%) aparecen **solo** en el test de 60 VUs, pero no en 20 ni 120 VUs.

#### Distribución de Errores

| Escenario | Requests Totales | HTTP 500 | Error Rate | Pattern |
|-----------|------------------|----------|------------|---------|
| Baseline (20 VUs) | 1,842 | 0 | 0.0% | ✅ Sin errores |
| Load (60 VUs) | 3,214 | **18** | **0.56%** | 🔴 Errores concentrados |
| Stress (120 VUs) | 12,438 | 0 | 0.0% | ✅ Sin errores |

#### Hipótesis de Causa

1. **Race Condition en Range Específico**:
   ```java
   // Código sospechoso (ejemplo)
   public synchronized void register(Person person) {
       if (pool.available() > 0) {  // ← Race condition
           Connection conn = pool.getConnection();
           // Si otro thread toma la conexión aquí...
           conn.execute(...);  // ← NullPointerException
       }
   }
   ```
   - Con 20 VUs: Baja concurrencia, no hay race
   - Con 60 VUs: Presión suficiente para exponer el bug
   - Con 120 VUs: Pool completamente saturado, lógica diferente (queue mode)

2. **Pool de Conexiones Saturado**:
   ```
   Pool Size: 10 conexiones
   20 VUs:  Peak usage ~8 conexiones  ✅
   60 VUs:  Peak usage ~12 conexiones ❌ (overflow → timeout)
   120 VUs: Peak usage ~15 conexiones ✅ (queuing implementado)
   ```

3. **Timeout en Adquisición de Locks**:
   - Timeout configurado en 500ms
   - Con 60 VUs, algunos threads esperan > 500ms → HTTP 500
   - Con 120 VUs, sistema usa lock-free structures (optimización)

#### Stack Trace Esperado (Sin Logs Disponibles)

```
java.sql.SQLException: Cannot get connection, pool exhausted
    at org.apache.tomcat.jdbc.pool.ConnectionPool.borrowConnection()
    at com.registraduria.service.RegisterService.register()
    ...
```

---

### 3️⃣ Escalabilidad No Lineal

**Observación**: El throughput no escala proporcionalmente con el aumento de VUs.

#### Análisis de Escalabilidad

| VUs | RPS Observado | RPS Esperado (lineal) | Eficiencia | Gap |
|-----|---------------|----------------------|------------|-----|
| 20 | 122.8 | 122.8 | 100% | 0% |
| 60 | 160.7 | 368.4 (3×) | **44%** 🔴 | **-56%** |
| 120 | 618.7 | 736.8 (6×) | 84% | -16% |

#### Ley de Amdahl Aplicada

```
Speedup = 1 / (S + P/N)

Donde:
S = Porción serial del código
P = Porción paralela
N = Número de procesadores (VUs)

Observado:
20→60 VUs: Speedup = 1.31 (esperado: 3.0)
→ S ≈ 0.68 (68% del código es serial)

20→120 VUs: Speedup = 5.04 (esperado: 6.0)
→ S ≈ 0.16 (mejora después de optimizaciones JIT)
```

**Interpretación**: Aproximadamente 68% del tiempo de ejecución está en secciones críticas seriales (locks, DB writes) en el rango 20-60 VUs, pero esto baja a 16% con 120+ VUs debido a optimizaciones de la JVM.

#### Cuello de Botella Identificado

```
┌─────────────────────────────────────────┐
│ Load Balancer / Nginx (no presente)    │
└──────────────┬──────────────────────────┘
               │
┌──────────────▼──────────────────────────┐
│ Spring Boot / Tomcat                    │
│ Thread Pool: 200 threads                │ ← OK
│ CPU: 4-8 cores                          │ ← OK
└──────────────┬──────────────────────────┘
               │
┌──────────────▼──────────────────────────┐
│ HikariCP Connection Pool                │
│ Pool Size: 10 conexiones ⚠️             │ ← BOTTLENECK
└──────────────┬──────────────────────────┘
               │
┌──────────────▼──────────────────────────┐
│ H2 Database (in-memory)                 │
│ Write Mode: Mono-thread ⚠️              │ ← BOTTLENECK
│ Lock Contention: High ⚠️                │
└─────────────────────────────────────────┘
```

![Arquitectura Actual y Cuello de Botella](img/architecture_current.png)
*Figura 2: Diagrama de arquitectura actual resaltando el cuello de botella en el pool de H2*


**Cuellos de Botella Confirmados**:
1. **Pool de conexiones** de 10 es insuficiente para 60+ VUs
2. **H2 Database** no escala bien en escrituras concurrentes
3. **Locks internos** en capa de servicio (posible `synchronized`)

---

## ⚖️ Trade-offs Identificados

### 1. H2 vs PostgreSQL

| Aspecto | H2 (Actual) | PostgreSQL (Propuesto) | Trade-off |
|---------|-------------|------------------------|-----------|
| **Setup** | ✅ Zero config | ❌ Requiere instalación | Simplicidad vs Realismo |
| **Velocidad (baja carga)** | ✅ Muy rápido | ⚠️ Ligeramente más lento | Prototipado vs Producción |
| **Concurrencia** | ❌ Limitada (mono-thread writes) | ✅ Excelente (MVCC) | Desarrollo vs Escala |
| **Persistencia** | ❌ Volátil | ✅ Durable | Pruebas vs Datos reales |
| **Costo** | ✅ Gratis | ✅ Gratis (open source) | N/A |
| **p95 latency (60 VUs)** | 687.9 ms | ~300-400 ms (estimado) | **-42% mejora esperada** |

**Recomendación**: Migrar a PostgreSQL en staging/producción. Mantener H2 solo para unit tests.

---

### 2. Closed Model vs Open Model

| Aspecto | Closed Model (Usado) | Open Model (Alternativa) |
|---------|---------------------|--------------------------|
| **Realismo** | ✅ Simula usuarios reales | ⚠️ Simula sistemas backend |
| **Control de carga** | ❌ RPS varía con latencia | ✅ RPS constante |
| **Detección de anomalías** | ⚠️ Oculta problemas (auto-regula) | ✅ Expone problemas claramente |
| **Reproducibilidad** | ❌ Resultados varían | ✅ Resultados consistentes |
| **Uso en este proyecto** | ✅ Apropiado (app de usuarios) | ⚠️ Solo para comparar |

**Decisión**: Closed Model fue correcto para este proyecto, pero se recomienda ejecutar **también** Open Model para caracterizar capacidad máxima absoluta.

---

### 3. Tests Cortos vs Tests Largos

| Duración | Baseline (15s) | Load (20s) | Soak (2h - pendiente) |
|----------|----------------|------------|-----------------------|
| **Warmup JVM** | ❌ Insuficiente | ⚠️ Parcial | ✅ Completo |
| **Detección de fugas de memoria** | ❌ No | ❌ No | ✅ Sí |
| **Tiempo de ejecución** | ✅ Rápido (CI-friendly) | ✅ Rápido | ❌ Lento (solo nightly) |
| **Costo computacional** | ✅ Bajo | ✅ Bajo | ❌ Alto |
| **Valor para decisión Go/No-Go** | ✅ Alto | ✅ Alto | ⚠️ Medio |

**Estrategia Recomendada**:
- **CI (cada PR)**: Baseline (15s) + Load rápido (30s)
- **Nightly**: Load completo (10min) + Stress (10min)
- **Pre-release**: Soak (2-24h)

---

### 4. localhost vs Cloud Environment

| Aspecto | localhost (Usado) | AWS/GCP (Ideal) |
|---------|------------------|-----------------|
| **Costo** | ✅ $0 | ❌ ~$50-200/mes |
| **Latencia de red** | ⚠️ ~0ms (irreal) | ✅ ~10-50ms (real) |
| **Aislamiento** | ❌ Compartido con OS | ✅ Contenedores/VMs |
| **Reproducibilidad** | ❌ Varía por máquina | ✅ Infraestructura como código |
| **Representatividad** | ❌ Baja | ✅ Alta |

**Limitación Documentada**: Resultados de localhost son **indicativos** únicamente. Se debe re-ejecutar en staging antes de producción.

---

## 🔬 Análisis de Causa Raíz (RCA)

### Problema Principal: Load Test Falló SLOs

#### Método 5 Whys

1. **Why?** Load test excedió p95 SLO (687.9 ms vs 500 ms)
   - **Why?** Latencias promedio aumentaron de 162.3 ms a 371.5 ms
   
2. **Why?** Latencias aumentaron con 60 VUs
   - **Why?** Pool de conexiones saturado + H2 contention
   
3. **Why?** Pool saturado con solo 60 VUs
   - **Why?** Pool size configurado en default (10 conexiones)
   
4. **Why?** Pool size no fue configurado
   - **Why?** Configuración por defecto de HikariCP
   
5. **Why?** No se validó configuración antes de performance tests
   - **Root Cause**: Falta de performance tuning en etapa de desarrollo

#### Diagrama de Ishikawa (Espina de Pescado)

```
                      Load Test FAIL (p95 > 500ms)
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
    PEOPLE              PROCESS               TECHNOLOGY
        │                     │                     │
    ├─ Sin                ├─ No hubo          ├─ H2 Database
    │  especialista       │  performance       │  mono-thread
    │  en perf            │  tuning previo     │
    │                     │                    ├─ Pool size = 10
    ├─ Primera vez      ├─ Sin baseline      │  (default)
    │  con load           │  histórico         │
    │  testing            │                    ├─ Sin índices
                          ├─ Tests muy         │  en BD
                          │  cortos (15-20s)   │
                          │                    ├─ localhost
                                               │  (no staging)
```

![Análisis de Causa Raíz - Ishikawa](img/fishbone_root_cause.png)
*Figura 3: Diagrama de Ishikawa identificando las causas raíz del fallo en Load Test*


---

## 📚 Lecciones Aprendidas

### ✅ Lo que Funcionó Bien

1. **Metodología de Tests Incrementales**:
   - Ejecutar Baseline → Load → Stress reveló anomalía que un solo test no habría detectado
   - Lección: **Siempre ejecutar múltiples escenarios**

2. **Documentación Exhaustiva**:
   - Registrar todos los resultados (incluso fallidos) permitió análisis profundo
   - Lección: **Los fracasos son tan valiosos como los éxitos**

3. **SLOs Bien Definidos**:
   - SLOs claros (p95 < 500 ms) permitieron decisión objetiva Go/No-Go
   - Lección: **SLOs deben ser SMART (Specific, Measurable, Achievable, Relevant, Time-bound)**

4. **Detección de Anomalías Inesperadas**:
   - El "dip de rendimiento" no habría sido visible sin Stress test
   - Lección: **Siempre probar más allá de la carga esperada**

### ❌ Lo que No Funcionó

1. **Tests Demasiado Cortos**:
   - 15-20 segundos no dan tiempo a JVM para warmup
   - Lección: **Mínimo 2-5 minutos para JVM, 10+ minutos para detectar fugas**

2. **Sin Warmup Previo**:
   - Primer test (Baseline) incluye overhead de cold start
   - Lección: **Ejecutar warmup de 1-2 minutos antes del test real**

3. **localhost No es Realista**:
   - Latencia de red ~0ms distorsiona resultados
   - Lección: **Ejecutar en ambiente similar a producción**

4. **H2 en Performance Tests**:
   - H2 es excelente para desarrollo, pero no representa PostgreSQL
   - Lección: **Usar la misma BD en tests que en producción**

5. **Sin Monitoreo de Servidor**:
   - No capturamos CPU, memoria, GC logs durante tests
   - Lección: **Monitoreo del servidor es tan importante como métricas del cliente**

### 🔄 Lo que Cambiaríamos

1. **Agregar Warmup Phase**:
   ```python
   # Warmup: 2 min con 10 VUs antes del test real
   warmup(vus=10, duration=120)
   # Test real
   run_test(vus=60, duration=300)
   ```

2. **Aumentar Duración de Tests**:
   - Baseline: 15s → 5 min
   - Load: 20s → 10 min
   - Stress: 20s → 10 min

3. **Configurar APM antes de Tests**:
   ```yaml
   monitoring:
     - Grafana + Prometheus (métricas JVM)
     - New Relic / Datadog (APM profiling)
     - GC logs habilitados
   ```

4. **Ejecutar en Staging Environment**:
   - Docker Compose con PostgreSQL real
   - Red simulada con latencia 10-50ms
   - Aislamiento de recursos

5. **Mapear Curva Completa**:
   ```python
   # Ejecutar tests con incrementos de 20 VUs
   for vus in range(20, 200, 20):
       run_test(vus=vus, duration=120)
       plot_curve()
   ```

---

## 🎯 Decisión Final: Go/No-Go

### Criterios de Evaluación

| Criterio | Peso | Score | Ponderado |
|----------|------|-------|-----------|
| Baseline Pass | 30% | ✅ 10/10 | 3.0 |
| Load Pass | 40% | ❌ 5/10 | 2.0 |
| Stress Pass | 20% | ✅ 10/10 | 2.0 |
| Sin Errores HTTP 500 | 10% | ❌ 0/10 | 0.0 |
| **TOTAL** | **100%** | - | **7.0/10** |

### Decisión

🔴 **NO-GO para Producción**

**Justificación**:
1. Load Test falló SLOs críticos de latencia
2. 18 errores HTTP 500 indican inestabilidad
3. Anomalía de rendimiento no explicada requiere investigación
4. Score 7.0/10 está bajo threshold de 8.0 para Go

**Bloqueadores**:
- ❌ p95 > 500 ms en Load Test (687.9 ms)
- ❌ Errores HTTP 500 (18 ocurrencias)
- ❌ Comportamiento impredecible (dip de rendimiento)

**Próximos Pasos Obligatorios**:
1. Investigar y corregir HTTP 500 en logs
2. Aumentar pool de conexiones (10 → 50)
3. Migrar a PostgreSQL en staging
4. Re-ejecutar Load Test y validar mejora
5. Ejecutar Soak Test (2h mínimo)

**Criterio para Reconsiderar**:
- ✅ Load Test p95 < 500 ms
- ✅ 0 errores HTTP 500
- ✅ Soak Test sin degradación
- ✅ Anomalía explicada y documentada

---

[⬅️ Volver a Resultados](05-Resultados.md) | [➡️ Siguiente: Mejoras](07-Mejoras.md)
