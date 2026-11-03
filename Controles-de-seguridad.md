# Controles de seguridad

El pipeline tiene **cuatro controles de análisis** que funcionan como *quality gates*, más la verificación de la firma de la imagen antes de desplegar. Los scripts de `scripts/` son los mismos en mi máquina y en el pipeline: si `scripts/sca.sh` falla en local, también falla en GitHub.

| Control | Qué analiza | Herramienta | Script / job | Umbral que detiene el pipeline |
|---|---|---|---|---|
| **SAST** | El código fuente propio, sin ejecutarlo | CodeQL | `umbral-sast.sh` / `sast` | Hallazgo con severidad ≥ 7.0 sin tratar |
| **SCA** | Las librerías de terceros y sus versiones | Trivy `fs` + Dependabot | `sca.sh` / `sca` | HIGH o CRITICAL con corrección disponible |
| **Secretos** | El código y **todo el historial** de Git | Gitleaks | `secretos.sh` / `secretos` | Un solo secreto en cualquier commit |
| **Imagen** | El sistema operativo y las librerías dentro de la imagen | Trivy `image` | `escaneo-imagen.sh` / `imagen` y `publicar` | CRITICAL con corrección disponible |

## Los cuatro controles en local

Antes de subir nada a GitHub se ejecutaron los scripts en mi máquina:

| Control | Resultado |
|---|---|
| SCA (`scripts/sca.sh`) | `pom.xml`: 0 vulnerabilidades |
| Imagen (`scripts/escaneo-imagen.sh reservas:local`) | Ubuntu 24.04: 0; `app/app.jar`: 0 |
| Secretos (`scripts/secretos.sh`) | 8 commits escaneados, `no leaks found` |
| SBOM (`scripts/sbom.sh`) | 223 componentes (85 librerías Java, 136 paquetes del sistema operativo) |

El SAST (CodeQL) solo corre en GitHub, en el job `sast`.

![Captura 05 – SCA sin vulnerabilidades](images/05.png)
![Captura 06 – Escaneo de imagen, secretos y SBOM](images/06.png)

## Pull Requests bloqueados

Cada ejercicio se hizo en una rama aparte, con un Pull Request que el pipeline bloqueó y que se **cerró sin fusionar**. Nada de esto llegó a `main`.

### Ejercicio 1: dependencia vulnerable (SCA e imagen)

Se agregó `org.apache.commons:commons-text:1.9` al `pom.xml`. Esa versión tiene **CVE-2022-42889** (CRITICAL, ejecución remota de código por interpolación de variables) y está corregida en la 1.10.0.

- En local, `scripts/sca.sh` falla con `Total: 1 (HIGH: 0, CRITICAL: 1)`.
- En el PR fallan **SCA (dependencias con Trivy)** e **Imagen Docker y escaneo (Trivy)**. La imagen falla por la misma razón: el `.jar` con la librería vulnerable quedó empaquetado dentro de ella.

![Captura 25 – sca.sh falla en local](images/25.png)
![Captura 26 – PR con los checks en rojo](images/26.png)
![Captura 27 – Log del job SCA con el CVE](images/27.png)

### Ejercicio 2: una llave en un archivo de configuración (secretos)

Se agregó una llave inventada (`notificaciones.api-key=<32 caracteres aleatorios>`) a `application.properties` y se hizo commit. Gitleaks la detecta como `generic-api-key` y falla el job **Secretos (Gitleaks)**. Después se borró la línea en **otro commit** y el control **siguió fallando**: el secreto ya estaba en el historial.

![Captura 28 – secretos.sh falla en local](images/28.png)
![Captura 29 – PR con el check Secretos en rojo](images/29.png)
![Captura 30 – Log de Gitleaks](images/30.png)
![Captura 31 – Sigue fallando después de borrar la línea](images/31.png)

Con una llave real, borrar la línea no basta: hay que **rotarla** (invalidarla y generar una nueva) y, si hace falta, reescribir el historial.

### Ejercicio 3: regla de arquitectura

Documentado en [Arquitectura verificada](Arquitectura-verificada) (capturas 32 a 35).

### Ejercicio 4: hallazgo de SAST sin tratar

Se borró de `.github/codeql/excepciones-sast.txt` la línea del hallazgo **H-01** (`java/spring-disabled-csrf-protection`, severidad 8.8, protección CSRF desactivada en `SeguridadConfig.java`). Sin la excepción, el gate de SAST lo cuenta como `[PENDIENTE]` y falla:

```text
==> Hallazgos de SAST con severidad >= 7.0
  [PENDIENTE] 8.8 java/spring-disabled-csrf-protection ... SeguridadConfig.java:47
==> 1 hallazgo(s) altos o críticos, 1 sin tratar
QUALITY GATE DE SAST FALLIDO
```

Los otros cuatro checks quedaron en verde porque el cambio no tocó código: cada gate detecta solo lo suyo.

![Captura 36 – PR con SAST en rojo](images/36.png)
![Captura 37 – Log con [PENDIENTE]](images/37.png)

**Por qué H-01 está tratado.** La API es *stateless* (sin sesiones ni cookies) y solo acepta `application/json`, así que un formulario de otro sitio no puede enviar peticiones válidas; CORS no está habilitado. Está registrado como **riesgo aceptado** en `docs/seguridad.md` con su justificación, y la forma de corregirlo de verdad (tokens Bearer con OAuth 2.0 / OIDC). Una excepción solo es válida si tiene ese registro: quitar el registro o la excepción sin corregir el código deja el pipeline en rojo, y `AGENTS.md` prohíbe a un agente agregar excepciones, porque decidirlo le corresponde a una persona.

## Registro de hallazgos y excepciones

Todo hallazgo se registra en `docs/seguridad.md` como corregido, falso positivo o riesgo aceptado. Ningún umbral se relajó en este trabajo, y no se agregaron entradas a `.trivyignore`, `.gitleaksignore` ni `excepciones-sast.txt`.

| ID | Control | Hallazgo | Decisión |
|---|---|---|---|
| H-01 | SAST | CSRF desactivado (8.8) | Riesgo aceptado (API sin estado, solo JSON) |
| H-02 | SLO | BCrypt de costo 10 incumple el SLO | Riesgo aceptado (costo 4; los hashes solo existen en memoria) |
| H-03 | SCA | Tomcat 11.0.24: 3 CRITICAL | Corregido: `tomcat.version` = 11.0.26 |
| H-04 | SCA | Jackson 3.1.5: 5 HIGH | Corregido: `jackson-bom.version` = 3.1.7 |
| H-05 | Imagen | MEDIUM/LOW en Ubuntu 24.04 sin corrección | Riesgo aceptado (bajo el umbral) |

## Dependabot

Están activos **Dependabot alerts** y **Dependabot security updates**, y las actualizaciones de versión semanales (Maven, Docker, Docker Compose y GitHub Actions) están configuradas en `.github/dependabot.yml`.

![Captura 10 – Dependabot activado](images/10.png)
