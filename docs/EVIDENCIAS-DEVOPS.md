# Evidencias DevOps (2026-12-03)

Rama `devops-evidencias`. Estado: probado = corrido en local en esta sesion; el resultado del CI en GitHub se anota en el PR.

| Habilidad | Archivo o commit que la prueba | Comando para verificarla | Fecha | Estado |
|---|---|---|---|---|
| Pruebas automaticas (34) | `tests/`, `.github/workflows/tests.yml` | `pip install -e '.[dev]' && pytest -q` (resultado local: 34 passed) | 2026-12-03 | probado |
| Imagen Docker reproducible | `Dockerfile` | `docker build -t subtitula .` (build OK) y arranque con `-e GEMINI_API_KEY=<valor falso>`: `GET /` responde 200 | 2026-12-03 | probado |
| Escaneo de imagen con Trivy en CI | `.github/workflows/docker-scan.yml` (trivy-action fijada a `v0.36.0`) | `docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:latest image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 subtitula:ev2` | 2026-12-03 | probado en local; CI: ver PR |
| Hallazgo real y correccion | `Dockerfile` (`apt-get upgrade -y`) | Antes: 1 HIGH, libzstd1 CVE-2026-124851 (corregido en `1.5.7+dfsg-1+deb13u1`). Despues del cambio: Trivy exit 0 | 2026-12-03 | probado |
| Subida SARIF a code scanning | `docker-scan.yml` (`github/codeql-action/upload-sarif@v3`, `security-events: write`) | `gh run list --workflow docker-scan.yml` y pestana Security > Code scanning | 2026-12-03 | escrito, resultado en CI (ver PR) |
| Validacion de workflows | `.github/workflows/*.yml` | `docker run --rm -v $PWD:/repo -w /repo rhysd/actionlint:latest` (exit 0) | 2026-12-03 | probado |
| Badge de estado | `README.md`, `README.en.md` | abrir el README en GitHub | 2026-12-03 | escrito |

## Notas
- Politica del escaneo: falla por HIGH/CRITICAL con parche disponible (`ignore-unfixed: true`). Lo que no tiene parche no se puede corregir actualizando; igual queda visible en el SARIF completo de code scanning. No hay supresiones (`.trivyignore`).
- El escaneo de la imagen vieja (antes de `apt-get upgrade`) se hizo con `aquasec/trivy:latest` 0.77.0.
