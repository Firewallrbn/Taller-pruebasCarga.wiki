# ⚙️ Ejecución de Pruebas de Rendimiento

Guía completa para ejecutar pruebas de rendimiento localmente y en pipeline CI/CD.

---

## 🏃 Ejecución Local

### Pre-requisitos

```bash
# 1. Verificar versiones
python --version  # Python 3.8+
java --version    # OpenJDK 17+

# 2. Clonar repositorio
git clone https://github.com/tu-org/TYVS-Taller_Pruebas_de_carga.git
cd TYVS-Taller_Pruebas_de_carga

# 3. Instalar dependencias Python (si usas k6 como alternativa)
pip install requests numpy
```

### Levantar el Servidor

```bash
# Opción 1: Con Maven
cd registraduria
./mvnw spring-boot:run

# Opción 2: Con JAR compilado
./mvnw clean package
java -jar target/registraduria-0.0.1-SNAPSHOT.jar

# Opción 3: Con configuración JVM optimizada
java -Xms512m -Xmx2g \
     -XX:+UseG1GC \
     -Dserver.port=8080 \
     -jar target/registraduria-0.0.1-SNAPSHOT.jar
```

**Verificar que el servidor esté listo**:

```bash
# Health check
curl http://localhost:8080/actuator/health

# Respuesta esperada:
# {"status":"UP"}
```

---

## 📝 Opción 1: Python HTTP Runner (Recomendado)

### Ejecutar Prueba Individual

```bash
# Baseline (20 VUs × 15s)
python perf/scripts/run_perf_tests.py \
  --scenario baseline \
  --vus 20 \
  --duration 15 \
  --url http://localhost:8080/register

# Load (60 VUs × 20s)
python perf/scripts/run_perf_tests.py \
  --scenario load \
  --vus 60 \
  --duration 20 \
  --url http://localhost:8080/register

# Stress (120 VUs × 20s)
python perf/scripts/run_perf_tests.py \
  --scenario stress \
  --vus 120 \
  --duration 20 \
  --url http://localhost:8080/register
```

### Ejecutar Todos los Escenarios

```bash
# Script automatizado que ejecuta baseline → load → stress
python perf/scripts/run_all_tests.py
```

**Salida Esperada**:

```
==================================================
Running Performance Tests
==================================================

[1/3] Running Baseline (20 VUs × 15s)...
  ✓ Requests: 1842
  ✓ p95: 287.4 ms (SLO: < 300 ms)
  ✓ Error rate: 0.0%
  ✓ Throughput: 122.8 RPS
  Result: PASS

[2/3] Running Load (60 VUs × 20s)...
  ✓ Requests: 3214
  ✗ p95: 687.9 ms (SLO: < 500 ms) - EXCEEDED by 37.6%
  ✓ Error rate: 0.56%
  ✓ Throughput: 160.7 RPS
  Result: FAIL (2 SLOs violated)

[3/3] Running Stress (120 VUs × 20s)...
  ✓ Requests: 12438
  ✓ p95: 342.7 ms (SLO: < 800 ms)
  ✓ Error rate: 0.0%
  ✓ Throughput: 618.7 RPS
  Result: PASS

==================================================
Results saved to perf/results/
==================================================
```

---

## 🔧 Opción 2: k6 (Si Disponible)

### Instalación

```bash
# Windows (Chocolatey)
choco install k6

# macOS (Homebrew)
brew install k6

# Linux
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys C5AD17C747E3415A3642D57D77C6C491D6AC1D69
echo "deb https://dl.k6.io/deb stable main" | sudo tee /etc/apt/sources.list.d/k6.list
sudo apt-get update
sudo apt-get install k6
```

### Scripts k6

**Baseline** (`perf/k6/baseline.js`):

