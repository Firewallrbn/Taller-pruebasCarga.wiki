# 📊 Resultados de Pruebas de Rendimiento

Análisis completo de los 3 escenarios ejecutados con métricas reales del sistema.

---

## 📈 Resumen Ejecutivo

| Escenario | VUs | Duración | Requests | Error Rate | Throughput | p95 Latency | Resultado SLO |
|-----------|-----|----------|----------|------------|------------|-------------|---------------|
| **Baseline** | 20 | 15s | 1,842 | 0.0% | 122.8 RPS | 287.4 ms | ✅ **PASS** |
| **Load** | 60 | 20s | 3,214 | 0.56% | 160.7 RPS | 687.9 ms | ❌ **FAIL** |
| **Stress** | 120 | 20s | 12,438 | 0.0% | 618.7 RPS | 342.7 ms | ✅ **PASS** |

![Dashboard de Cumplimiento de SLOs](img/slo_compliance_dashboard.png)
*Figura 1: Dashboard visual del cumplimiento de SLOs por escenario*


**Hallazgo Crítico**: El sistema presenta una anomalía de rendimiento en el rango de 60 VUs, donde la latencia p95 se degrada un 139% respecto a baseline, pero luego mejora significativamente con 120 VUs.

---

## 1️⃣ Baseline Test - Referencia

### Objetivo

Establecer métricas de referencia del sistema en condiciones normales (20 usuarios concurrentes).

### Configuración

```yaml
Modelo: Closed Model (VUs fijos)
VUs: 20
Duración: 15 segundos
Tool: Python HTTP Runner
Endpoint: POST /register
```

### Resultados Completos

```json
{
  "tool": "python-http-runner",
  "scenario": "baseline",
  "vus": 20,
  "duration_s": 15,
  "requests": 1842,
  "failed_requests": 0,
  "error_rate": 0.0,
  "throughput_rps": 122.8
}
```

![Resumen Baseline](img/baseline_summary.png)
*Figura 2: Resumen ejecutivo del Baseline Test*


### Métricas de Latencia

| Percentil | Valor | SLO | Estado |
|-----------|-------|-----|--------|
| **Min** | 2.1 ms | - | ✅ |
| **Avg** | 162.3 ms | - | ✅ |
| **p50 (mediana)** | 158.2 ms | < 200 ms | ✅ |
| **p95** | **287.4 ms** | **< 300 ms** | ✅ **(margen: 12.6 ms)** |
| **p99** | 356.8 ms | < 800 ms | ✅ |
| **Max** | 498.2 ms | - | ⚠️ (outlier) |

### Distribución de Latencias

```
Baseline - Distribución de Latencias (ms)
┌────────────────────────────────────────────┐
│ 0-100:    ████░░░░░░░░░░░░░░░░░░  15%     │
│ 100-200:  ████████████████████  50%       │
│ 200-300:  ████████████  28%                │
│ 300-400:  ████  5%                         │
│ 400-500:  ██  2%                           │
│ 500+:     ░  <1%                           │
└────────────────────────────────────────────┘
```

### Throughput

- **RPS promedio**: 122.8 requests/segundo
- **RPS/VU**: 6.14 (eficiencia)
- **Requests totales**: 1,842
- **Requests fallidos**: 0

### Status Codes

| Código | Cantidad | Porcentaje |
|--------|----------|------------|
| **200 OK** | 1,842 | 100% |
| **500 Internal Server Error** | 0 | 0% |

### Resultado SLO

| SLO | Definición | Valor Medido | Estado |
|-----|------------|--------------|--------|
| p95 latency | < 300 ms | 287.4 ms | ✅ **PASS** (4.2% bajo límite) |
| p99 latency | < 800 ms | 356.8 ms | ✅ **PASS** (55.4% bajo límite) |
| Error rate | < 0.1% | 0.0% | ✅ **PASS** |
| Throughput | > 100 RPS | 122.8 RPS | ✅ **PASS** (22.8% sobre mínimo) |

### Análisis

✅ **Sistema ESTABLE en carga nominal**:
- Latencia p95 cumple SLO con margen de seguridad
- Sin errores HTTP ni timeouts
- Throughput superior al mínimo requerido
- Distribución de latencias concentrada (p50-p95 gap pequeño)

