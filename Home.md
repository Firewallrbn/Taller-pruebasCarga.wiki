# 🏠 Wiki — Pruebas de Carga y Rendimiento

**Proyecto**: Sistema de Registro - Registraduría  
**Curso**: Testing y Validación de Software  
**Universidad**: Universidad de La Sabana  
**Año**: 2026

---

## 👥 Equipo

| Nombre | Programa | Rol |
|--------|----------|-----|
| Equipo de Arquitectura | Ingeniería de Software | Performance Testing |

---

## 🎯 Dominio del Sistema

### ¿Qué hace este sistema?

El **Sistema de Registro de la Registraduría** es una API REST que permite registrar personas como votantes. El endpoint principal es:

```
POST /register
Content-Type: application/json

{
  "name": "Juan Pérez",
  "id": 123456789,
  "age": 30,
  "gender": "MALE",
  "alive": true
}

→ Response: "VALID" (200 OK)
```

### Reglas de Negocio

1. **Validación de ID**: No puede ser 0 o negativo
2. **Validación de edad**: Entre 0 y 120 años
3. **Mayoría de edad**: Debe ser ≥ 18 años
4. **Estado vital**: Solo personas vivas pueden registrarse
5. **No duplicados**: El ID no puede estar ya registrado

---

## 🎯 Objetivos de Rendimiento

### ¿Por qué pruebas de carga?

El sistema debe soportar:
- **Carga nominal**: 100+ registros por segundo
- **Picos electorales**: 500+ RPS sin degradación
- **Latencia aceptable**: p95 < 500 ms bajo carga
- **Alta disponibilidad**: Error rate < 1%

### Alcance de las Pruebas

Se evaluaron **3 escenarios** de rendimiento:

1. **Baseline** (20 VUs) - Comportamiento bajo carga nominal
2. **Load** (60 VUs) - Carga esperada en operación normal
3. **Stress** (120 VUs) - Punto de ruptura y límites del sistema

---

## 📊 Resultados Clave

| Escenario | Resultado | Hallazgo Principal |
|-----------|-----------|-------------------|
| Baseline | ✅ PASS | Sistema estable: p95 = 287 ms |
| Load | ❌ FAIL | Degradación: p95 = 688 ms (+139%) |
| Stress | ✅ PASS | Recuperación: p95 = 343 ms |

**Anomalía crítica detectada**: El sistema se degrada en 60 VUs pero mejora con 120 VUs (comportamiento no lineal).

---

## 📚 Navegación de la Wiki

| Página | Contenido |
|--------|-----------|
| [🏠 Home](Home.md) | Esta página - Resumen del proyecto |
| [01 🧪 Tipos de Pruebas](01-Tipos-de-Pruebas.md) | Baseline, Load, Stress, Spike, Soak |
| [02 ⚙️ Modelos de Carga](02-Modelos-de-Carga.md) | VUs vs RPS, Open vs Closed model |
| [03 📋 Plan de Pruebas](03-Plan-de-Pruebas.md) | SLA/SLO, escenarios, ambiente, riesgos |
| [04 🚀 Ejecución](04-Ejecucion.md) | Comandos, pipeline CI, artefactos |
| [05 📊 Resultados](05-Resultados.md) | Métricas, gráficos, análisis |
| [06 🔍 Conclusiones Técnicas](06-Conclusiones.md) | Hallazgos, trade-offs, lecciones |
| [07 💡 Mejoras Propuestas](07-Mejoras.md) | Performance tuning, recomendaciones |
| [08 💭 Reflexión Final](08-Reflexion.md) | Respuestas a preguntas clave |

---

## 🛠️ Stack Tecnológico

- **Backend**: Java 21 + Spring Boot 2.7.18
- **Base de datos**: H2 in-memory
- **Herramienta de pruebas**: Python HTTP Runner (urllib)
- **CI/CD**: GitHub Actions
- **Documentación**: Markdown + GitHub Wiki

---

## 📁 Repositorio

```
TYVS-Taller_Pruebas_de_carga/
├── perf/                    # Pruebas de rendimiento
│   ├── results/             # Artefactos JSON
│   ├── scripts/             # Scripts k6
│   ├── data/                # Datasets CSV
│   └── ci/                  # GitHub Actions
├── registraduria/           # Aplicación Spring Boot
│   └── src/main/java/...
├── wiki/                    # Documentación Wiki
│   ├── Home.md
│   ├── 01-Tipos-de-Pruebas.md
│   ├── 02-Modelos-de-Carga.md
│   ├── 03-Plan-de-Pruebas.md
│   ├── 04-Ejecucion.md
│   ├── 05-Resultados.md
│   ├── 06-Conclusiones.md
│   ├── 07-Mejoras.md
│   └── 08-Reflexion.md
└── defectos.md             # Registro de defectos
```

---

## 🏁 Estado del Proyecto

- ✅ Sección A (Ejecución): Completada
- ✅ Sección B (Análisis): Completada
- ✅ Sección C (Wiki): Completada
- ⏳ Sección D (CI/CD): Pendiente

---

**Última actualización**: 2 de mayo de 2026