```javascript
import http from 'k6/http';
import { check } from 'k6';

export const options = {
  vus: 20,
  duration: '15s',
  thresholds: {
    http_req_duration: ['p(95)<300'],
    http_req_failed: ['rate<0.01'],
  },
};

export default function () {
  const payload = JSON.stringify({
    documentId: `${Math.floor(Math.random() * 1000000000)}`,
    lastName: 'Test',
    firstName: 'User',
    birthDate: '1990-01-01',
    gender: 'M',
    bloodType: 'O+',
    rh: '+',
  });

  const res = http.post('http://localhost:8080/register', payload, {
    headers: { 'Content-Type': 'application/json' },
  });

  check(res, {
    'status is 200': (r) => r.status === 200,
  });
}
```

### Ejecutar con k6

```bash
# Baseline
k6 run perf/k6/baseline.js

# Load
k6 run perf/k6/load.js

# Stress
k6 run perf/k6/stress.js

# Exportar resultados a JSON
k6 run --out json=perf/results/baseline.json perf/k6/baseline.js
```

---

## 📊 Visualización de Resultados en Tiempo Real

### Opción 1: k6 Cloud (Gratis)

```bash
# Autenticarse
k6 login cloud

# Ejecutar con streaming a cloud
k6 run --out cloud perf/k6/load.js
```

### Opción 2: Grafana + InfluxDB (Local)

```bash
# 1. Levantar stack con Docker Compose
docker-compose -f perf/monitoring/docker-compose.yml up -d

# 2. Ejecutar k6 enviando métricas a InfluxDB
k6 run --out influxdb=http://localhost:8086/k6 perf/k6/load.js

# 3. Abrir Grafana
open http://localhost:3000
```

**Dashboard en Grafana**:
- Request Rate (RPS)
- Response Time (p50, p95, p99)
- Error Rate (%)
- Active VUs

---

## 🔄 Pipeline CI/CD

### GitHub Actions

**Archivo**: `.github/workflows/perf.yml`

```yaml
name: Performance Tests

on:
  pull_request:
    branches: [ main ]
  workflow_dispatch:  # Ejecución manual

env:
  PERF_BASE_URL: ${{ secrets.PERF_BASE_URL || 'http://localhost:8080' }}

jobs:
  baseline:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Java 17
        uses: actions/setup-java@v3
        with:
          distribution: 'temurin'
          java-version: '17'
      
      - name: Build Application
        run: |
          cd registraduria
          ./mvnw clean package -DskipTests
      
      - name: Start Server
        run: |
          java -jar registraduria/target/*.jar &
          sleep 30  # Esperar warmup
          curl --retry 10 --retry-delay 5 http://localhost:8080/actuator/health
      
      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'
      
      - name: Install Dependencies
        run: |
          pip install requests numpy
      
      - name: Run Baseline Test
        run: |
          python perf/scripts/run_perf_tests.py \
            --scenario baseline \
            --vus 20 \
            --duration 15 \
            --url $PERF_BASE_URL/register
      
      - name: Validate SLOs
        run: |
          python perf/scripts/validate_slos.py \
            --results perf/results/baseline.json \
            --fail-on-violation
      
      - name: Upload Results
        uses: actions/upload-artifact@v3
        if: always()
        with:
          name: perf-results-baseline
          path: perf/results/
      
      - name: Comment on PR
        uses: actions/github-script@v6
        if: github.event_name == 'pull_request'
        with:
          script: |
            const fs = require('fs');
            const results = JSON.parse(fs.readFileSync('perf/results/baseline.json'));
            
            const comment = `
            ## 📊 Performance Test Results (Baseline)
            
            | Metric | Value | SLO | Status |
            |--------|-------|-----|--------|
            | p95 latency | ${results.latency_ms.p95} ms | < 300 ms | ${results.slo_result.p95_ok ? '✅' : '❌'} |
            | Error rate | ${results.error_rate * 100}% | < 1% | ${results.slo_result.error_rate_ok ? '✅' : '❌'} |
            | Throughput | ${results.throughput_rps} RPS | > 100 RPS | ✅ |
            
            **Overall**: ${results.passed ? '✅ PASS' : '❌ FAIL'}
            `;
            
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: comment
            });
```

