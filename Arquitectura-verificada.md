# Arquitectura verificada

La arquitectura hexagonal (ADR-001) no se deja como un dibujo: se verifica con pruebas que corren en cada cambio. El SLO tampoco es una intención: es un umbral que detiene el pipeline.

## Las cuatro reglas de ArchUnit

Están en `ArquitecturaTest.java` como *funciones de aptitud*: no prueban lógica de negocio, prueban una propiedad de la arquitectura.

| Regla | Qué verifica |
|---|---|
| `dominioNoDependeDeCapasExternas` | Ninguna clase de `dominio` usa `aplicacion`, `adaptadores` ni `configuracion`. |
| `dominioNoDependeDeFrameworks` | El dominio no usa Spring, JPA, Hibernate, Bean Validation ni Jackson. |
| `aplicacionSoloDependeDelDominioYDeSusPuertos` | La aplicación solo usa el dominio, sus propios puertos y `java.*`. |
| `adaptadoresAisladosEntreSi` | Los adaptadores dependen hacia adentro y no se conocen entre sí. |

Se ejecutan en local y en el job *Build, pruebas, cobertura y arquitectura*:

```sh
mvn -B test -Dtest=ArquitecturaTest -Dsurefire.failIfNoSpecifiedTests=false
```


## Ejecución en rojo y recuperación (ejercicio 3)

En una rama aparte (`ejercicio/3-arquitectura`) se cambió, dentro de `Reserva.java`, la validación de `registradaPor` por `org.springframework.util.StringUtils.hasText(...)`. El código **compila** y las pruebas de negocio **pasan**, pero el dominio quedó acoplado a Spring. Solo ArchUnit lo detecta:

- En local, `mvn -B test -Dtest=ArquitecturaTest ...` falla con `Architecture Violation` y señala que `Reserva.nueva(...)` llama a `StringUtils.hasText`.
- En el Pull Request, falla el check **Build, pruebas, cobertura y arquitectura** y la fusión queda bloqueada.

![Captura 32 – Violación detectada en local](images/32.png)
![Captura 33 – PR con el check en rojo](images/33.png)
![Captura 34 – Log con Architecture Violation](images/34.png)

**Recuperación.** Como indica `AGENTS.md`, cuando una regla falla se cambia el código, nunca la regla. Se restauró `Reserva.java` desde `main` en un segundo commit y el check volvió a verde en el mismo Pull Request. Después se cerró sin fusionar.

![Captura 35 – Mismo PR con los checks otra vez en verde](images/35.png)

## SLO con k6

El SLO del servicio está escrito como `thresholds` en `perf/slo.js`:

```js
thresholds: {
  http_req_duration: ['p(95)<500'], // el 95 % de las peticiones responde en menos de 500 ms
  http_req_failed: ['rate<0.01'],   // menos del 1 % de las peticiones falla
  checks: ['rate>0.99'],
},
```

La prueba genera 20 iteraciones por segundo durante 30 segundos: 4 de cada 5 consultan reservas y 1 de cada 5 crea y cancela una. Si un umbral no se cumple, k6 termina con código 99 y el job falla.

**En local** (contra el sistema levantado con Docker Compose): p95 = **23,03 ms**, 0 % de peticiones fallidas y 100 % de los checks en verde (843 peticiones).


**En el pipeline**, la prueba corre contra el entorno **ya desplegado** en el paso *Prueba de carga del SLO (k6)* del job *Desplegar y verificar*, y su resumen se publica como el artefacto `reporte-slo`.

![Captura 18 – Pasos Prueba de humo y Prueba de carga del SLO en verde](images/18.png)

## El SLO deteniendo el pipeline (ejercicio 5)

Se agregó a propósito `Thread.sleep(600)` en `ReservaController.listar` ("una consulta lenta"). Las pruebas unitarias y de integración pasan y los cinco checks del Pull Request salen en verde: **ningún control previo ve el problema**. Al llegar a `main`, el job *Desplegar y verificar* falla en el paso *Prueba de carga del SLO* porque el p95 supera los 500 ms (p95 = **610,03 ms**, 0 % de errores), y el paso *Reversión automática* devuelve la versión anterior. Después se revirtió el commit con un Pull Request.

![Captura 38 – CD con el SLO en rojo](images/38.png)
![Captura 39 – Log del SLO con el p95 por encima de 500 ms](images/39.png)

Esto muestra por qué hacen falta los dos controles: ArchUnit protege la **estructura** del código antes de fusionar, y el SLO protege el **comportamiento** del sistema una vez desplegado.
