# Cadena de suministro y desempeño (opcional)

Esta página no suma puntos en la rúbrica; documenta las prácticas que van más allá del enunciado y que sirven para el Proyecto 3.

## Firma de la imagen (Sigstore cosign)

El job `publicar` firma el **digest** de la imagen (`sha256:...`, el identificador de su contenido) con un certificado de corta duración que Sigstore emite a partir de la identidad del workflow (el token OIDC de GitHub Actions). No hay llave privada que guardar ni que se pueda filtrar. Antes de desplegar, `scripts/verificar-firma.sh` comprueba que la firma la hizo `cd.yml` **de este repositorio**, desde `main` o desde un tag `vX.Y.Z`, y el despliegue se hace por digest.

Esa verificación corrió en verde en cada despliegue y en cada reversión manual (paso *Verificar la firma de la imagen*).

**Qué evita:** una imagen que **no construyó el pipeline** pero que parece legítima, por ejemplo subida a mano al registro con una credencial filtrada y con una etiqueta que imita a las buenas (amenaza A3). Trivy la aprobaría si no tiene CVE; la firma, no.

En un repositorio **privado** no se firma, porque Rekor (el registro de transparencia de Sigstore) es público y revelaría el nombre del repositorio. Este repositorio es público (H-08 en `docs/seguridad.md`).

## SBOM

Cada imagen se publica con su lista de materiales (CycloneDX), como artefacto y como atestación adjunta a la imagen. La de la imagen local tiene **223 componentes** (85 librerías Java y 136 paquetes del sistema operativo). Si mañana se publica una vulnerabilidad de Tomcat, se busca `tomcat-embed-core` en el SBOM de la imagen desplegada y se sabe en minutos si está afectada, sin reconstruir nada. En este proyecto, el `pom.xml` fija `tomcat.version` 11.0.26 (hallazgo H-03).

## Métricas DORA

`dora.yml` calcula las cuatro métricas del programa DORA a partir del historial de `cd.yml` (solo lee la API de GitHub):

| Métrica | Qué mide aquí |
|---|---|
| Frecuencia de despliegue | Ejecuciones exitosas de *Desplegar y verificar* por semana |
| Tiempo de espera de los cambios | Mediana entre el último commit de un push y el fin de su despliegue verificado |
| Tasa de fallos de los cambios | Despliegues fallidos (despliegue, humo o SLO) sobre el total |
| Tiempo de restauración | Mediana entre un despliegue fallido y el siguiente exitoso |

### Primera ejecución (después del primer despliegue y el tag)

Despliegues revisados: 2 (exitosos: 2, fallidos: 0).

| Métrica | Valor |
|---|---|
| Frecuencia de despliegue | 2 despliegues exitosos por semana |
| Tiempo de espera de los cambios (mediana) | 11 min |
| Tasa de fallos de los cambios | 0 % |
| Tiempo de restauración (mediana) | sin datos (aún no hubo fallos) |

![Captura 24 – DORA, primera ejecución](images/24.png)

### Segunda ejecución (después del ejercicio 5)

Despliegues revisados: 4 (exitosos: 3, fallidos: 1).

| Métrica | Valor |
|---|---|
| Frecuencia de despliegue | 3 despliegues exitosos por semana |
| Tiempo de espera de los cambios (mediana) | 6 min |
| Tasa de fallos de los cambios | 25 % |
| Tiempo de restauración (mediana) | 13 min |

![Captura 42 – DORA, segunda ejecución](images/42.png)

### Interpretación

- Con pocas ejecuciones, **un solo despliegue mueve mucho los valores**; se leen como tendencia, no como meta.
- La **tasa de fallos** pasó de 0 % a un valor mayor que 0 porque el ejercicio 5 produjo un despliegue fallido: aunque el fallo lo atrapó el SLO, cuenta como fallo del cambio.
- El **tiempo de restauración** aparece solo después de ese fallo: mide desde el despliegue fallido hasta el siguiente exitoso, que fue el del commit de reversión. La reversión automática dejó el servicio sano en segundos, pero la métrica cierra cuando se despliega el arreglo.
- El **tiempo de espera** incluye el pipeline completo (CI, publicación, firma, despliegue, humo y SLO) y la espera del runner. Subir el umbral de cobertura o agregar controles lo alarga; detectar en el pipeline un problema que antes llegaría a producción mejora la tasa de fallos y el tiempo de restauración.
