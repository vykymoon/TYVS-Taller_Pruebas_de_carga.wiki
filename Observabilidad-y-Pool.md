# Observabilidad y pool de conexiones

Hasta aquí todo lo medido por k6 viene **del lado del cliente**: responde *qué* pasó, no *por qué*. Para explicar la latencia usamos las métricas del **servidor** con Spring Boot Actuator y comparamos ambas.

## 1. Cliente (k6) contra servidor (Actuator): `load`, sin pool, máquina B

| Métrica | k6 (cliente) | Actuator (servidor) |
|---|---|---|
| Peticiones exitosas | 10.293.637 (+ 330 fallidas = 10.293.967 totales) | 10.293.637 |
| Promedio | 11,96 ms | 2,51 ms |
| Mediana | 9,33 ms | < 1 ms (el 79,9 % respondió en ≤ 1 ms) |
| p95 | 31,47 ms | ≈ 13,8 ms |
| p99 | no se guarda en el JSON | ≈ 34,8 ms |
| Hilos vivos (lectura puntual durante la corrida) | | 212 |

**Cómo se obtuvieron los valores del servidor:** el promedio es `TOTAL_TIME / COUNT` (25.885,6 s / 10.293.637). El p95 y el p99 se calcularon interpolando el histograma de buckets de `/actuator/prometheus` (`http_server_requests_seconds_bucket`), porque el endpoint `/actuator/metrics/http.server.requests.percentile` no existe en este servicio (responde 404). Las líneas `quantile=` del mismo archivo cubren solo una ventana de ~2 minutos al final de la corrida y no se usaron.

> 📷 **[Captura 1: Actuator sin pool. `actuator-prometheus.txt` con las líneas de `http_server_requests_seconds_count` / `_sum` de `/register` y el valor de hilos vivos (212)]**
><img width="2200" height="150" alt="Captura 8" src="https://github.com/user-attachments/assets/6fdb7ee1-7fa1-4025-b472-cdeb1da2b680" />



### Diagnóstico

- **Los conteos cuadran.** k6 y el servidor cuentan exactamente las mismas 10.293.637 respuestas exitosas, lo que confirma que ambos hablan de la misma corrida. El servidor no registró ningún 5xx: las 330 peticiones fallidas de k6 nunca llegaron a contarse como respuestas exitosas (causa no verificada; probable error de conexión antes de llegar a la aplicación).
- **La mayor parte de la latencia ocurre fuera del manejador.** El servicio tarda ~2,5 ms por petición, pero el cliente observa ~12 ms: alrededor del 79 % de la latencia percibida sucede fuera del código de negocio. Puede deberse a la red local, a la espera de un hilo de Tomcat o a la competencia por CPU con k6 (que corre en la misma máquina).
- **Los 212 hilos vivos no bastan para afirmar que Tomcat estaba encolando.** Con ~12.255 req/s y ~2,51 ms por petición, en promedio solo hay ≈ 31 peticiones dentro del manejador al mismo tiempo (throughput × tiempo de servicio, "ley de Little"), muy por debajo de los 200 hilos de Tomcat. La explicación más probable del tiempo fuera del manejador es la CPU compartida con k6, pero **es una hipótesis que no medimos**.
- **Dentro del servidor, el costo estaba en la persistencia.** `RegistryRepository.getConnection()` usa `DriverManager.getConnection(...)`, así que cada petición abre **2 conexiones JDBC nuevas** (`existsById` + `save`), sin pool. Es un defecto que una prueba unitaria o de integración no detecta.

## 2. El cambio: HikariCP (rama `pool`)

- Se agregó la dependencia **HikariCP 5.1.0** en `pom.xml` y `RegistryRepository.getConnection()` pasó a usar un **pool de 20 conexiones**.
- El cambio y las corridas están en la rama [`pool`](https://github.com/vykymoon/TYVS-Taller_Pruebas_de_carga/tree/pool). Se comparó contra el mismo escenario (`load`, 200 VUs), en la misma máquina (B) y con el servicio recién iniciado en ambas corridas.
- Las diferencias exactas con la rama principal se pueden ver en la [comparación `master...pool`](https://github.com/vykymoon/TYVS-Taller_Pruebas_de_carga/compare/master...pool).

> 📷 **[Captura 2: diff del cambio en `pom.xml` y `RegistryRepository.java` (GitHub → Compare `master...pool`)]**
><img width="1700" height="877" alt="Captura 9" src="https://github.com/user-attachments/assets/395b6075-f23b-4faf-87c5-261e77f1b005" />



## 3. Antes y después del pool: `load`, 200 VUs, máquina B

| Métrica | Sin pool | Con pool | Cambio |
|---|---|---|---|
| Peticiones (14 min) | 10.293.967 | 12.908.427 | +25,4 % |
| Throughput | 12.255 req/s | 15.367 req/s | +25,4 % |
| Promedio (k6) | 11,96 ms | 8,89 ms | −25,7 % |
| p95 (k6) | 31,47 ms | 21,50 ms | −31,7 % |
| Máximo (k6) | 909,6 ms | 715,5 ms | −21,3 % |
| Errores | 330 (0,003 %) | 0 | |
| Promedio servidor | 2,51 ms | 0,83 ms | −67,2 % |
| p95 servidor | ≈ 13,8 ms | ≈ 3,3 ms | −76 % |
| p99 servidor | ≈ 34,8 ms | ≈ 11,5 ms | −67 % |
| Respuestas ≤ 1 ms (servidor) | 79,9 % | 91,5 % | |
| Hilos vivos (lectura puntual) | 212 | 214 | ≈ igual |

> 📷 **[Captura 3: Actuator con pool. `actuator-prometheus-pool.txt` con las líneas de `http_server_requests_seconds_count` / `_sum` de `/register` y los hilos vivos (214)]**
><img width="2200" height="200" alt="Captura 10" src="https://github.com/user-attachments/assets/d49d059a-2f61-4036-bd2f-1df7819e2daf" />



### Interpretación

- El pool redujo a **un tercio** el tiempo dentro del servidor y mejoró todas las métricas del cliente.
- La mejora en el cliente (−26 % a −32 %) es menor que en el servidor (−67 %) porque el tiempo **fuera del manejador** apenas cambió: ~9,4 ms sin pool y ~8,1 ms con pool. Antes el servidor era el 21 % de la latencia percibida y ahora es el 9 %.
- Los hilos siguen cerca de 200: el siguiente cuello de botella probable es el pool de hilos de Tomcat o la CPU compartida con k6 (hipótesis, no confirmada con una medición).
- El efecto es moderado porque **H2 en memoria abre conexiones muy baratas**. Con una base de datos real (red, autenticación, TLS) el costo de abrir una conexión por petición sería mucho mayor y el pool importaría más.
- **Limitación:** es **una corrida por variante**. La corrida `regression` (mismo código que baseline) mostró +28 % de diferencia en p95 solo por variabilidad, aunque a una escala mucho menor (< 2 ms). La mejora del servidor (−67 %) está claramente por encima de ese ruido; la del p95 de k6 conviene confirmarla repitiendo cada variante.
- La corrida con pool fue de `load` (14 min). **No se repitió el soak con pool**, así que no sabemos si el pool cambia el comportamiento del soak.