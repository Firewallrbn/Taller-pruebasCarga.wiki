# 🧮 Modelos de Carga en Pruebas de Rendimiento

Los modelos de carga definen **cómo se simula el tráfico** de usuarios en una prueba de rendimiento. Elegir el modelo correcto es crítico para obtener resultados representativos del comportamiento real del sistema.

---

## 📊 Conceptos Fundamentales

### VUs (Virtual Users) vs RPS (Requests Per Second)

#### 🧑‍💻 Virtual Users (VUs)

**Definición**: Simulan el comportamiento de usuarios reales que interactúan con el sistema, incluyendo tiempos de espera (think time) entre acciones.

**Características**:
- Representan **concurrencia real** de usuarios
- Incluyen tiempo de procesamiento de respuestas
- Simulan navegación humana (delays entre requests)
- Típicamente usados en **Closed Model**

**Ejemplo**:
```javascript
// k6 - 50 usuarios navegando constantemente
export const options = {
  vus: 50,
  duration: '10m',
};

export default function() {
  http.get('https://api.example.com/products');
  sleep(1); // Usuario lee resultados (think time)
  http.post('https://api.example.com/cart', payload);
  sleep(2); // Usuario completa formulario
}
```

**Cuándo usar VUs**:
- ✅ Simular comportamiento de usuarios reales (e-commerce, SaaS)
- ✅ Pruebas de carga donde importa la experiencia de usuario
- ✅ Sistemas web con sesiones y navegación multi-paso
- ✅ Cuando el SLO está basado en latencia percibida

---

#### ⚡ Requests Per Second (RPS)

**Definición**: Mide la **tasa de peticiones** que el sistema puede manejar, sin considerar tiempos de espera entre requests.

**Características**:
- Representa **throughput del sistema**
- No incluye think time
- Presión constante sobre el servidor
- Típicamente usado en **Open Model**

**Ejemplo**:
```javascript
// k6 - Generar 500 RPS constantes
import http from 'k6/http';
import { Rate } from 'k6/metrics';

export const options = {
  scenarios: {
    constant_rps: {
      executor: 'constant-arrival-rate',
      rate: 500,        // 500 RPS
      timeUnit: '1s',
      duration: '10m',
      preAllocatedVUs: 100,
      maxVUs: 500,
    },
  },
};

export default function() {
  http.get('https://api.example.com/status');
  // SIN sleep - petición inmediata
}
```

**Cuándo usar RPS**:
- ✅ APIs REST sin interfaz de usuario
- ✅ Microservicios backend
- ✅ Sistemas donde el SLO está basado en throughput
- ✅ Pruebas de estrés para encontrar capacidad máxima

---

### 📊 Comparación VUs vs RPS

| Aspecto | VUs (Virtual Users) | RPS (Requests/Second) |
|---------|---------------------|------------------------|
| **Métrica** | Concurrencia de usuarios | Tasa de peticiones |
| **Think Time** | ✅ Incluido | ❌ No incluido |
| **Realismo** | Alta (simula humanos) | Media (tráfico API) |
| **Modelo** | Closed Model | Open Model |
| **Control** | Número de usuarios | Tasa de llegada |
| **Uso típico** | Apps web, SaaS | APIs, microservicios |
| **Escalabilidad** | VUs × RPS/VU = RPS total | RPS fija independiente de latencia |
| **Presión** | Depende de latencia | Constante |

---

## 🔄 Modelos de Carga: Open vs Closed

### 🔒 Closed Model (Modelo Cerrado)

**Definición**: El número de usuarios concurrentes es **fijo**. Cuando un usuario termina una transacción, inmediatamente comienza otra (o espera un think time).

**Comportamiento**:
```
Usuario 1:  ──Request──▶[Server]──Response──▶─sleep─▶─Request──▶...
Usuario 2:  ──Request──▶[Server]──Response──▶─sleep─▶─Request──▶...
Usuario N:  ──Request──▶[Server]──Response──▶─sleep─▶─Request──▶...

Total VUs: CONSTANTE (N)
```

