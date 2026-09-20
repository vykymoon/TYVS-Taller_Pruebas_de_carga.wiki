# Tipos de pruebas ejecutadas

Cada escenario responde una pregunta distinta sobre el sistema. Se activan con `--env SCENARIO=<nombre>`. **Todos los escenarios de esta tabla se ejecutaron.**

| Escenario | Modelo | Forma | Duración | Para qué |
|---|---|---|---|---|
| `baseline` | cerrado | 20 VUs constantes | 5 min | Referencia estable para comparar |
| `load` | cerrado, rampa | 0→200 VUs (2 min), sostener 10 min, bajar 2 min | 14 min | Comportamiento con la carga esperada |
| `stress` | cerrado, rampa | 200→600 VUs (5 min), sostener 3 min | 10 min | Buscar el punto de saturación |
| `spike` | cerrado, rampa | 50→300 VUs (1 min), volver a 50 | 4 min | Recuperación tras un pico súbito |
| `soak` | cerrado | 100 VUs constantes | 2 h | Fugas de memoria y degradación en el tiempo |
| `regression` | cerrado | 20 VUs constantes | 5 min | Comparar dos builds (aquí, referencia de ruido) |
| `arrival` (solo votantes) | **abierto** | 100 req/s | 5 min | SLO expresado en throughput |

Además se ejecutaron `baseline` y `load` con el script de votantes (`register_voter_k6.js`), que verifica el **resultado de negocio** (que el servicio responda lo *correcto* bajo carga, no solo un 200).

## Qué buscaba cada tipo y qué encontramos

- **Baseline:** medir el servicio "tranquilo". p95 de 1,51 ms y 0 % de errores.
- **Load:** carga esperada. p95 de 18,98 ms y 0 % de errores.
- **Stress:** empujar hasta 600 VUs para hallar el límite. No lo encontramos: p95 de 31,96 ms y 0,001 % de errores.
- **Spike:** subida brusca de 50 a 300 VUs. p95 de 17,81 ms, se recuperó sin errores.
- **Soak:** carga moderada sostenida 2 h. Es el único escenario que falló: 22,34 % de errores.
- **Regression:** mismo código y misma configuración que el baseline. La diferencia que aparece entre ambos (+28 % en p95, con valores menores a 2 ms) mide la **variabilidad natural entre corridas**.

Los números completos están en [Resultados](Resultados).