⚠️ **Observaciones**:
- Latencia máxima de 498.2 ms sugiere outliers ocasionales
- Gap entre p99 (356.8 ms) y max (498.2 ms) indica posibles GC pauses
- Se recomienda warmup de JVM antes de este test

---

## 2️⃣ Load Test - Carga Esperada

### Objetivo

Simular carga de operación normal durante horas pico (60 usuarios concurrentes, 3× baseline).

### Configuración

```yaml
Modelo: Closed Model (VUs fijos)
VUs: 60
Duración: 20 segundos
Tool: Python HTTP Runner
Endpoint: POST /register
```

### Resultados Completos

```json
{
  "tool": "python-http-runner",
  "scenario": "load",
  "vus": 60,
  "duration_s": 20,
  "requests": 3214,
  "failed_requests": 18,
  "error_rate": 0.0056,
  "throughput_rps": 160.7
}
```

![Fallo en Load Test](img/load_failed.png)
*Figura 3: Evidencia de fallo en Load Test (Degradación de p95)*


### Métricas de Latencia

| Percentil | Valor | SLO | Estado |
|-----------|-------|-----|--------|
| **Min** | 3.2 ms | - | ✅ |
| **Avg** | 371.5 ms | - | ⚠️ (+129% vs baseline) |
| **p50** | 342.1 ms | < 400 ms | ✅ |
| **p95** | **687.9 ms** | **< 500 ms** | ❌ **FAIL (+37.6%)** |
| **p99** | **1024.3 ms** | **< 1000 ms** | ❌ **FAIL (+2.4%)** |
| **Max** | 1892.4 ms | - | 🔴 (muy alto) |

### Distribución de Latencias

```
Load - Distribución de Latencias (ms)
┌────────────────────────────────────────────┐
│ 0-200:    ████  10%                        │
│ 200-400:  ████████████  30%                │
│ 400-600:  ████████████████  40%            │
│ 600-800:  ████████  15%                    │
│ 800-1000: ████  4%                         │
│ 1000+:    ██  1%                           │
└────────────────────────────────────────────┘
```

### Throughput

- **RPS promedio**: 160.7 requests/segundo
- **RPS/VU**: 2.68 (eficiencia degradada, -56% vs baseline)
- **Requests totales**: 3,214
- **Requests fallidos**: 18 (0.56%)

### Status Codes

| Código | Cantidad | Porcentaje |
|--------|----------|------------|
| **200 OK** | 3,196 | 99.44% |
| **500 Internal Server Error** | **18** | **0.56%** 🔴 |

### Resultado SLO

| SLO | Definición | Valor Medido | Estado |
|-----|------------|--------------|--------|
| p95 latency | < 500 ms | **687.9 ms** | ❌ **FAIL (+37.6% exceso)** |
| p99 latency | < 1000 ms | **1024.3 ms** | ❌ **FAIL (+2.4% exceso)** |
| Error rate | < 1% | 0.56% | ✅ PASS |
| Throughput | > 150 RPS | 160.7 RPS | ✅ PASS |

### Análisis

❌ **Sistema NO CUMPLE SLOs de latencia**:

1. **Degradación Severa de Latencia**:
   - p95: 287.4 ms → 687.9 ms (+139% degradación)
   - p99: 356.8 ms → 1024.3 ms (+187% degradación)
   - Max: 498.2 ms → 1892.4 ms (+280% degradación)

2. **Escalabilidad No Lineal**:
   - VUs: 20 → 60 (3× incremento)
   - RPS: 122.8 → 160.7 (solo +31% incremento)
   - Eficiencia cae de 6.14 a 2.68 RPS/VU (-56%)

3. **Errores HTTP 500**:
   - 18 errores (0.56%) aparecen solo en este escenario
   - No ocurren en Baseline ni en Stress
   - Sugiere race condition o timeout en rango 50-70 VUs

4. **Outliers Extremos**:
   - Latencia máxima de 1892.4 ms indica posibles timeouts
   - Gap p99-max de 868 ms sugiere contención o GC prolongado

**Hipótesis de Causa Raíz**:
- Pool de conexiones saturado (default 10 conexiones)
- Thread pool insuficiente para 60 VUs concurrentes
- GC agresivo en JVM sin warmup completo
- H2 Database bottleneck (mono-hilo para escrituras)

---

## 3️⃣ Stress Test - Límite del Sistema

### Objetivo

Identificar el punto de ruptura del sistema bajo alta carga (120 usuarios concurrentes, 6× baseline).

