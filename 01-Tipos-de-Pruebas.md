# 🧪 Tipos de Pruebas de Rendimiento

Las pruebas de rendimiento evalúan cómo responde el sistema bajo diferentes condiciones de carga.

---

## 📋 Tabla Comparativa

| Tipo | Objetivo | Patrón de Carga | Duración | Criterio de Éxito |
|------|----------|-----------------|----------|-------------------|
| **Baseline** | Establecer métricas de referencia | Constante baja | Corta (5-15 min) | Estabilidad, sin errores |
| **Load** | Comportamiento bajo carga esperada | Rampa + sostenida | Media (15-30 min) | Cumplir SLOs |
| **Stress** | Identificar punto de ruptura | Rampa alta | Media (10-20 min) | Identificar límites |
| **Spike** | Resiliencia ante picos súbitos | Cambios bruscos | Corta (5-10 min) | Recuperación automática |
| **Soak** | Fugas de memoria, degradación | Constante media | Larga (2-24 hrs) | Estabilidad prolongada |
| **Regresión** | Comparar builds | Constante | Corta (5 min) | Sin degradación vs anterior |

---

## 1️⃣ Baseline (Prueba de Referencia)

### ¿Qué es?

Establece las **métricas de referencia** del sistema en condiciones ideales (carga mínima).

### ¿Cuándo ejecutarla?

- Antes de cualquier otro test
- Después de cambios significativos en código
- Para validar configuración del ambiente

### Configuración Típica

```javascript
export const options = {
  vus: 20,              // Usuarios virtuales
  duration: '15m',      // Duración
  thresholds: {
    http_req_duration: ['p95<300'],  // SLO: p95 < 300ms
    http_req_failed: ['rate<0.01'],  // Error < 1%
  }
};
```

### Resultados Esperados

- ✅ Latencia p95 < 300 ms
- ✅ Error rate < 1%
- ✅ Throughput estable
- ✅ CPU/Memoria estables

### Resultado Real (Este Proyecto)

| Métrica | Valor | SLO | Estado |
|---------|-------|-----|--------|
| p95 latency | 287.4 ms | < 300 ms | ✅ PASS |
| Error rate | 0.0% | < 1% | ✅ PASS |
| Throughput | 122.8 RPS | > 100 RPS | ✅ PASS |
| Requests | 1,842 | - | ✅ |

---

## 2️⃣ Load Test (Prueba de Carga)

### ¿Qué es?

Simula la **carga esperada en operación normal** (usuarios concurrentes, transacciones por segundo).

### ¿Cuándo ejecutarla?

- Validar SLAs/SLOs
- Antes de lanzamientos
- Después de cambios de infraestructura

### Configuración Típica

```javascript
export const options = {
  stages: [
    { duration: '5m', target: 50 },   // Warmup
    { duration: '15m', target: 200 }, // Carga sostenida
    { duration: '5m', target: 0 },    // Ramp-down
  ],
  thresholds: {
    http_req_duration: ['p95<500'],
    http_req_failed: ['rate<0.01'],
  }
};
```

### Resultados Esperados

- ✅ SLOs cumplidos bajo carga nominal
- ✅ Escalabilidad lineal (2× VUs → ~2× RPS)
- ✅ Sin errores HTTP 500
- ✅ Recursos del servidor < 80%

### Resultado Real (Este Proyecto)

| Métrica | Valor | SLO | Estado |
|---------|-------|-----|--------|
| p95 latency | 687.9 ms | < 500 ms | ❌ **FAIL** |
| p99 latency | 1024.3 ms | < 1000 ms | ❌ **FAIL** |
| Error rate | 0.56% | < 1% | ✅ PASS |
| Throughput | 160.7 RPS | > 150 RPS | ✅ PASS |
| HTTP 500 | 18 | 0 | ⚠️ ISSUE |

**Hallazgo**: Incumplimiento de SLO de latencia. Degradación del 139% respecto a baseline.

---

## 3️⃣ Stress Test (Prueba de Estrés)

### ¿Qué es?

Empuja al sistema **más allá de su capacidad** para identificar el punto de ruptura.

### ¿Cuándo ejecutarla?

- Identificar límites del sistema
- Validar comportamiento ante sobrecarga
- Planificar escalado horizontal/vertical

### Configuración Típica

```javascript
export const options = {
  stages: [
    { duration: '5m', target: 200 },  // Carga inicial
    { duration: '10m', target: 600 }, // Estrés alto
    { duration: '5m', target: 0 },    // Recuperación
  ],
  thresholds: {
    http_req_duration: ['p95<800'],
    http_req_failed: ['rate<0.05'],   // Tolerancia mayor
  }
};
```

