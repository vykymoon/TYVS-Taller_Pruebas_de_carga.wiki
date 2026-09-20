# Taller de Pruebas de Carga y Rendimiento

> **Materia:** Diseño y Arquitectura de Software · **Equipo:** Victor Luna, Federico Valdez y Daniel Sanabria · **Fecha de entrega:** domingo 20 de septiembre de 2026, 11:59 p. m.
> **Repositorio:** https://github.com/vykymoon/TYVS-Taller_Pruebas_de_carga · **Rama con el pool de conexiones:** `pool`

## ¿De qué trata este trabajo?

Es la primera vez que el equipo diseña y ejecuta pruebas de carga. Medimos el rendimiento de un servicio Spring Boot (`registraduria/`) con **k6**, definimos un SLO, ejecutamos 7 escenarios de carga y usamos **Spring Boot Actuator** para explicar *por qué* la latencia se comportó como lo hizo. Encontramos un cuello de botella (una conexión JDBC nueva por operación), lo corregimos con **HikariCP** y volvimos a medir.

## Sistema bajo prueba

- **Servicio:** `registraduria/`, Spring Boot con `POST /register` (registra personas/votantes) y base de datos H2 en memoria.
- **Respuesta esperada:** `200 OK` con cuerpo `VALID`. Otros resultados de negocio: `UNDERAGE`, `DEAD`, `INVALID_AGE` y `DUPLICATED`.
- **Herramientas:** k6 v2.2.0 (`perf/scripts/register_person_k6.js` y `register_voter_k6.js`) y Spring Boot Actuator (`/actuator/metrics`, `/actuator/prometheus`).

## Objetivo de rendimiento (SLO)

| Métrica | Objetivo |
|---|---|
| p95 de latencia | ≤ 300 ms |
| p99 de latencia | ≤ 800 ms |
| Tasa de error | < 1 % |

Los `thresholds` de k6 hacen de *gate*: si se incumplen, k6 termina con código distinto de cero.

## Resumen de resultados

- El servicio **cumple el SLO** en baseline, load, stress, spike y regression: p95 entre 1,5 y 32 ms frente al límite de 300 ms, con errores ≤ 0,001 %.
- El escenario de **stress a 600 VUs no llegó a saturar** el servicio.
- El **soak (2 h, 100 VUs) no cumple**: 22,34 % de peticiones fallidas. La causa no está verificada (ver [Conclusiones técnicas](Conclusiones-tecnicas)).
- La comparación cliente/servidor con Actuator mostró que **~79 % de la latencia percibida ocurre fuera del manejador**, y que dentro del servidor el costo era abrir 2 conexiones JDBC por petición.
- Con **HikariCP** (pool de 20 conexiones): −67 % en el tiempo medio dentro del servidor, +25 % de throughput y −32 % en el p95 visto por k6 (ver [Observabilidad y pool](Observabilidad-y-Pool)).

## Contenido de la Wiki

1. [Tipos de pruebas](Tipos-de-pruebas)
2. [Modelos de carga](Modelos-de-carga)
3. [Plan de pruebas](Plan-de-pruebas)
4. [Ejecución](Ejecucion)
5. [Resultados](Resultados)
6. [Observabilidad y pool de conexiones](Observabilidad-y-Pool)
7. [Conclusiones técnicas](Conclusiones-tecnicas)
8. [Mejoras propuestas](Mejoras-propuestas)
9. [Reflexión final](Reflexion-final)

## Glosario rápido

| Término | Qué significa |
|---|---|
| **VU** (usuario virtual) | Un "usuario" simulado por k6 que envía peticiones en bucle. |
| **Throughput** | Peticiones atendidas por segundo (req/s). |
| **p95 / p99** | El 95 % (o 99 %) de las peticiones respondió en ese tiempo o menos. Es más informativo que el promedio porque muestra la "cola" de las respuestas lentas. |
| **SLO** | Objetivo de nivel de servicio que nos fijamos (por ejemplo, p95 ≤ 300 ms). |
| **Modelo cerrado** | Se fija cuántos usuarios simultáneos hay; el throughput depende de lo rápido que responda el sistema. |
| **Modelo abierto** | Se fija cuántas peticiones por segundo llegan, responda como responda el sistema. |
| **Threshold** | Umbral de k6 que marca la corrida como fallida si se incumple. |
| **Actuator** | Módulo de Spring Boot que expone métricas del servidor (latencia, hilos, GC). |
