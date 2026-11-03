# Reflexión final

## 1. ¿Qué diferencia hay entre un hallazgo de SAST, uno de SCA y uno del escaneo de la imagen?

Cada control mira un eslabón distinto, y por eso ninguno reemplaza a los otros.

| | Qué mira | Cuándo lo ve | Ejemplo en este proyecto |
|---|---|---|---|
| **SAST** (CodeQL) | El **código que escribimos**, sin ejecutarlo | Antes de compilar; no necesita la imagen | `java/spring-disabled-csrf-protection` (8.8) en `SeguridadConfig.java`: desactivamos CSRF en nuestra configuración de seguridad (H-01) |
| **SCA** (Trivy `fs`, Dependabot) | Las **librerías de terceros** que declara el `pom.xml` y sus versiones | Al leer el `pom.xml` y las dependencias transitivas | `commons-text 1.9` con CVE-2022-42889 (ejercicio 1); y `tomcat-embed-core 11.0.24` y Jackson 3.1.5, que trajo Spring Boot y hubo que fijar (H-03 y H-04) |
| **Imagen** (Trivy `image`) | **Lo que realmente quedó empaquetado**: el sistema operativo base y las librerías dentro del `.jar` | Después de construir la imagen | Paquetes MEDIUM y LOW de Ubuntu 24.04 en la imagen base `eclipse-temurin` (H-05), que no vienen de nuestro código ni de nuestro `pom.xml` |

La diferencia práctica es **quién puede corregirlo**: un hallazgo de SAST se arregla cambiando nuestro código; uno de SCA, actualizando una versión; uno de imagen a veces depende de que el proveedor de la imagen base publique una corrección. En el ejercicio 1 se vio el solapamiento y su límite: la misma librería vulnerable hizo fallar **SCA** (porque está en el `pom.xml`) y **la imagen** (porque terminó dentro del `.jar`), pero el paquete del sistema operativo solo lo ve el escaneo de la imagen.

## 2. ¿Por qué Gitleaks revisa todo el historial y no solo los archivos actuales?

Porque en Git **borrar una línea no borra el secreto**: queda en el commit donde se agregó, y cualquiera que clone el repositorio (o abra el commit en GitHub) lo ve. El ejercicio 2 lo demostró: después de agregar una llave inventada y borrarla en otro commit, `scripts/secretos.sh` **siguió fallando**. Si Gitleaks revisara solo el árbol de archivos actual, el control quedaría en verde con un secreto aún expuesto.

Por eso, con un secreto real la respuesta es **rotarlo** (invalidarlo y generar uno nuevo) y solo después, si hace falta, reescribir el historial. Y por eso el job usa `fetch-depth: 0`: sin el historial completo, Gitleaks no tendría qué revisar.

## 3. ¿Por qué el umbral de la imagen es menos estricto que el de las dependencias? ¿Lo endurecerían?

En **dependencias** el umbral es HIGH o CRITICAL con corrección; en la **imagen**, solo CRITICAL con corrección. La razón es el **control**: las versiones de las librerías las elegimos nosotros y actualizar el `pom.xml` es responsabilidad del equipo. En la imagen, gran parte de los hallazgos están en paquetes del sistema operativo de la imagen base, que la aplicación ni usa, y muchos **no tienen corrección publicada** (H-05). Con un umbral HIGH en la imagen, el pipeline se bloquearía por problemas que el equipo no puede resolver ese día, y a los equipos les termina pareciendo ruido y acaban ignorando o relajando el control.

**Sí lo endurecería en el proyecto**, pero con condiciones: (1) pasar a HIGH y CRITICAL con `--ignore-unfixed`, para bloquear solo lo que tiene corrección; (2) reducir la superficie con una imagen base mínima (solo JRE, sin herramientas de más), de modo que haya menos paquetes que vigilar; (3) fijar la imagen base por *digest* y dejar que Dependabot proponga las actualizaciones; y (4) registrar cada excepción en `docs/seguridad.md`, como exige el repositorio. Endurecer sin ese proceso solo mueve el problema de lugar.

## 4. ¿Qué riesgo introduce el runner autohospedado y cómo lo mitigamos?

El runner **ejecuta en mi máquina lo que diga el workflow**. Si alguien pudiera abrir un Pull Request que cambie `runs-on` a `self-hosted`, ejecutaría comandos en mi computador, con acceso a Docker, a mis archivos y a los secretos del environment. Es la amenaza A7 de `docs/seguridad.md`.

Mitigaciones aplicadas:

- Los Pull Requests corren en `ubuntu-latest`; el runner solo atiende `desplegar` y `revertir`, y `cd.yml` no se dispara con `pull_request`.
- El environment `produccion` solo acepta ejecuciones de `main` y de tags `v*`, y `main` exige Pull Request, una aprobación humana y los cinco checks.
- Se exige aprobación para todos los colaboradores externos antes de correr workflows de forks.
- Mínimo privilegio: `contents: read` por defecto, `packages: write` solo en `publicar`, y la aplicación corre sin root, sin capacidades y con sistema de archivos de solo lectura.
- Los secretos están en GitHub, no en el repositorio, y el runner solo hace conexiones salientes.

**Riesgo que queda y no está resuelto:** el runner está en WSL2 y usa el Docker Desktop de mi computador personal. Quien controle el socket de Docker tiene prácticamente acceso de administrador sobre esa máquina. En un proyecto real usaría una máquina o VM **dedicada** al despliegue, que no sea mi equipo de trabajo.

