# Taller de DevSecOps y Despliegue Continuo con GitHub Actions

**Curso:** Arquitectura y Diseño de Software, Semestre 5 — Universidad de La Sabana

## Integrantes

| Nombre | Correo institucional |
|---|---|
| Simón Martínez | simonmaga@unisabana.edu.co |

## Propósito del taller

Construir, sobre un servicio de reservas de salas de estudio (Java 21, Spring Boot 4.1, PostgreSQL, arquitectura hexagonal), un pipeline de **entrega continua y segura** con GitHub Actions. Un cambio solo llega a producción si:

1. compila, pasa las pruebas unitarias y de integración y cumple la cobertura del dominio (≥ 80 %);
2. respeta las reglas de la arquitectura (ArchUnit);
3. pasa los cuatro controles de seguridad: SAST (CodeQL), SCA (Trivy), secretos (Gitleaks) y escaneo de la imagen (Trivy);
4. fue construido y firmado por el propio pipeline (Sigstore cosign) y se publica como imagen versionada en GHCR;
5. se despliega en el runner autohospedado y pasa la prueba de humo y el SLO (p95 < 500 ms, errores < 1 %), o vuelve solo a la versión anterior.

## Enlaces

- Repositorio: <https://github.com/simonmartinezunisabana/DYAS-DevSecOps>
- Historial de ejecuciones: pestaña **Actions** del repositorio (CI, CD y Métricas DORA).
- Imagen: `ghcr.io/simonmartinezunisabana/dyas-devsecops` (etiquetas `1.0.0`, `1.1.0` y `sha-<commit>`).

![Estado de CD](https://github.com/simonmartinezunisabana/DYAS-DevSecOps/actions/workflows/cd.yml/badge.svg)

## Contenido del Wiki

| Página | Qué contiene | Criterio de la rúbrica |
|---|---|---|
| [El pipeline](El-pipeline) | Cada job de `ci.yml` y `cd.yml` y cada umbral, explicados | Pipeline de CI, Documentación |
| [Arquitectura verificada](Arquitectura-verificada) | Reglas de ArchUnit, SLO con k6, ejecución en verde y en rojo | Arquitectura verificada |
| [Controles de seguridad](Controles-de-seguridad) | Los cuatro gates, los PR bloqueados (ejercicios 1 a 4) y Dependabot | Controles de seguridad |
| [Despliegue](Despliegue) | Runner, environment `produccion`, GHCR, tag `v1.1.0` y despliegue en verde | Despliegue continuo |
| [Reversión](Reversion) | Reversión local, manual y automática | Reversión |
| [Cadena de suministro y DORA](Cadena-de-suministro-y-DORA) | Firma, SBOM y métricas DORA (opcional) | Evidencia extra |
| [Reflexión final](Reflexion-final) | Respuestas a las seis preguntas y aprendizajes | Reflexión técnica |

## Cómo reproducir el sistema

```sh
git clone https://github.com/simonmartinezunisabana/DYAS-DevSecOps.git
cd DYAS-DevSecOps
cp .env.example .env
mvn -B verify
docker compose up -d --build
scripts/smoke-test.sh local
```

Evidencia local (capturas 01 a 07):

