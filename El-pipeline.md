# El pipeline

El pipeline son tres workflows de GitHub Actions: `ci.yml` (verificar), `cd.yml` (publicar, desplegar y revertir) y `dora.yml` (medir). Cada etapa es un *quality gate*: si falla, el job queda en rojo, el Pull Request no se puede fusionar y, en `main`, no se publica ni se despliega nada.

```mermaid
flowchart LR
    pr["Push a una rama<br/>o Pull Request"] --> ci
    main["Push a main<br/>o tag vX.Y.Z"] --> ci
    subgraph ci["ci.yml"]
        direction TB
        build["build-pruebas"]
        sast["sast (CodeQL)"]
        sca["sca (Trivy fs)"]
        sec["secretos (Gitleaks)"]
        img["imagen (Trivy image)"]
        build --> img
    end
    ci -->|"solo main o tag"| pub["publicar en GHCR<br/>SBOM + firma"]
    pub --> dep["desplegar en el runner<br/>verificar firma + humo + SLO"]
    dep -->|"si falla"| rb["reversión automática"]
```

## Cuándo corre cada workflow

- **`ci.yml`** corre en cada push a una rama distinta de `main` y en cada Pull Request hacia `main`. En `main` no corre por su cuenta: lo llama `cd.yml` como primera etapa (`workflow_call`), para no ejecutarlo dos veces por cada cambio.
- **`cd.yml`** corre en cada push a `main`, en cada tag `vX.Y.Z` y a mano (*Run workflow*) para la reversión manual. Nunca se dispara con `pull_request`.
- **`dora.yml`** corre cada lunes o a mano y solo lee el historial de `cd.yml`.

Todos usan por defecto el permiso `contents: read`. Solo el job `publicar` recibe `packages: write` e `id-token: write`.

## `ci.yml`: los cinco jobs

Los cinco son los *checks* obligatorios del ruleset de `main`.

| Job | Qué hace, en pocas palabras | Se detiene cuando... |
|---|---|---|
| **Build, pruebas, cobertura y arquitectura** | Compila con Maven, ejecuta las cuatro reglas de ArchUnit y después `mvn verify`: pruebas unitarias, pruebas de integración con un PostgreSQL real en Testcontainers y el reporte de JaCoCo. Publica los reportes como artefacto (`reportes-pruebas`). | No compila, falla una prueba, se viola una regla de arquitectura o la cobertura de líneas del paquete `dominio` baja de **80 %**. |
| **SAST (CodeQL)** | Analiza el código Java propio sin ejecutarlo y busca patrones inseguros (por ejemplo, SQL armado con texto del usuario). CodeQL solo reporta, así que el script `umbral-sast.sh` lee el reporte y aplica el umbral. | Hay un hallazgo con severidad de seguridad **≥ 7.0** que no esté tratado y registrado en `docs/seguridad.md`. |
| **SCA (dependencias con Trivy)** | Revisa las librerías de terceros del `pom.xml` y sus versiones contra la base de CVE. | Hay una dependencia con una vulnerabilidad **HIGH o CRITICAL con corrección** disponible. |
| **Secretos (Gitleaks)** | Descarga **todo el historial** (`fetch-depth: 0`) y busca llaves, tokens y claves en cada commit, no solo en los archivos actuales. | Aparece **un** secreto en cualquier commit. |
| **Imagen Docker y escaneo (Trivy)** | Valida el `docker-compose.yml`, construye la imagen, escanea el sistema operativo y las librerías que quedaron dentro y genera el SBOM (CycloneDX). Depende del job de build. | Hay una vulnerabilidad **CRITICAL con corrección** disponible. |

## `cd.yml`: publicar, desplegar y revertir

| Job | Qué hace | Se detiene cuando... |
|---|---|---|
| **CI** | Llama a `ci.yml` completo. Si alguno de sus cinco jobs falla, no se ejecuta nada más. | Falla cualquier job de CI. |
| **Publicar la imagen en GHCR** | Construye la imagen, la escanea otra vez, genera el SBOM, la publica en `ghcr.io/<usuario>/<repo>` con la etiqueta de versión y `sha-<commit>`, **firma el digest** con cosign (firma sin llaves, con la identidad del workflow) y le adjunta el SBOM firmado. Es el único job que puede escribir en el registro. | Falla el escaneo o el login/push al registro. |
| **Desplegar y verificar** | Corre en el runner autohospedado (`dyas`), dentro del environment `produccion`. Pasos: verificar la firma de la imagen, desplegar por digest con Docker Compose, prueba de humo, prueba de carga del SLO con k6, subir el reporte (`reporte-slo`) y, si algo falló, **reversión automática**. | La firma no es válida, el contenedor no queda sano en 180 s, falla la prueba de humo, o el **p95 ≥ 500 ms** o los **errores ≥ 1 %** en el SLO. |
| **Reversión manual** | Se lanza con *Run workflow* escribiendo un tag. Valida el tag con una expresión regular, verifica la firma de esa imagen, la despliega y ejecuta la prueba de humo. | Tag con caracteres no permitidos, firma inválida o prueba de humo fallida. |

Los jobs `Desplegar y verificar` y `Reversión manual` solo corren si la variable del repositorio `DESPLIEGUE` vale `activo`.

## Resumen de umbrales

| Etapa | Detiene el pipeline cuando... |
|---|---|
| Construcción | No compila. |
| Reglas de arquitectura | Se viola una de las 4 reglas de `ArquitecturaTest`. |
| Pruebas unitarias | Falla una prueba o la cobertura del dominio es menor que 80 % (el enunciado exige 70 %). |
| Pruebas de integración | Falla una prueba. |
| SAST | Hay un hallazgo con severidad ≥ 7.0 sin tratar. |
| SCA | Hay una vulnerabilidad HIGH o CRITICAL con corrección. |
| Secretos | Hay un secreto en cualquier commit. |
| Imagen | Hay una vulnerabilidad CRITICAL con corrección. |
| Firma | La imagen no la firmó `cd.yml` de este repositorio desde `main` o un tag. |
| Despliegue y verificación | El contenedor no queda sano, falla el humo, p95 ≥ 500 ms o errores ≥ 1 %. |

Los umbrales viven en el código del repositorio (`pom.xml`, `perf/slo.js`, `scripts/`) y no en la configuración de GitHub. Por eso el resultado es el mismo en mi máquina y en el pipeline: los mismos scripts corren en los dos lados.

## Protección de `main`

El ruleset `proteger-main` exige Pull Request, **una aprobación** (la da una segunda cuenta de GitHub) y los cinco checks de CI, y bloquea los *force push*. Nadie hace push directo a `main`: el pipeline es la única puerta.

![Captura 08 – Los cinco jobs de CI en verde](images/08.png)
![Captura 11 – Ruleset proteger-main: Pull Request y 1 aprobación](images/11.png)
![Captura 11b – Ruleset proteger-main: 5 checks obligatorios y force push bloqueado](images/11b.png)
![Captura 16 – PR con los cinco checks y la aprobación](images/16.png)
