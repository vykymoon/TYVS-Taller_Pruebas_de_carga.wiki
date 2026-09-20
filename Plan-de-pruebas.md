# Plan de pruebas

## Alcance

- **Endpoint:** `POST /register`.
- **Body de ejemplo:** `{"name":"Ana","id":999001,"age":30,"gender":"FEMALE","alive":true}`.
- **Respuesta esperada:** `200 OK` con cuerpo `VALID`.

## SLA / SLO

| Métrica | Objetivo |
|---|---|
| p95 | ≤ 300 ms |
| p99 | ≤ 800 ms |
| Error rate | < 1 % |

Criterio de aprobación: p95 y p99 dentro del objetivo y errores < 1 %. Los `thresholds` de k6 automatizan el criterio.

## Escenarios

Ver [Tipos de pruebas](Tipos-de-pruebas) y [Modelos de carga](Modelos-de-carga).

## Datos de prueba

- `perf/data/persons.csv` para el script de personas.
- `perf/data/voters.csv`: 512 filas con una columna `expected` y **clases de equivalencia y valores límite** (edad 0, 17/18 y 120/121):

| `expected` | Filas | Qué representa |
|---|---|---|
| `VALID` | 333 | Persona viva, mayor de edad, id nuevo |
| `UNDERAGE` | 99 | Edad de 0 a 17 |
| `DEAD` | 70 | `alive=false` |
| `INVALID_AGE` | 10 | Edad negativa o mayor de 120 |

- **Parametrización:** el script de personas genera ids distintos por VU e iteración (`__VU * 1.000.000 + iteración`); el de votantes admite `ID_BASE`. Sin ids únicos, el servicio responde `DUPLICATED` en lugar de `VALID` y la prueba falla sin que el servicio tenga un problema.
- **Verificaciones (asserts):** código 200 y cuerpo exactamente `VALID` (personas), o el resultado de negocio esperado según el CSV (votantes). Se compara el cuerpo completo porque `INVALID_AGE` también *contiene* la palabra `VALID`.

## Ambiente

Las corridas se hicieron en **dos computadores distintos, por lo que no son comparables entre sí**. Cada tabla de resultados indica de cuál viene.

| | Máquina A | Máquina B |
|---|---|---|
| **Corridas** | baseline, load, stress, spike, soak y regression (personas); baseline y arrival (votantes) | load de votantes; load de personas con observabilidad (sin pool); load de personas con pool |
| **CPU** | AMD Ryzen 7 7700 (8 núcleos, 16 hilos) | AMD Ryzen 5 5600X (6 núcleos, 12 hilos) |
| **RAM** | 15,9 GB | 15,9 GB |
| **Sistema operativo** | Windows 11 Home | Windows 11 Pro |
| **JDK** | OpenJDK Temurin 17.0.20 | OpenJDK Temurin 25.0.4 |
| **Consola** | PowerShell | PowerShell |

k6 corrió en la **misma máquina** que el servicio, así que compite con él por CPU.

## Estado entre corridas

- El servicio se reinició entre corridas para que los ids no se repitieran (la base H2 vive mientras viva el proceso).

## Riesgos y límites

- k6 y el servicio comparten máquina.
- H2 en memoria crece con cada registro.
- Dos máquinas distintas (CPU y versión de JDK diferentes: 17 en la A y 25 en la B) y una sola corrida por variante.
- El escenario de estrés (600 VUs) no llegó a saturar el servicio, así que no se conoce su punto de quiebre.

## Diferencia con la plantilla del README

La plantilla de la matriz del README menciona un baseline de 50 VUs / 15 min y una carga de 20 min, pero los scripts del taller implementan **20 VUs / 5 min** y **14 min**. En esta Wiki se usan los valores reales de los scripts.