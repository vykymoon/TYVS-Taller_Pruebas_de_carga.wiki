# Ejecución

## Cómo se ejecutó

Los comandos de Maven se ejecutan **dentro de `registraduria/`** y los de k6 **desde la raíz del repositorio** (las rutas `perf/...` son relativas a ella). Las corridas de la máquina A se ejecutaron entre el 17 y el 19 de septiembre de 2026.

```bash
# Terminal A: servicio (desde registraduria/)
mvn -DskipTests spring-boot:run
curl http://localhost:8080/actuator/health        # debe responder {"status":"UP", ...}

# Terminal B: k6 (desde la RAÍZ del repositorio)
k6 run --env BASE_URL=http://localhost:8080 --env SCENARIO=load perf/scripts/register_person_k6.js
k6 run --env BASE_URL=http://localhost:8080 --env SCENARIO=load perf/scripts/register_voter_k6.js
```

En Windows/PowerShell, la petición de verificación se hizo así:

```powershell
Invoke-RestMethod -Uri "http://localhost:8080/register" -Method POST -ContentType "application/json" -Body '{"name":"Ana","id":999001,"age":30,"gender":"FEMALE","alive":true}'
# VALID
```
> 📷 **[Captura 1: `/actuator/health` respondiendo `UP`]**
> <img width="1000" height="200" alt="captura-1-health-check" src="https://github.com/user-attachments/assets/d2212f95-f7f9-44ea-b487-cb7e1db912a5" />


> 📷 **[Captura 2: `POST /register` devolviendo `VALID`]**
><img width="2200" height="200" alt="captura-2-post-register-valid" src="https://github.com/user-attachments/assets/07425f22-740e-4987-8b99-87698b843995" />


Cada corrida escribe su resumen en `perf/results/`: `summary-<escenario>.json` (personas) o `summary-voters-<escenario>.json` (votantes). La carpeta está en `.gitignore`, por lo que los resúmenes se versionaron con una excepción o con `git add -f`.

> 📷 **[Captura 3: salida de k6 de baseline, con los thresholds en verde]**
><img width="400" height="495" alt="Captura 3" src="https://github.com/user-attachments/assets/976403e8-0cdf-44ca-9e05-261324f282eb" />


> 📷 **[Captura 4: salida de k6 de load o de stress, con los thresholds en verde]**
><img width="400" height="495" alt="Captura 4" src="https://github.com/user-attachments/assets/c4d25478-78db-4f3f-b44b-c2dbcedd18de" />


> 📷 **[Captura 5: salida de `register_voter_k6.js` con `register_failed` en 0 %]**
><img width="400" height="600" alt="Captura 5" src="https://github.com/user-attachments/assets/21d22019-0b10-4e08-b6a2-668c6e097f6f" />


> 📷 **[Captura 6: JSON del soak (`summary-soak.json`) mostrando `ok: false` en los thresholds de errores]**
><img width="400" height="495" alt="Captura 6" src="https://github.com/user-attachments/assets/e895b5f9-d0ac-47d7-90c7-b79cecc9db2e" />



## Observabilidad durante la corrida `load`

1. Hacia el minuto 8 (meseta de 200 VUs): `curl http://localhost:8080/actuator/metrics/jvm.threads.live`.
2. Al terminar, **sin reiniciar el servicio**: `http.server.requests`, `jvm.threads.peak` y `/actuator/prometheus`. El p95 del servidor se calcula con el histograma de buckets de `/actuator/prometheus`.

Los resultados están en [Observabilidad y pool de conexiones](Observabilidad-y-Pool).

## Corridas con pool de conexiones

Las corridas del "método" del pool (HikariCP) se hicieron desde la rama **`pool`** (`git checkout pool`), con el mismo escenario `load` y el servicio recién iniciado.

## Integración continua (GitHub Actions)

- El flujo está en `perf/ci/github-actions.yml` y se copia a `.github/workflows/perf.yml` (GitHub solo lee workflows desde esa carpeta).
- **Levanta el servicio él mismo:** empaqueta el proyecto, lanza el jar en segundo plano y **espera a `/actuator/health`** antes de correr k6.
- **En cada pull request corre solo el escenario corto** (baseline). Los escenarios largos van por `workflow_dispatch` o nocturnos, porque `load` dura casi 15 minutos y bloquearía la revisión.
- **El gate son los `thresholds` de k6:** si el p95 supera el SLO o los errores pasan del 1 %, k6 termina con código distinto de cero y el paso falla.
- **Artefactos:** los `summary-*.json` de cada corrida.


## Lecciones sobre el entorno de pruebas

En las primeras corridas de `stress` aparecieron errores masivos (`status=0` / `connection refused`) alrededor de 137–214 VUs, muy por debajo de los 600 objetivo. Parecían un límite del sistema, pero **no lo eran**:

- Había **ids duplicados** de corridas anteriores porque el servicio no se había reiniciado.
- Había **instancias de Java "zombis"** compitiendo por el puerto 8080.

Una vez el entorno quedó limpio, `stress` completó los 10 minutos y los 600 VUs (p95 de 31,96 ms, 0,001 % de errores). También se descartó una corrida de `load` contaminada por reinicios mezclados y se usó una versión válida.

**Regla que adoptamos:** matar el proceso de Java antes de cada corrida (`Stop-Process -Name java -Force`) y reiniciar el servicio, en lugar de confiar en `Ctrl+C`. La **gestión del estado de prueba es parte del diseño de una prueba de carga**: sin ella se ven cuellos de botella falsos que no son del código.

## Artefactos (`perf/results/`)

| Archivo | Máquina | Rama | Qué es |
|---|---|---|---|
| `summary-baseline.json`, `summary-load.json`, `summary-stress.json`, `summary-spike.json`, `summary-soak.json`, `summary-regression.json` | A | `master` | Resúmenes k6, script de personas |
| `summary-voters-baseline.json`, `summary-voters-arrival.json` | A | `master` | Resúmenes k6, script de votantes |
| `summary-voters-load.json` | B | `master` | `load` del script de votantes |
| `summary-load-observabilidad.json` | B | `master` | `load` sin pool (base de la comparación cliente/servidor) |
| `actuator-requests.json`, `actuator-hilos.json`, `actuator-hilos-pico.json`, `actuator-prometheus.txt` | B | `master` | Métricas de Actuator sin pool |
| `summary-load-pool.json` | B | `pool` | `load` con pool |
| `actuator-requests-pool.json`, `actuator-hilos-pool.json`, `actuator-hilos-pico-pool.json`, `actuator-prometheus-pool.txt` | B | `pool` | Métricas de Actuator con pool |

`summary-baseline-person.json` y `summary-load-original.json` no se usan en el análisis: los resultados salen de `summary-baseline.json` y `summary-load.json`.