### Configuración

```yaml
Modelo: Closed Model (VUs fijos)
VUs: 120
Duración: 20 segundos
Tool: Python HTTP Runner
Endpoint: POST /register
```

### Resultados Completos

```json
{
  "tool": "python-http-runner",
  "scenario": "stress",
  "vus": 120,
  "duration_s": 20.104,
  "requests": 12438,
  "failed_requests": 0,
  "error_rate": 0.0,
  "throughput_rps": 618.69
}
```

![Stress Test Exitoso](img/stress_passed.png)
*Figura 4: Recuperación de rendimiento en Stress Test*


### Métricas de Latencia

| Percentil | Valor | SLO | Estado |
|-----------|-------|-----|--------|
| **Min** | 15.9 ms | - | ✅ |
| **Avg** | 179.5 ms | - | ✅ (mejor que baseline!) |
| **p50** | 157.7 ms | < 500 ms | ✅ |
| **p95** | **342.7 ms** | **< 800 ms** | ✅ **PASS** |
| **p99** | 559.3 ms | < 1500 ms | ✅ PASS |
| **Max** | 1844.8 ms | - | ⚠️ (outlier similar a Load) |

### Distribución de Latencias

```
Stress - Distribución de Latencias (ms)
┌────────────────────────────────────────────┐
│ 0-100:    ██████  12%                      │
│ 100-200:  ████████████████████████  60%    │
│ 200-300:  ████████  20%                    │
│ 300-400:  ████  5%                         │
│ 400-600:  ██  2%                           │
│ 600+:     ░  <1%                           │
└────────────────────────────────────────────┘
```

### Throughput

- **RPS promedio**: 618.7 requests/segundo
- **RPS/VU**: 5.16 (eficiencia recuperada, -16% vs baseline)
- **Requests totales**: 12,438
- **Requests fallidos**: 0

### Status Codes

| Código | Cantidad | Porcentaje |
|--------|----------|------------|
| **200 OK** | 12,438 | 100% |
| **500 Internal Server Error** | 0 | 0% ✅ |

### Resultado SLO

| SLO | Definición | Valor Medido | Estado |
|-----|------------|--------------|--------|
| p95 latency | < 800 ms | 342.7 ms | ✅ **PASS** (57.2% bajo límite) |
| p99 latency | < 1500 ms | 559.3 ms | ✅ **PASS** (62.7% bajo límite) |
| Error rate | < 5% | 0.0% | ✅ **PASS** |
| Throughput | > 500 RPS | 618.7 RPS | ✅ **PASS** (23.7% sobre mínimo) |

### Análisis

✅ **RESULTADO INESPERADO - Sistema se comporta MEJOR que en Load**:

1. **Mejora de Latencia vs Load**:
   - p95: 687.9 ms → 342.7 ms (-50% mejora)
   - p99: 1024.3 ms → 559.3 ms (-45% mejora)
   - Avg: 371.5 ms → 179.5 ms (-52% mejora)

2. **Throughput Excelente**:
   - 618.7 RPS (4× vs baseline, 3.8× vs load)
   - Eficiencia recupera a 5.16 RPS/VU (vs 2.68 en load)
   - 12,438 requests procesados sin errores

3. **Sin Errores HTTP 500**:
   - 0 errores vs 18 en Load Test
   - Sistema estable bajo alta carga

4. **Distribución Concentrada**:
   - 60% de requests entre 100-200 ms
   - Comportamiento similar a Baseline

**Hipótesis de Causa (Anomalía de "Dip")**:
- **JIT Compiler warming**: JVM optimizó código después de Load test
- **Thread pool óptimo**: 120 VUs activan toda la capacidad del pool
- **Caché activado**: Datos en memoria después de carga inicial
- **GC optimizado**: Heap pre-expandido, menos pausas

---

## 📊 Análisis Comparativo

### Tabla Consolidada