**Características**:
- El **RPS depende de la latencia** del servidor
- Si el servidor se degrada (latencia ↑), el RPS baja automáticamente
- Simula **usuarios reales** que esperan respuestas
- Típico en aplicaciones web/móvil

**Ejemplo en k6**:
```javascript
export const options = {
  vus: 100,            // 100 usuarios concurrentes (FIJO)
  duration: '10m',
};

export default function() {
  http.get('https://api.example.com/data');
  sleep(randomBetween(1, 3)); // Think time variable
}
```

**Fórmula**:
```
RPS = VUs / (Response_Time + Think_Time)
```

Si `Response_Time = 200ms` y `Think_Time = 1s`:
```
RPS = 100 / (0.2 + 1) = 83.3 RPS
```

Si el servidor se degrada a `Response_Time = 1s`:
```
RPS = 100 / (1 + 1) = 50 RPS  ← RPS baja automáticamente
```

**Ventajas**:
- ✅ Realista para aplicaciones de usuarios finales
- ✅ Auto-regula presión según capacidad del servidor
- ✅ Fácil de configurar (solo especificar VUs)

**Desventajas**:
- ❌ No controla RPS directamente
- ❌ Difícil comparar entre tests si latencia varía
- ❌ No representa bien APIs de backend sin think time

---

### 🌐 Open Model (Modelo Abierto)

**Definición**: Los requests llegan al sistema a una **tasa fija** (RPS), independientemente de cuánto tarden las respuestas.

**Comportamiento**:
```
Tiempo:   0s    1s    2s    3s    4s    5s
Request:  ─┬────┬────┬────┬────┬────┬────▶ (500 RPS constantes)
           │    │    │    │    │    │
Response:  └──┐ └──┐ └──┐ └───┐└────┐└─────▶ (pueden tardar más)
           100ms 100ms 100ms 500ms 1200ms...

RPS: CONSTANTE (500)
VUs: VARIABLE (se ajustan automáticamente)
```

**Características**:
- El **número de VUs se ajusta automáticamente** según latencia
- Si el servidor se degrada, se **crean más VUs** para mantener RPS
- Simula **sistemas de alta concurrencia** (IoT, webhooks, APIs)
- Puede **saturar el servidor** si no tiene capacidad

**Ejemplo en k6**:
```javascript
export const options = {
  scenarios: {
    open_model: {
      executor: 'constant-arrival-rate',
      rate: 500,              // 500 RPS (FIJO)
      timeUnit: '1s',
      duration: '10m',
      preAllocatedVUs: 100,   // VUs iniciales
      maxVUs: 2000,           // Límite máximo de VUs
    },
  },
};

export default function() {
  http.post('https://api.example.com/events', payload);
  // SIN sleep - siguiente request llega según tasa fija
}
```

**Fórmula**:
```
VUs_requeridos = RPS × (Response_Time)
```

Si `RPS = 500` y `Response_Time = 200ms`:
```
VUs = 500 × 0.2 = 100 VUs necesarios
```

Si el servidor se degrada a `Response_Time = 2s`:
```
VUs = 500 × 2 = 1000 VUs  ← k6 crea más VUs automáticamente
```

**Ventajas**:
- ✅ Control preciso de RPS (reproducibilidad)
- ✅ Detecta saturación rápidamente (VUs crecen)
- ✅ Ideal para APIs y microservicios
- ✅ No depende de think time

**Desventajas**:
- ❌ Puede generar carga irreal (sin límite de VUs)
- ❌ Requiere configurar maxVUs apropiado
- ❌ No representa comportamiento de usuarios finales

---

## 📊 Comparación Open vs Closed Model

| Aspecto | Closed Model | Open Model |
|---------|--------------|------------|
| **Control** | VUs fijos | RPS fijos |
| **Ajuste dinámico** | RPS varía según latencia | VUs varían según latencia |
| **Realismo** | Usuarios finales | APIs backend |
| **Think Time** | ✅ Incluido | ❌ No incluido |
| **Saturación** | Auto-regula (RPS baja) | Puede saturar (VUs crecen) |
| **Reproducibilidad** | Baja (depende de latencia) | Alta (RPS constante) |
| **Uso típico** | Web apps, e-commerce | Microservicios, IoT |
| **Complejidad** | Baja | Media-Alta |