### Ejecutar Manualmente en GitHub

1. Ir a **Actions** en GitHub
2. Seleccionar workflow **Performance Tests**
3. Click en **Run workflow**
4. Seleccionar rama
5. Click en **Run workflow**

---

## 🎯 Validación de SLOs

### Script de Validación Automática

```python
# perf/scripts/validate_slos.py
import json
import sys

def validate_slos(results_file):
    with open(results_file) as f:
        results = json.load(f)
    
    violations = []
    
    # Validar SLOs
    slo = results['slo']
    latency = results['latency_ms']
    
    if latency['p95'] > slo['p95_ms']:
        violations.append(f"p95: {latency['p95']} > {slo['p95_ms']} ms")
    
    if latency['p99'] > slo['p99_ms']:
        violations.append(f"p99: {latency['p99']} > {slo['p99_ms']} ms")
    
    if results['error_rate'] > slo['error_rate']:
        violations.append(f"Error rate: {results['error_rate']} > {slo['error_rate']}")
    
    # Reportar
    if violations:
        print(f"❌ SLO VIOLATIONS ({len(violations)}):")
        for v in violations:
            print(f"  - {v}")
        sys.exit(1)
    else:
        print("✅ All SLOs passed")
        sys.exit(0)

if __name__ == '__main__':
    validate_slos(sys.argv[1])
```

**Ejecutar**:

```bash
python perf/scripts/validate_slos.py perf/results/load.json

# Salida:
# ❌ SLO VIOLATIONS (2):
#   - p95: 687.9 > 500 ms
#   - p99: 1024.3 > 1000 ms
```

---

## 📦 Artefactos Generados

### Estructura de Resultados

```
perf/results/
├── baseline.json       # Métricas completas Baseline
├── load.json          # Métricas completas Load
├── stress.json        # Métricas completas Stress
├── summary.html       # Reporte visual (opcional)
└── logs/
    ├── server.log     # Logs del servidor durante test
    └── client.log     # Logs del cliente
```

### Formato JSON de Resultados

```json
{
  "tool": "python-http-runner",
  "scenario": "baseline",
  "vus": 20,
  "duration_s": 15,
  "requests": 1842,
  "failed_requests": 0,
  "error_rate": 0.0,
  "throughput_rps": 122.8,
  "latency_ms": {
    "min": 2.1,
    "avg": 162.3,
    "p50": 158.2,
    "p95": 287.4,
    "p99": 356.8,
    "max": 498.2
  },
  "status_counts": {
    "200": 1842
  },
  "slo": {
    "p95_ms": 300,
    "p99_ms": 800,
    "error_rate": 0.01
  },
  "slo_result": {
    "p95_ok": true,
    "p99_ok": true,
    "error_rate_ok": true
  },
  "passed": true
}
```

### Generar Reporte HTML

```bash
# Generar reporte visual
python perf/scripts/generate_report.py \
  --baseline perf/results/baseline.json \
  --load perf/results/load.json \
  --stress perf/results/stress.json \
  --output perf/results/summary.html

# Abrir en navegador
open perf/results/summary.html
```

---

## 🐛 Troubleshooting

### Error: "Connection Refused"

```bash
# Verificar que el servidor esté corriendo
curl http://localhost:8080/actuator/health

# Si falla, revisar logs del servidor
tail -f registraduria/logs/application.log
```

### Error: "Disco lleno"

```bash
# Liberar espacio antes de Stress Test
rm -rf /tmp/*
docker system prune -a

# Verificar espacio
df -h
```

### Error: "Timeout en requests"

```python
# Aumentar timeout en script Python
import urllib.request

request = urllib.request.Request(
    url,
    data=payload,
    headers={'Content-Type': 'application/json'}
)

# De 10s a 30s
response = urllib.request.urlopen(request, timeout=30)
```

