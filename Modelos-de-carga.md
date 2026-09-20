# Modelos de carga

## Cerrado vs. abierto

- **Cerrado (VUs):** se fija cuántos usuarios simultáneos hay. Si el sistema se vuelve lento, cada usuario espera más y el sistema recibe **menos** peticiones por segundo, justo cuando más carga debería recibir. Es el modelo de `baseline`, `load`, `stress`, `spike`, `soak` y `regression`.
- **Abierto (tasa de llegada):** se fija cuántas peticiones por segundo entran, responda como responda el sistema. Si el sistema no da abasto, se forma cola, como ocurre con el tráfico real. Es el modelo de `arrival`.

## Comparación con el script de votantes

Ambos escenarios usan `register_voter_k6.js`, así que también se compara el resultado de negocio.

| Métrica | Baseline (cerrado, 20 VUs) | Arrival (abierto, 100 req/s) |
|---|---|---|
| Duración | 5 min | 5 min |
| Peticiones | 58.837 | 30.000 |
| Throughput logrado | 196 req/s | 99,97 req/s |
| p95 | 1,86 ms | 1,76 ms |
| `http_req_failed` | 0 % | 0 % |
| `register_failed` | 0 % | 0 % |
| Checks de negocio | 100 % | 100 % |

**Lectura:**

- En este entorno local las respuestas tardan menos de 2 ms, así que el sistema tiene margen de sobra en ambos modelos y **no se ve degradación en ninguno**.
- El throughput del cerrado (196 req/s) no lo decide el sistema sino el script: cada iteración hace una pausa de 100 ms (`SLEEP_MS`), así que 20 VUs generan aproximadamente 20 / 0,1 s ≈ 200 req/s. El del abierto lo decide la tasa configurada (100 req/s).
- La diferencia entre modelos solo se volvería crítica si la tasa fijada en `arrival` se acercara a la capacidad real del servicio. Una prueba con una tasa mayor (por ejemplo 500–1000 req/s) para forzar cola **no se ejecutó**; queda como mejora.

## Cuidado al comparar scripts

Por esa pausa de 100 ms, el throughput del script de votantes (196 req/s en baseline con 20 VUs; ~1.698 req/s en load con 200 VUs) **no es comparable** con el del script de personas, que no tiene pausa (~23.000 req/s en baseline).