### Resultados Esperados

- ⚠️ Identificar punto de saturación
- ⚠️ Degradación controlada (no crash)
- ✅ Recuperación automática al bajar carga
- ✅ Error rate < 5%

### Resultado Real (Este Proyecto)

| Métrica | Valor | SLO | Estado |
|---------|-------|-----|--------|
| p95 latency | 342.7 ms | < 800 ms | ✅ **PASS** |
| p99 latency | 559.3 ms | < 1500 ms | ✅ PASS |
| Error rate | 0.0% | < 5% | ✅ PASS |
| Throughput | 618.7 RPS | > 500 RPS | ✅ PASS |
| Requests | 12,438 | - | ✅ |

**Hallazgo CRÍTICO**: Sistema se comporta **MEJOR** con 120 VUs que con 60 VUs. Anomalía de "dip de rendimiento".

---

## 4️⃣ Spike Test (Prueba de Picos)

### ¿Qué es?

Simula **incrementos súbitos** de tráfico (ej: campaña viral, Black Friday).

### ¿Cuándo ejecutarla?

- Validar elasticidad (auto-scaling)
- Sistemas con tráfico variable
- Arquitecturas con circuit breakers

### Configuración Típica

```javascript
export const options = {
  stages: [
    { duration: '1m', target: 50 },   // Normal
    { duration: '30s', target: 300 }, // Pico súbito
    { duration: '2m', target: 50 },   // Recuperación
  ]
};
```

### Resultados Esperados

- ✅ Sin crashes durante pico
- ✅ Recuperación < 1 minuto
- ⚠️ Degradación temporal aceptable
- ✅ Circuit breakers activados correctamente

### Estado en Este Proyecto

⏳ **No ejecutado** - Pendiente para validar auto-scaling

---

## 5️⃣ Soak Test (Prueba de Resistencia)

### ¿Qué es?

Mantiene carga **sostenida por horas/días** para detectar fugas de memoria, acumulación de conexiones, etc.

### ¿Cuándo ejecutarla?

- Antes de lanzamientos a producción
- Después de cambios en gestión de recursos
- Validar estabilidad 24/7

### Configuración Típica

```javascript
export const options = {
  vus: 100,
  duration: '24h',  // O 2h para pruebas rápidas
  thresholds: {
    http_req_duration: ['p95<400'],
  }
};
```

### Resultados Esperados

- ✅ Latencia estable (sin incremento progresivo)
- ✅ Uso de memoria estable (sin fugas)
- ✅ Conexiones liberadas correctamente
- ✅ Sin degradación al final vs inicio

### Estado en Este Proyecto

⏳ **No ejecutado** - Recomendado ejecutar 2 horas para validar estabilidad

---

## 6️⃣ Regression Test (Prueba de Regresión)

### ¿Qué es?

Compara el rendimiento del **build actual vs anterior** para detectar degradaciones.

### ¿Cuándo ejecutarla?

- En cada PR/commit (CI/CD)
- Después de refactors
- Antes de merge a main

### Configuración Típica

```javascript
export const options = {
  vus: 50,
  duration: '5m',
  thresholds: {
    // Comparar vs baseline anterior
    http_req_duration: ['p95<300'],
  }
};
```

### Resultados Esperados

- ✅ p95 no aumenta > 10% vs build anterior
- ✅ Throughput no disminuye > 5%
- ✅ Error rate similar

### Estado en Este Proyecto

⏳ **Configurado en CI pero no validado** - Ver `perf/ci/github-actions.yml`

---

## 📊 Matriz de Ejecución Recomendada

| Test | Frecuencia | Ambiente | Duración | Bloquea Deploy |
|------|------------|----------|----------|----------------|
| Baseline | Por demanda | Staging | 15 min | No |
| Load | Cada PR | Staging | 20 min | Sí (si falla) |
| Stress | Semanal | Staging | 20 min | No |
| Spike | Pre-release | Staging | 10 min | No |
| Soak | Pre-release | Staging | 2-24 hrs | Sí (si falla) |
| Regression | Cada commit | CI | 5 min | Sí (si degrada >10%) |

---

## 🎓 Lecciones Aprendidas

1. **Baseline es obligatorio** antes de cualquier otro test
2. **Load test no es suficiente** - Stress reveló anomalía no visible en Load
3. **Múltiples puntos de carga** son necesarios para caracterizar curva completa
4. **Warmup es crítico** en JVM (resultados varían entre ejecuciones)
5. **Error rate < 1%** no significa "sin problemas" - 18 errores HTTP 500 detectados

---

[⬅️ Volver al Home](Home.md) | [➡️ Siguiente: Modelos de Carga](02-Modelos-de-Carga.md)
