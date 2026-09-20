# Conclusiones técnicas

1. **El servicio cumple el SLO en baseline, load, stress, spike y regression.** El p95 estuvo entre 1,5 y 32 ms frente al límite de 300 ms, con errores ≤ 0,001 %. El stress a 600 VUs no encontró el punto de saturación.
2. **El soak es el único escenario que no cumple:** 22,34 % de peticiones fallidas (10.218.875 de 45.739.054), con lo que cruzó los umbrales `http_req_failed` y `register_failed`. Los thresholds de latencia solo miden respuestas con status 200 (p95 de 11,40 ms), por eso el p95 parecía sano y **solo la tasa de error delató el problema**.
3. **La causa del soak no está verificada.** Hay dos hipótesis:
   - *Principal:* agotamiento del heap de la JVM por la acumulación de ~35,5 millones de registros exitosos en H2 en memoria, posiblemente con pausas largas de GC que provocan timeouts (el timeout del cliente es de 2 s).
   - *Secundaria:* agotamiento de recursos por abrir una conexión nueva por operación durante mucho tiempo (sin pool).

   **Lo que sabemos del momento del fallo:** el primer aviso `WARN` de k6 que se observó en la consola apareció hacia el segundo 2185 (≈ 36 min). No se guardó el registro completo, así que es una **referencia aproximada, no una medición**: no podemos afirmar con exactitud cuándo empezaron los fallos.

   **Pistas a favor (estimaciones, no mediciones):**
   - En `summary-soak.json` el promedio de todas las peticiones (9,61 ms) es mayor que el de las respuestas 200 (6,21 ms), y el máximo global (2.265 ms) supera al de las 200 (2.002 ms). Las peticiones fallidas fueron más lentas y algunas rozaron los 2 s del timeout.
   - Las 35.520.179 respuestas exitosas repartidas en ~2.185 s dan ≈ 16.300 req/s, un ritmo parecido al de load (18.946) y baseline (23.255). Eso es compatible con que casi todos los éxitos ocurrieran antes de ese momento y que después el servicio dejara de responder.
   - La máquina A tiene 15,9 GB de RAM. Si no se configuró `-Xmx`, el heap máximo por defecto de la JVM es aproximadamente la cuarta parte de la RAM (≈ 4 GB), un límite alcanzable con decenas de millones de filas en H2 en memoria.

   Para confirmarla hay que revisar el log de consola del servicio en esa corrida (buscar `OutOfMemoryError` o `Java heap space`) o repetir el soak midiendo `jvm.memory.used` y `jvm.gc.pause` y registrando los códigos de estado de los fallos.
4. **El defecto del pool es real y medible** (ver [Observabilidad y pool](Observabilidad-y-Pool)), y una prueba unitaria o de integración no lo detecta.
5. **La observabilidad cambió el diagnóstico:** solo la comparación cliente/servidor mostró que la latencia principal ocurría fuera del manejador y que, dentro del servidor, el costo estaba en la conexión JDBC por operación.
6. **El estado de prueba es parte del diseño:** unas corridas de stress parecían mostrar un límite del sistema y en realidad eran ids duplicados y procesos Java zombis (ver [Ejecución](Ejecucion)).
7. **Limitaciones:** dos máquinas distintas, k6 y servicio en el mismo computador, una corrida por variante y un stress que no llegó a saturar el servicio.

## Registro de defectos

El detalle (evidencia, impacto, causa probable) está en `defectos.md` del repositorio.

| ID | Escenario | Resultado obtenido | Estado | Prioridad |
|---|---|---|---|---|
| PERF-01 | Load (máq. B) | 2 conexiones nuevas por petición; servidor 2,51 ms; p95 cliente 31,47 ms | Resuelto en la rama `pool` (pendiente de fusionar) | Media |
| PERF-02 | Soak (máq. A) | 22,34 % de fallos | Abierto | Alta |
| PERF-03 | Load y Stress | 0,003 % (Load sin pool) y 0,001 % (Stress) | Abierto (observación) | Baja |