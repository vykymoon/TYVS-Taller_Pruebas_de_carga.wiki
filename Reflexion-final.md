# Reflexión final

## ¿Qué métrica fue más sensible y por qué?

El **p95 de latencia** y, sobre todo, la **brecha entre el p95 del cliente y el del servidor**. El p95 pasó de 1,5 ms en baseline a 19–32 ms bajo carga, y la comparación separó la latencia del manejador (~2,5 ms) de la que ocurre fuera de él (~9 ms). La **tasa de errores** casi no reaccionó (≤ 0,001 %) salvo en el soak, donde fue el único indicador que delató el problema, porque el p95 medido solo sobre respuestas 200 seguía pareciendo sano.

## ¿Cuál fue el principal cuello de botella y cómo lo mitigaste?

La **conexión JDBC nueva en cada operación** (2 por petición, sin pool). La mitigamos con **HikariCP** (pool de 20 conexiones): −67 % en el tiempo medio dentro del servidor, +25 % de throughput y −32 % en el p95 visto por k6. Queda como posible cuello de botella residual el pool de hilos de Tomcat (~200) y la CPU compartida con k6, aunque no lo confirmamos con una medición.

## ¿Qué cambiarías del diseño para mejorar el rendimiento?

- Usar un **pool de conexiones desde el inicio**.
- Usar una **base de datos persistente** en vez de H2 en memoria.
- Hacer **una sola operación de base por petición** (restricción única + `INSERT`).
- Añadir **observabilidad continua** con Prometheus y Grafana.
- Ejecutar **k6 en una máquina separada** del servicio.

## ¿Por qué este defecto no aparece en ninguno de los otros talleres?

Porque las pruebas unitarias y de integración ejecutan **una petición a la vez**: abrir dos conexiones cuesta milisegundos y el resultado es correcto. El costo solo se vuelve visible **con concurrencia**, cuando se suman cientos de conexiones creadas y destruidas por segundo y las peticiones empiezan a encolarse. Una prueba de carga muestra el síntoma (p95 alto) y solo la observabilidad explica la causa.

## Lo que aprendimos como equipo

- Una prueba de carga sin observabilidad dice que algo va mal; con observabilidad dice **qué** arreglar.
- El promedio engaña: hay que mirar percentiles, errores y, cuando se puede, el lado del servidor.
- El **estado de la prueba** (ids, reinicios, procesos viejos) puede producir falsos cuellos de botella.
- Una sola corrida no basta para afirmar una mejora: hay que repetirla y medir el ruido (`regression`).