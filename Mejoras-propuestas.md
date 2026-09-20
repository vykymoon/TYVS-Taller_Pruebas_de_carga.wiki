# Mejoras propuestas

1. **Mantener HikariCP.** Fusionar la rama `pool` en la principal una vez acordado con el equipo, y monitorear sus métricas (`hikaricp.connections.active` y `pending`) para dimensionar el pool.
2. **Reducir de dos idas a la base a una.** `existsById` seguido de `save` son dos operaciones y no son atómicas. Una restricción única y un único `INSERT` simplificarían el flujo (sugerencia de diseño).
3. **Base de datos persistente en lugar de H2 en memoria**, y monitoreo del heap (`jvm.memory.used`, GC) durante el soak para confirmar o descartar la hipótesis del defecto PERF-02.
4. **Repetir el soak con el pool** (2 h, o una versión de 30–40 min midiendo `jvm.memory.used` cada minuto) para saber si HikariCP cambia el comportamiento.
5. **Dimensionar el pool de hilos de Tomcat** (`server.tomcat.threads.max`) y ejecutar k6 desde otra máquina, para no competir por CPU con el servicio.
6. **Endurecer el gate.** Mantener la tasa de error como criterio decisivo: la latencia medida solo sobre respuestas 200 no basta para detectar un soak degradado.
7. **Observabilidad continua:** Prometheus + Grafana con `/actuator/prometheus` en lugar de consultas manuales.
8. **Repetir cada corrida clave** (mínimo dos veces) y documentar el hardware de cada máquina.
9. **Probar el modelo abierto cerca de la capacidad** (por ejemplo 500–1000 req/s) para ver cómo se forma la cola.