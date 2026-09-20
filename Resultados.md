# Resultados

## Máquina A: script de personas y de votantes

| Escenario | Peticiones | req/s | Prom. (ms) | Mediana (ms) | p90 (ms) | p95 (ms) | Máx. (ms) | Errores | ¿Cumple SLO? |
|---|---|---|---|---|---|---|---|---|---|
| baseline | 6.976.505 | 23.255 | 0,65 | 1,00 | 1,01 | 1,51 | 166,3 | 0 % | Sí |
| load | 15.914.224 | 18.946 | 7,34 | 5,95 | 13,98 | 18,98 | 263,4 | 0 % | Sí |
| stress | 11.869.454 | 19.782 | 12,83 | 10,45 | 25,20 | 31,96 | 492,4 | 0,001 % (122) | Sí |
| spike | 4.529.010 | 18.871 | 5,83 | 3,78 | 12,83 | 17,81 | 227,2 | 0 % | Sí |
| soak | 45.739.054 | 6.353 | 9,61 | 3,00 | 7,76 | 10,44 | 2.265,5 | **22,34 % (10.218.875)** | **No** |
| regression | 6.754.929 | 22.516 | 0,69 | 0,62 | 1,47 | 1,93 | 159,2 | 0 % | Sí |
| votantes-baseline | 58.837 | 196 | 1,26 | 1,06 | 1,65 | 1,86 | 179,8 | 0 % | Sí |
| votantes-arrival | 30.000 | 100 | 0,93 | 0,83 | 1,58 | 1,76 | 143,6 | 0 % | Sí |

**Máquina B, script de votantes, `load` (200 VUs):** 1.426.352 peticiones, 1.698 req/s, promedio 0,49 ms, p95 1,07 ms, máximo 110,0 ms, 0 % de errores y 100 % de respuestas de negocio correctas. Cumple el SLO.

El resumen JSON de k6 no guarda el p99, pero los umbrales de p95 y p99 (< 300 ms y < 800 ms) se cumplieron en todas las corridas, incluido el soak. **El soak solo falló los umbrales de errores** (`http_req_failed` y `register_failed`).

**Nota sobre el p95 del soak:** k6 reporta dos valores. El p95 de **todas** las peticiones (`http_req_duration`) es 10,44 ms; el p95 solo de las respuestas con status 200 (`http_req_duration{status:200}`), que es el que evalúan los thresholds de latencia, es 11,40 ms.

> 📷 **[Captura: salida de k6 de un escenario, por ejemplo baseline o load]**
><img width="400" height="495" alt="Captura 3" src="https://github.com/user-attachments/assets/2ec78f37-c495-40ab-859c-9b698c80f09c" />



## Comparación contra baseline (script de personas, máquina A)

| Escenario | p95 (ms) | p95 vs baseline | req/s vs baseline |
|---|---|---|---|
| baseline | 1,51 | — | — |
| load | 18,98 | ×12,6 (+1.159 %) | −18,5 % |
| stress | 31,96 | ×21,2 (+2.020 %) | −14,9 % |
| spike | 17,81 | ×11,8 (+1.081 %) | −18,9 % |
| regression | 1,93 | +28 % | −3,2 % |
| soak | 10,44 | ×6,9 (+593 %) | −72,7 % (y 22,34 % de errores) |

**Cómo leerla:**

- El baseline es una referencia muy tranquila (p95 de 1,5 ms), por eso los porcentajes son enormes aunque **todos los p95 siguen muy por debajo del SLO de 300 ms**.
- `regression` compara el mismo código con la misma configuración que baseline y aun así muestra +28 % en p95 y −3,2 % en throughput. Es la **variabilidad entre corridas** a esa escala (por debajo de 2 ms) y sirve como referencia de ruido.
- El soak usa 100 VUs y 2 h, así que su comparación con el baseline (20 VUs) es solo orientativa. Lo relevante del soak es la tasa de error.
- El stress a 600 VUs **no encontró el punto de saturación**.
- Los throughputs del script de votantes no se comparan con estos (tiene pausa de 100 ms por iteración).

### Por qué el soak "parece sano" en latencia pero falló

Los thresholds de latencia se definen sobre `http_req_duration{status:200}`, es decir, **solo miden respuestas exitosas**. Su p95 fue de 11,40 ms (10,44 ms si se cuentan todas las peticiones), muy por debajo de 300 ms, así que pasaron tanto p95 < 300 ms como p99 < 800 ms. Las 10.218.875 peticiones fallidas quedan fuera de esa métrica. **Solo la tasa de error (`http_req_failed` y `register_failed`, 22,34 %) delató el problema.** Además, el throughput medio cayó a 6.353 req/s frente a ~23.255 req/s del baseline.

## Matriz de rendimiento

| Escenario | Modelo | Duración | SLO | Resultado obtenido | ¿Cumple? | Artefacto |
|---|---|---|---|---|---|---|
| Baseline | 20 VUs constantes | 5 min | p95 ≤ 300 ms, error < 1 % | p95 1,51 ms; 0 % | Cumple | `summary-baseline.json` |
| Load | 0→200 VUs | 14 min | p95 ≤ 300 ms, error < 1 % | p95 18,98 ms; 0 % | Cumple | `summary-load.json` |
| Stress | 200→600 VUs | 10 min | p95 ≤ 300 ms, error < 1 % | p95 31,96 ms; 0,001 % | Cumple | `summary-stress.json` |
| Spike | 50→300→50 VUs | 4 min | p95 ≤ 300 ms, error < 1 % | p95 17,81 ms; 0 % | Cumple | `summary-spike.json` |
| Soak | 100 VUs constantes | 2 h | error < 1 % | p95 10,44 ms; **22,34 %** | **No cumple** | `summary-soak.json` |
| Regression | 20 VUs constantes | 5 min | p95 ≤ 300 ms, error < 1 % | p95 1,93 ms; 0 % | Cumple | `summary-regression.json` |
| Votantes baseline | 20 VUs (cerrado) | 5 min | error de negocio < 1 % | p95 1,86 ms; 0 % | Cumple | `summary-voters-baseline.json` |
| Votantes arrival | 100 req/s (abierto) | 5 min | error de negocio < 1 % | p95 1,76 ms; 0 % | Cumple | `summary-voters-arrival.json` |
| Votantes load (máq. B) | 0→200 VUs | 14 min | error de negocio < 1 % | p95 1,07 ms; 0 % | Cumple | `summary-voters-load.json` |
| Load sin pool (máq. B) | 0→200 VUs | 14 min | p95 ≤ 300 ms, error < 1 % | p95 31,47 ms; 0,003 % | Cumple | `summary-load-observabilidad.json` |
| Load con pool (máq. B) | 0→200 VUs | 14 min | p95 ≤ 300 ms, error < 1 % | p95 21,50 ms; 0 % | Cumple | `summary-load-pool.json` |

Las corridas de la máquina A y de la B **no son comparables entre sí**.