---

## 🔄 Ejemplo Comparativo: Closed vs Open

### Escenario: API con Degradación

Supongamos un endpoint que normalmente responde en **200ms**, pero se degrada a **2s** bajo carga.

#### Closed Model (100 VUs, think time 1s)

```
Estado Normal:
- Response: 200ms
- Think: 1s
- RPS = 100 / (0.2 + 1) = 83.3 RPS ✅

Estado Degradado:
- Response: 2s
- Think: 1s
- RPS = 100 / (2 + 1) = 33.3 RPS ❌ (baja automáticamente)
```

**Resultado**: El sistema se auto-protege reduciendo carga, pero no detectamos el problema fácilmente.

---

#### Open Model (500 RPS constantes)

```
Estado Normal:
- Response: 200ms
- RPS: 500 (fijo)
- VUs = 500 × 0.2 = 100 VUs ✅

Estado Degradado:
- Response: 2s
- RPS: 500 (fijo)
- VUs = 500 × 2 = 1000 VUs ❌ (crecen dramáticamente)
```

**Resultado**: Detectamos el problema inmediatamente al ver VUs crecer. El sistema puede saturarse completamente.

---

## 🎯 Aplicación en Este Proyecto

### Configuración Utilizada: Closed Model (VUs Fijos)

```javascript
// Baseline: 20 VUs × 15s
export const options = {
  vus: 20,              // Closed Model
  duration: '15s',
};

// Load: 60 VUs × 20s
export const options = {
  vus: 60,              // Closed Model
  duration: '20s',
};

// Stress: 120 VUs × 20s
export const options = {
  vus: 120,             // Closed Model
  duration: '20s',
};
```

### Análisis de Resultados

| Escenario | VUs | RPS Observado | Response p95 | RPS/VU | Eficiencia |
|-----------|-----|---------------|--------------|--------|------------|
| Baseline | 20 | 122.8 | 287.4 ms | 6.14 | 100% |
| Load | 60 | 160.7 | 687.9 ms | 2.68 | **44%** 🔴 |
| Stress | 120 | 618.7 | 342.7 ms | 5.16 | **84%** ✅ |

**Observaciones**:

1. **Closed Model reveló anomalía**:
   - Con 60 VUs: RPS/VU cayó a 2.68 (vs 6.14 en baseline)
   - La latencia subió a 687.9 ms (139% de degradación)
   - El sistema se auto-limitó bajando eficiencia

2. **Closed Model NO detectó capacidad real**:
   - Con 120 VUs: Sistema mejoró a 618.7 RPS
   - Latencia volvió a niveles normales (342.7 ms)
   - Eficiencia se recuperó al 84%

3. **¿Qué pasaría con Open Model?**:
   ```
   Si ejecutáramos 500 RPS constantes:
   - Baseline: 500 RPS × 0.287s = 143 VUs (factible)
   - Load: 500 RPS × 0.688s = 344 VUs (señal de degradación)
   - Stress: 500 RPS × 0.343s = 171 VUs (óptimo)
   ```

---

## 🎓 Lecciones Aprendidas

### ✅ Cuándo Usar Closed Model (VUs)

- Aplicaciones web con usuarios reales
- E-commerce, SaaS, portales
- Cuando el SLO es **latencia percibida**
- Sistemas con sesiones y navegación
- **Este proyecto**: Simula registro de votantes (usuarios finales)

### ✅ Cuándo Usar Open Model (RPS)

- APIs REST sin interfaz gráfica
- Microservicios backend
- Webhooks, IoT, event streaming
- Cuando el SLO es **throughput garantizado**
- Necesitas reproducibilidad exacta

### ⚖️ Combinación de Ambos (Recomendado)

