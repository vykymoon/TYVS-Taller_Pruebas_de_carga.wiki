# Reflexión final

## ¿Qué métrica fue más sensible y por qué?

Para nosotros la métrica más útil fue el **p95 de latencia** y, más aún, la **diferencia entre el p95 que mide k6 y el que mide el servidor**. En el baseline el p95 era de apenas 1,5 ms y bajo carga subió a entre 19 y 32 ms. Eso solo nos decía que el sistema se volvía más lento. Al comparar con Actuator vimos que el servidor tardaba unos 2,5 ms por petición y que el resto del tiempo que veía k6 (unos 9 ms) pasaba fuera del código de negocio, y ahí empezamos a entender dónde buscar.

La **tasa de errores**, en cambio, casi no se movió (≤ 0,001 %) salvo en el soak, donde fue la única señal de que algo iba mal: el p95 de las respuestas exitosas seguía viéndose bien porque no cuenta las peticiones que fallan. Aprendimos que mirar solo la latencia puede engañar.

## ¿Cuál fue el principal cuello de botella y cómo lo mitigaste?

El cuello de botella que encontramos fue que el repositorio abría una **conexión JDBC nueva en cada operación**, y cada petición hacía dos (`existsById` y `save`), sin ningún pool. Lo mitigamos con **HikariCP** (un pool de 20 conexiones, en la rama `pool`). En la misma máquina y con el mismo escenario `load`, el tiempo medio dentro del servidor bajó un 67 % (de 2,51 a 0,83 ms), el throughput subió un 25 % y el p95 de k6 bajó un 32 %.

La mejora fue moderada porque H2 en memoria abre conexiones muy baratas. Además, sigue quedando una parte de la latencia que no explicamos del todo: puede ser el pool de hilos de Tomcat o que k6 comparte CPU con el servicio, pero no lo medimos y por eso no lo afirmamos.

## ¿Qué cambiarías del diseño para mejorar el rendimiento?

- **Usar un pool de conexiones desde el inicio**, en lugar de abrir una conexión por operación.
- **Usar una base de datos persistente** en vez de H2 en memoria. En el soak se acumularon unos 35,5 millones de registros en memoria, y esa es nuestra hipótesis principal del fallo (no la pudimos confirmar).
- **Hacer una sola operación de base por petición** (una restricción única y un `INSERT`), en lugar de consultar primero y guardar después.
- **Añadir observabilidad continua** con Prometheus y Grafana, para no depender de consultas manuales.
- **Ejecutar k6 en una máquina separada** del servicio, para que no compitan por CPU.

## ¿Por qué este defecto no aparece en ninguno de los otros talleres?

Porque en las pruebas unitarias y de integración se hace una petición a la vez. Abrir dos conexiones tarda milisegundos y el resultado es correcto, así que la prueba pasa. El problema solo se nota cuando hay cientos de usuarios simultáneos y esas conexiones se crean y se destruyen miles de veces por segundo. Además, la prueba de carga nos mostró el síntoma (la latencia más alta), pero fue Actuator el que nos ayudó a ver la causa.

## Lo que aprendimos como equipo

- Era nuestra primera vez con pruebas de carga y vimos que **preparar bien la prueba importa tanto como ejecutarla**. En las primeras corridas de stress aparecieron errores desde unos 137–214 usuarios y parecían un límite del sistema, pero eran ids duplicados y procesos de Java que habían quedado abiertos. Desde entonces reiniciamos el servicio y cerramos Java antes de cada corrida.
- Una prueba de carga sin observabilidad nos dice que algo va mal; con observabilidad nos dice **qué** arreglar.
- El promedio engaña: hay que mirar percentiles, tasa de errores y, cuando se puede, el lado del servidor.
- Solo hicimos **una corrida por variante**. La corrida `regression` (mismo código que el baseline) varió un 28 % en el p95, aunque con tiempos menores a 2 ms, así que para confirmar una mejora conviene repetir cada corrida.
- Trabajar en **dos computadores distintos** (con otra CPU y otra versión de JDK) nos obligó a no mezclar resultados entre máquinas.
- **Nos quedó algo sin resolver:** el soak falló en el 22,34 % de las peticiones. Tenemos dos hipótesis (memoria por H2 en memoria y conexiones sin pool), pero no las confirmamos. El siguiente paso sería repetirlo con el pool midiendo la memoria.