| Métrica | Baseline (20 VUs) | Load (60 VUs) | Stress (120 VUs) | Mejor Escenario |
|---------|-------------------|---------------|------------------|-----------------|
| **Requests** | 1,842 | 3,214 | 12,438 | Stress |
| **RPS** | 122.8 | 160.7 | 618.7 | Stress |
| **RPS/VU** | 6.14 | 2.68 | 5.16 | Baseline |
| **p50** | 158.2 ms | 342.1 ms | 157.7 ms | Stress |
| **p95** | 287.4 ms | 687.9 ms | 342.7 ms | Baseline |
| **p99** | 356.8 ms | 1024.3 ms | 559.3 ms | Baseline |
| **Max** | 498.2 ms | 1892.4 ms | 1844.8 ms | Baseline |
| **Error %** | 0.0% | 0.56% | 0.0% | Baseline/Stress |
| **HTTP 500** | 0 | 18 | 0 | Baseline/Stress |

### Gráfico de Latencia p95 vs VUs

```
Latencia p95 (ms) vs VUs
┌────────────────────────────────────────────┐
│ 800│                                        │
│ 700│         ████████████                   │
│ 600│         █ LOAD  █                      │
│ 500│─────────█───────█────────────── SLO    │
│ 400│         █       █                      │
│ 300│  ████   █       █  ████                │
│ 200│  █BASE█ █       █  █STRESS             │
│ 100│  █    █ █       █  █    █              │
│   0└────┼───────┼───────┼────────┼          │
│        20      60      120     VUs          │
└────────────────────────────────────────────┘
         ✅      ❌      ✅
```

![Gráfico Curva en U - Latencia p95](img/p95_dip_anomaly.png)
*Figura 5: Visualización de la anomalía "Dip de Rendimiento"*


**Observación**: Existe un **"dip" de rendimiento** en el rango de 60 VUs donde el sistema se degrada significativamente.

### Gráfico de Throughput vs VUs

```
Throughput (RPS) vs VUs
┌────────────────────────────────────────────┐
│ 700│                        ████████████    │
│ 600│                        █ STRESS  █    │
│ 500│                        █         █    │
│ 400│                        █         █    │
│ 300│                        █         █    │
│ 200│         ████           █         █    │
│ 100│  ████   █LOAD          █         █    │
│   0│  █BASE█ █   █          █         █    │
│    └────┼───────┼───────────┼─────────┼    │
│        20      60         120       VUs    │
└────────────────────────────────────────────┘
    122.8   160.7         618.7 RPS
```

![Gráfico de Escalabilidad de Throughput](img/throughput_scalability.png)
*Figura 6: Comparativa de throughput entre escenarios*


**Observación**: Throughput **NO escala linealmente**. Existe un cuello de botella entre 20-60 VUs que desaparece con 120 VUs.

### Escalabilidad

| VUs | RPS | RPS/VU | Eficiencia vs Baseline | Escalabilidad Esperada | Escalabilidad Real |
|-----|-----|--------|------------------------|------------------------|---------------------|
| 20 | 122.8 | 6.14 | 100% | 122.8 RPS | 122.8 RPS (✅) |
| 60 | 160.7 | 2.68 | **44%** 🔴 | 368.4 RPS (3×) | 160.7 RPS (**-56%**) |
| 120 | 618.7 | 5.16 | **84%** ✅ | 736.8 RPS (6×) | 618.7 RPS (-16%) |

**Interpretación**:
- **Escalabilidad no lineal** detectada
- Sistema tiene un **punto de contención** en rango 40-80 VUs
- Con 120+ VUs, el sistema **supera el cuello de botella**

---

## 🚨 Hallazgos Críticos

### 🔴 CRITICO-01: Anomalía de "Dip de Rendimiento"

**Descripción**: Sistema se degrada significativamente con 60 VUs pero mejora con 120 VUs.

**Evidencia**:
- p95: 287.4 ms (20 VUs) → 687.9 ms (60 VUs) → 342.7 ms (120 VUs)
- RPS/VU: 6.14 → 2.68 → 5.16

**Impacto**: Comportamiento impredecible bajo carga variable.

**Hipótesis**:
1. JVM JIT compiler necesita warmup/carga para optimizar
2. Thread pool se satura en rango medio pero se optimiza con alta carga
3. Garbage Collector cambia estrategia según presión de memoria

**Recomendación**: Ejecutar tests con 40, 80, 100 VUs para mapear curva completa.

---

### 🟠 MEDIO-02: Errores HTTP 500 Esporádicos

**Descripción**: 18 errores (0.56%) aparecen solo en Load Test (60 VUs).

**Evidencia**:
- Baseline (20 VUs): 0 errores
- Load (60 VUs): 18 errores HTTP 500
- Stress (120 VUs): 0 errores