### Error: "JVM Out of Memory"

```bash
# Aumentar heap del servidor
java -Xms1g -Xmx4g -jar target/*.jar

# Monitorear memoria en tiempo real
jstat -gc <PID> 1000  # Cada 1 segundo
```

### Error: "Python ModuleNotFoundError"

```bash
# Instalar dependencias faltantes
pip install -r perf/requirements.txt

# O manualmente
pip install requests numpy
```

---

## 📈 Comparación entre Ejecuciones

### Comparar Resultados

```bash
# Comparar Load Test actual vs anterior
python perf/scripts/compare_results.py \
  --before perf/results/load_v1.0.json \
  --after perf/results/load_v1.1.json

# Salida:
# ========================================
# Comparison: v1.0 vs v1.1
# ========================================
# p95:        687.9 ms → 420.3 ms  (-38.9%) ✅
# p99:        1024.3 ms → 612.1 ms (-40.2%) ✅
# Error rate: 0.56% → 0.0%         (-100%) ✅
# Throughput: 160.7 RPS → 195.2 RPS (+21.5%) ✅
# 
# Result: IMPROVED (4/4 metrics better)
```

---

## 🔐 Configuración de Secrets

### GitHub Secrets Requeridos

```bash
# En GitHub: Settings > Secrets > Actions

PERF_BASE_URL=http://staging.example.com:8080
DB_CONNECTION_STRING=jdbc:postgresql://db.example.com:5432/testdb
DB_USERNAME=perf_user
DB_PASSWORD=***encrypted***
```

### Variables de Entorno Locales

```bash
# .env
export PERF_BASE_URL=http://localhost:8080
export SCENARIO=baseline
export VUS=20
export DURATION=15

# Cargar variables
source .env

# Ejecutar con variables
python perf/scripts/run_perf_tests.py \
  --scenario $SCENARIO \
  --vus $VUS \
  --duration $DURATION
```

---

## 🚀 Quick Start

### Ejecutar Todo en Un Comando

```bash
#!/bin/bash
# perf/run_full_suite.sh

set -e  # Exit on error

echo "🚀 Starting Full Performance Test Suite"

# 1. Build & Start Server
echo "📦 Building application..."
cd registraduria
./mvnw clean package -DskipTests
java -jar target/*.jar &
SERVER_PID=$!
cd ..

# 2. Wait for server warmup
echo "⏳ Waiting for server warmup (30s)..."
sleep 30

# 3. Health check
echo "🏥 Health check..."
curl --fail http://localhost:8080/actuator/health || exit 1

# 4. Run tests
echo "🧪 Running Baseline..."
python perf/scripts/run_perf_tests.py --scenario baseline --vus 20 --duration 15

echo "🧪 Running Load..."
python perf/scripts/run_perf_tests.py --scenario load --vus 60 --duration 20

echo "🧪 Running Stress..."
python perf/scripts/run_perf_tests.py --scenario stress --vus 120 --duration 20

# 5. Stop server
echo "🛑 Stopping server..."
kill $SERVER_PID

# 6. Generate report
echo "📊 Generating report..."
python perf/scripts/generate_report.py

echo "✅ Suite completed! Results in perf/results/"
```

**Ejecutar**:

```bash
chmod +x perf/run_full_suite.sh
./perf/run_full_suite.sh
```

---

## 📚 Referencias

- [k6 Documentation](https://k6.io/docs/)
- [GitHub Actions - Performance Testing](https://docs.github.com/en/actions)
- [Python urllib Documentation](https://docs.python.org/3/library/urllib.html)
- [Spring Boot Actuator](https://docs.spring.io/spring-boot/docs/current/reference/html/actuator.html)

---

[⬅️ Volver a Plan de Pruebas](03-Plan-de-Pruebas.md) | [➡️ Siguiente: Resultados](05-Resultados.md)
