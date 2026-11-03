# Reversión

Como las imágenes son inmutables (`sha-<commit>`), revertir es desplegar de nuevo la etiqueta anterior. La reversión cambia la imagen de la aplicación, **no los datos**: el volumen de PostgreSQL se conserva, y `schema.sql` solo crea tablas e índices si no existen, así que el esquema es compatible con la versión anterior.

El procedimiento se probó de tres formas, porque un procedimiento que no se ha ensayado no sirve durante un incidente.

## 1. Reversión local

Se construyeron dos versiones (`reservas:v1` con `VERSION=1.0.0-v1` y `reservas:v2` con `VERSION=1.0.0-v2`), se desplegaron con `scripts/deploy.sh` y se verificó cada una con `scripts/smoke-test.sh <versión>`. `deploy.sh` guarda en `~/.reservas-despliegue/` cuál estaba desplegada antes (`actual` y `anterior`). Después, `scripts/rollback.sh` volvió a `reservas:v1` y repitió la prueba de humo, que pasó. Por último, se comprobó que la prueba de humo **falla** si la versión no es la esperada (`smoke-test.sh 9.9.9` termina con código 1).

![Captura 07 – Despliegue de v1 y v2, reversión a v1 y humo en verde](images/07.png)

## 2. Reversión manual desde GitHub

*Actions → CD → Run workflow*, escribiendo el tag de la versión anterior (el `sha-...` de la imagen `1.0.0`). El job **Reversión manual** valida el tag, **verifica la firma** de esa imagen, la despliega y ejecuta la prueba de humo. Después, `/actuator/info` mostró la versión anterior (`1.0.0`) en lugar de la `1.1.0`.

![Captura 22 – Reversión manual en verde](images/22.png)

**Un primer intento falló por la validación del tag.** El tag se pegó con un espacio al inicio y el paso *Validar el tag* lo rechazó (`Tag no válido`). Es el comportamiento esperado: el workflow comprueba el valor con la expresión regular `^[A-Za-z0-9._-]+$` antes de usarlo en el login y el despliegue, para que una entrada manual no pueda llegar a un comando de shell con caracteres inesperados. Se volvió a lanzar escribiendo el tag a mano.

## 3. Reversión automática (ejercicio 5)

Con `Thread.sleep(600)` en `ReservaController.listar`, la versión nueva pasó todas las pruebas y los cinco checks del Pull Request, pero incumplió el SLO una vez desplegada. En el job *Desplegar y verificar*:

1. El paso **Prueba de carga del SLO (k6)** falló (p95 por encima de 500 ms).
2. El paso **Reversión automática** (`if: failure() && steps.desplegar.outcome != 'skipped'`) ejecutó `scripts/rollback.sh`, que volvió a la imagen anterior y repitió la prueba de humo.
3. El pipeline quedó en **rojo** de todas formas: la versión nueva no pasó la verificación, aunque el servicio nunca se quedó sin versión sana.
4. Se comprobó con `/actuator/info` que quedó desplegada la versión anterior y se revirtió el commit con un Pull Request (botón *Revert* de GitHub, aprobado por la segunda cuenta). El CD volvió a desplegar `main` en verde.

La reversión automática se omite a propósito si el fallo ocurre **antes** de desplegar (por ejemplo, una firma inválida): no hay nada nuevo que revertir.

![Captura 38 – CD con el SLO en rojo y la reversión corriendo](images/38.png)
![Captura 40 – Log del paso Reversión automática: vuelve a 1.1.0, humo en verde y versión desplegada en /actuator/info](images/40.png)

## Resumen

| Situación | Qué pasa | Evidencia |
|---|---|---|
| Falla el despliegue, el humo o el SLO | Reversión automática a la versión anterior | Capturas 38 y 40 |
| Se detecta un problema después | *Run workflow* con el tag anterior; verifica firma y humo | Captura 22 |
| Sin GitHub (en la máquina) | `scripts/rollback.sh [imagen:tag]` | Captura 07 |