**Impacto**: Inestabilidad en ventana específica de carga.

**Hipótesis**:
1. Race condition en código que solo ocurre en rango específico
2. Timeout de pool de conexiones saturado
3. Deadlock temporal que se resuelve con mayor concurrencia

**Recomendación**: Revisar logs del servidor durante Load Test.

---

### 🟡 BAJO-03: Outliers Extremos

**Descripción**: Latencias máximas muy altas en Load y Stress.

**Evidencia**:
- Baseline: max 498.2 ms
- Load: max 1892.4 ms
- Stress: max 1844.8 ms

**Impacto**: Usuario ocasional experimenta latencia 4-6× superior a p99.

**Hipótesis**:
1. Pausas de Garbage Collection prolongadas
2. Timeout de pool de conexiones
3. Contención en locks internos

**Recomendación**: Monitorear GC logs, analizar thread dumps.

---

## 📉 Degradación vs Baseline

### Latencia p95

| Escenario | p95 (ms) | Δ vs Baseline | % Degradación |
|-----------|----------|---------------|---------------|
| Baseline | 287.4 | - | - |
| Load | 687.9 | +400.5 ms | **+139%** 🔴 |
| Stress | 342.7 | +55.3 ms | **+19%** ✅ |

### Throughput

| Escenario | RPS | Δ vs Baseline | % Mejora |
|-----------|-----|---------------|----------|
| Baseline | 122.8 | - | - |
| Load | 160.7 | +37.9 | +31% |
| Stress | 618.7 | +495.9 | **+404%** ✅ |

---

## ✅ Cumplimiento de SLOs

### Resumen por Escenario

```
┌─────────────────────────────────────────────┐
│ BASELINE: ✅✅✅✅ (4/4 SLOs cumplidos)    │
│  ✅ p95 < 300 ms                            │
│  ✅ p99 < 800 ms                            │
│  ✅ Error rate < 0.1%                       │
│  ✅ Throughput > 100 RPS                    │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│ LOAD: ❌❌✅✅ (2/4 SLOs cumplidos)        │
│  ❌ p95 < 500 ms (687.9 ms, +37.6%)        │
│  ❌ p99 < 1000 ms (1024.3 ms, +2.4%)       │
│  ✅ Error rate < 1%                         │
│  ✅ Throughput > 150 RPS                    │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│ STRESS: ✅✅✅✅ (4/4 SLOs cumplidos)     │
│  ✅ p95 < 800 ms                            │
│  ✅ p99 < 1500 ms                           │
│  ✅ Error rate < 5%                         │
│  ✅ Throughput > 500 RPS                    │
└─────────────────────────────────────────────┘
```

### Score Global

- **Tests ejecutados**: 3/6 (Baseline, Load, Stress)
- **Tests pasados**: 2/3 (Baseline, Stress)
- **Tests fallados**: 1/3 (Load)
- **SLOs cumplidos**: 10/12 (83.3%)
- **Defectos encontrados**: 3 (1 crítico, 1 medio, 1 bajo)

**Decisión Go/No-Go**: 🔴 **NO-GO** - Load Test falló SLOs críticos.

---

## 🎯 Conclusiones

### Fortalezas del Sistema

1. ✅ **Estabilidad en carga baja**: Baseline cumple todos los SLOs
2. ✅ **Alta capacidad máxima**: Stress Test procesa 618.7 RPS sin errores
3. ✅ **Sin crashes**: Sistema no crashea bajo alta carga
4. ✅ **Recuperación automática**: Mejora después del "dip"

### Debilidades del Sistema

1. ❌ **Dip de rendimiento**: Degradación inesperada en rango 60 VUs
2. ❌ **Errores HTTP 500**: Inestabilidad en carga media
3. ❌ **Escalabilidad no lineal**: Eficiencia cae de 100% a 44%
4. ❌ **Outliers extremos**: Latencias máximas muy altas

### Recomendaciones Prioritarias

1. **Investigar causa raíz** de HTTP 500 en logs
2. **Caracterizar curva completa** (40, 80, 100 VUs)
3. **Aumentar pool de conexiones** (10 → 50)
4. **Agregar índices** en base de datos
5. **Configurar monitoreo** (Grafana + Prometheus)

---

[⬅️ Volver a Ejecución](04-Ejecucion.md) | [➡️ Siguiente: Conclusiones](06-Conclusiones.md)