## 5. ¿Qué habría que cambiar para pasar de despliegue continuo a entrega continua?

En el **despliegue continuo** cada cambio que pasa el pipeline llega solo a producción; en la **entrega continua** queda listo para desplegarse, pero una persona decide cuándo. En este repositorio basta con activar **Required reviewers** en el environment `produccion`: el job *Desplegar y verificar* se pausaría esperando la aprobación de un revisor, mientras CI y la publicación (y la firma) seguirían automáticos. El resto del pipeline no cambia.

Se notaría en DORA: la frecuencia de despliegue y el tiempo de espera de los cambios empeoran (hay una espera humana), pero se gana un control de decisión de negocio (por ejemplo, no desplegar en la semana de parciales). También implica que `main` puede tener versiones publicadas que no están en producción.

## 6. ¿Qué ataque evita la verificación de la firma que no evita el escaneo de la imagen?

El **reemplazo de la imagen por una que no construyó el pipeline**. Imaginemos que alguien obtiene una credencial con permiso de escritura al registro y sube una imagen propia con una etiqueta que parece legítima (por ejemplo `sha-manual` o una etiqueta movida). Esa imagen puede estar **limpia de CVE**: Trivy la aprobaría, porque el escaneo solo responde "¿tiene vulnerabilidades conocidas?", no "¿quién la construyó?". La firma responde lo segundo: el despliegue verifica que el digest lo firmó `cd.yml` de **este** repositorio desde `main` o un tag, y como la firma sin llaves depende de la identidad del workflow, no de un secreto que se pueda robar, quien no ejecute ese workflow no puede producirla. El escaneo protege del **contenido conocido como malo**; la firma, de la **procedencia**. Esta verificación corrió en verde en cada despliegue y en cada reversión manual de este trabajo.

## Aprendizajes y relación con el Proyecto 3

**Lo que el taller deja claro:**

1. **El pipeline es la única puerta a `main`.** Las reglas solo valen si las verifica una máquina en cada cambio. Un `AGENTS.md` reduce los cambios que hay que rechazar, pero el pipeline es lo que garantiza que no entren.
2. **Los umbrales viven en el repositorio** (`pom.xml`, `perf/slo.js`, `scripts/`), así que el resultado es el mismo en mi máquina y en GitHub. Bajar un umbral sin dejar registro es desactivar el control.
3. **Cada control atrapa un tipo distinto de problema.** En el ejercicio 4 los otros cuatro checks quedaron en verde; en el 5 los cinco checks del PR quedaron en verde y el problema solo lo vio el SLO ya desplegado. Por eso se necesitan los dos momentos: antes de fusionar y después de desplegar.
4. **Un despliegue no termina cuando el contenedor arranca,** sino cuando pasan la prueba de humo y el SLO, y la reversión se **ensaya antes** de necesitarla.

**Problemas reales que aparecieron y cómo se resolvieron:**

- Docker Desktop quedó en solo lectura (`read-only file system`) y no pudo descargar Trivy ni Gitleaks; se arregló reiniciando Docker y WSL.
- La primera publicación en GHCR falló con `denied` por los ajustes del paquete y no por el workflow.
- El volumen de PostgreSQL del entorno local guardaba una clave distinta a la de los secretos de producción; hubo que borrar el volumen antes del primer despliegue.
- Un tag pegado con un espacio fue rechazado por la validación del workflow, que es justo para lo que está.

**Cómo se aplica al Proyecto 3.** El taller es la base de ese pipeline. Para el Proyecto 3 reutilizaré:

- `ci.yml` con un job por etapa, de modo que cada una detenga el pipeline y aparezca como check obligatorio del ruleset, y `scripts/` con los umbrales versionados;
- al menos dos reglas de **mi** ADR como pruebas automáticas (en lugar de las de ArchUnit del taller) y mi propio SLO como `thresholds` de k6;
- el modelo STRIDE de **mi** sistema, con inventario de datos y registro de hallazgos como en `docs/seguridad.md`;
- `cd.yml` con imagen versionada, firma, despliegue con prueba de humo adaptada al flujo principal de **mi** sistema, y reversión probada;
- un `AGENTS.md` con las reglas de mi ADR, y las métricas DORA para reportar el desempeño.

**Mi Proyecto 3 es AsisTec**, el sistema de soporte técnico en aulas: backend Node.js en arquitectura hexagonal (ADR-001), app Expo, SQLite y Socket.IO. Del taller cambia el ecosistema, no la idea: en lugar de Maven, JaCoCo y ArchUnit usaría Jest (el proyecto ya tiene `arquitectura.test.js` con la regla de dependencia), ESLint con reglas de seguridad y `npm audit` para SCA, CodeQL para SAST (también analiza JavaScript) y los scripts de k6 de `perf/` como puerta del SLO (p95 ≤ 500 ms al crear una solicitud); `JWT_SECRET` iría como secreto del environment.

El atributo que quiero proteger con una regla automática es la **mantenibilidad del hexágono** (el dominio no importa nada de afuera) y, junto con él, la **seguridad por rol** (lo que no le toca a una cuenta, la API lo rechaza con 403). Respecto al taller agregaría las 7 pruebas de Playwright como un job más del pipeline, una prueba de humo sobre el flujo principal (escanear el QR, crear la solicitud y que se asigne un técnico) y una decisión pendiente: el proceso único tiene un límite medido de ≈140 solicitudes por segundo, así que, antes de desplegar varias instancias, habría que pasar de SQLite a PostgreSQL.
