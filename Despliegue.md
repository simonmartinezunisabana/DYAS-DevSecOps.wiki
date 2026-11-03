# Despliegue

Cada versión que pasa el pipeline en `main` o en un tag `vX.Y.Z` se publica como imagen inmutable en GitHub Container Registry y se despliega automáticamente en mi máquina con Docker Compose (despliegue continuo). El despliegue no se da por bueno hasta que pasan la prueba de humo y el SLO.

## Imagen en GHCR

La imagen es `ghcr.io/simonmartinezunisabana/dyas-devsecops` y cada publicación lleva **dos etiquetas**: la versión (`1.0.0`, `1.1.0`) y `sha-<commit>`. Se despliega siempre `sha-<commit>` **por digest** (`...@sha256:...`), nunca `latest`, porque `latest` cambia con cada publicación y no permite saber qué versión corre ni volver a una anterior.

![Captura 09 – Imagen 1.0.0 y sha-... en GHCR](images/09.png)
![Captura 21 – Imagen 1.1.0 y sha-... en GHCR](images/21.png)

**Incidente en la primera publicación.** El job *Publicar la imagen en GHCR* falló con `error from registry: denied` justo después de subir las capas. El workflow estaba bien: el login usa `GITHUB_TOKEN` y el job declara `packages: write`. Revisé la página del paquete `dyas-devsecops` en mi cuenta (aparecía con mi usuario como administrador), **sin cambiar ningún ajuste**, y al volver a ejecutar el job con *Re-run failed jobs* la publicación pasó. No confirmé la causa exacta; lo más probable es que fuera la creación del paquete: el primer `push` lo crea y le asigna sus permisos al terminar, y el rechazo llegó en ese momento. Lo que deja es el orden para diagnosticar un `denied`: primero los permisos del job y el login, después el paquete, y solo al final el código del workflow.

## Runner autohospedado

El runner está registrado en la máquina del equipo (Ubuntu en **WSL2**, con la integración de Docker Desktop), con la etiqueta `dyas`, y corre como servicio de `systemd`. Solo hace conexiones **salientes** hacia GitHub: no hay que abrir puertos de la máquina a Internet. Aparece como *Idle* y espera trabajos.

Protecciones del runner (amenaza A7 de `docs/seguridad.md`):

- Los Pull Requests corren en los runners de GitHub (`ubuntu-latest`); solo `desplegar` y `revertir` usan `self-hosted`, y `cd.yml` no se dispara con `pull_request`.
- En *Settings → Actions → General* se exige **aprobación para todos los colaboradores externos** antes de correr workflows de forks.
- El environment `produccion` solo acepta `main` y los tags `v*`.

![Captura 12 – Runner en Idle con la etiqueta dyas](images/12.png)
![Captura 13 – Aprobación para contribuidores externos](images/13.png)

## Environment `produccion` y secretos

Los valores de producción no están en el código ni en el repositorio: viven en el environment `produccion` de GitHub, con valores nuevos y distintos de los de `.env.example`. GitHub no permite volver a leer un secreto y en los logs aparece como `***`.

| Nombre | Tipo | Uso |
|---|---|---|
| `POSTGRES_PASSWORD`, `GESTOR_CLAVE`, `CONSULTA_CLAVE` | Secret | Claves de PostgreSQL y de los dos usuarios de la API |
| `POSTGRES_DB`, `POSTGRES_USER`, `GESTOR_USUARIO`, `CONSULTA_USUARIO` | Variable | Valores no sensibles |
| `APP_URL` | Variable | URL del sistema desplegado (`http://localhost:8090`, porque el runner y la app están en la misma máquina) |
| `DESPLIEGUE` | Variable del **repositorio** | `activo` habilita los jobs del runner |

No se activaron *Required reviewers*: por eso el despliegue es **continuo** (ver la [reflexión final](Reflexion-final) para el cambio a entrega continua).

![Captura 14 – Environment produccion (sin valores)](images/14.png)
![Captura 15 – Variable DESPLIEGUE = activo](images/15.png)

## Primer despliegue desde un Pull Request aprobado

El PR `release/1.1.0` (sube la versión del `pom.xml` a `1.1.0` y agrega `CHANGELOG.md`) pasó los cinco checks, lo **aprobó una segunda cuenta** y se fusionó. En **Actions → CD** corrieron los siete jobs en verde, incluido *Desplegar y verificar* en el runner `dyas`: verificación de firma, despliegue por digest, prueba de humo y prueba de carga del SLO. `/actuator/info` confirma la versión desplegada.

![Captura 17 – CD con todos los jobs en verde](images/17.png)
![Captura 18 – Pasos de humo y SLO](images/18.png)
![Captura 18b – Umbrales del SLO en verde (p95 = 15,75 ms)](images/18b.png)

## Versión publicada con un tag

Se creó y subió el tag `v1.1.0` sobre el commit de fusión de `main`. El pipeline publicó la imagen con las etiquetas `1.1.0` y `sha-<commit>` y la desplegó. El detalle de los cambios está en `CHANGELOG.md`.

![Captura 20 – CD disparado por el tag v1.1.0](images/20.png)

## Un detalle de Docker Compose que casi rompe el primer despliegue

`docker-compose.yml` fija el proyecto como `reservas`, con el volumen `datos-postgres` y los puertos 8090 y 5433. Como el runner en WSL2 usa el mismo Docker Desktop que el stack de pruebas locales, hubo que ejecutar `docker compose down -v` antes: de lo contrario habría chocado con los puertos y PostgreSQL habría rechazado la clave nueva de los secretos, porque el volumen conservaba la del `.env` local.