```javascript
export const options = {
  scenarios: {
    // Closed Model para usuarios web
    web_users: {
      executor: 'constant-vus',
      vus: 100,
      duration: '10m',
      exec: 'webUserFlow',
    },
    // Open Model para APIs backend
    api_calls: {
      executor: 'constant-arrival-rate',
      rate: 500,
      timeUnit: '1s',
      duration: '10m',
      preAllocatedVUs: 50,
      exec: 'apiCall',
    },
  },
};

export function webUserFlow() {
  // Navegación con think time
  http.get('/products');
  sleep(2);
  http.post('/cart', payload);
  sleep(1);
}

export function apiCall() {
  // API sin delays
  http.post('/api/events', payload);
}
```

---

## 📖 Diagramas en Texto

### Closed Model (VUs Fijos)

```
┌─────────────────────────────────────────────────────┐
│ Load Generator                                       │
│                                                      │
│  VU1:  ─req─▶[wait]─resp─▶─sleep─▶─req─▶[wait]─... │
│  VU2:  ─req─▶[wait]─resp─▶─sleep─▶─req─▶[wait]─... │
│  VU3:  ─req─▶[wait]─resp─▶─sleep─▶─req─▶[wait]─... │
│  ...                                                 │
│  VUN:  ─req─▶[wait]─resp─▶─sleep─▶─req─▶[wait]─... │
│                                                      │
│  Total VUs: N (CONSTANTE)                           │
│  RPS: VARIABLE (depende de latencia)                │
└─────────────────────────────────────────────────────┘
                    │
                    ▼
            ┌───────────────┐
            │    Server     │
            │  (latencia)   │
            └───────────────┘
```

### Open Model (RPS Fijos)

```
┌─────────────────────────────────────────────────────┐
│ Rate Controller                                      │
│                                                      │
│  t=0s:  ─req1─▶                                     │
│  t=1s:  ─req2─▶                                     │
│  t=2s:  ─req3─▶                                     │
│  ...                                                 │
│                                                      │
│  RPS: N (CONSTANTE)                                 │
│  VUs: VARIABLE (se crean según necesidad)           │
└─────────────────────────────────────────────────────┘
                    │
                    ▼
            ┌───────────────┐
            │    Server     │  Si latencia ↑
            │  (latencia)   │  entonces VUs ↑
            └───────────────┘
```

---

## 🔧 Recomendaciones para Este Proyecto

### Mejora 1: Agregar Open Model para Caracterizar Capacidad Máxima

```python
# perf/scripts/open_model_test.py
def constant_rps_test(target_rps, duration_s):
    """Open Model: RPS constante, VUs variables"""
    interval = 1.0 / target_rps
    start = time.time()
    
    while time.time() - start < duration_s:
        thread = Thread(target=make_request)
        thread.start()
        time.sleep(interval)  # Mantener RPS fijo

# Ejecutar con diferentes RPS
for rps in [100, 200, 300, 400, 500]:
    constant_rps_test(rps, duration_s=60)
```

### Mejora 2: Combinar Ambos Modelos

```python
# Ejecutar ambos en paralelo
# Closed Model: Simular 50 usuarios reales
closed_model_test(vus=50, duration_s=300)

# Open Model: Presión constante de 200 RPS
constant_rps_test(target_rps=200, duration_s=300)
```

### Mejora 3: Detectar Punto de Saturación

Con Open Model, incrementar RPS gradualmente:

```python
# Rampa de RPS (Open Model)
for rps in range(50, 1000, 50):  # 50, 100, 150, ..., 950
    result = constant_rps_test(rps, duration_s=60)
    if result['error_rate'] > 0.05 or result['p95'] > 1000:
        print(f"Punto de saturación: {rps} RPS")
        break
```

---

## 📚 Referencias

- [k6 - Open vs Closed Models](https://k6.io/docs/test-types/load-test-open-vs-closed/)
- [Little's Law](https://en.wikipedia.org/wiki/Little%27s_law): `L = λW` (VUs = RPS × ResponseTime)
- [Google SRE Book - Load Testing](https://sre.google/sre-book/load-balancing-frontend/)

---

[⬅️ Volver a Tipos de Pruebas](01-Tipos-de-Pruebas.md) | [➡️ Siguiente: Plan de Pruebas](03-Plan-de-Pruebas.md)
