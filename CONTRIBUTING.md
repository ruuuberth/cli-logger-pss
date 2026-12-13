# Contributing

## Scope del proyecto

Este repositorio prioriza la app nativa de replay logger en `src/pss_logger/`.

## Branch strategy

- Base de desarrollo: `develop`
- Base de release: `main`
- PRs nativos: hacia `develop`
- Branch protection: `develop` tiene required checks (`Pytest (Linux)` + `Gitleaks Scan`, `strict: true`); `main` no está protegido. En ambos casos el push directo **no** está bloqueado, así que la prohibición de pushear a `develop`/`main` sigue siendo regla operativa obligatoria.
- Si un PR a `develop` pide "Update branch": `git fetch origin && git merge origin/develop && git push` en la rama feature (issue #57).

## Branch naming

- `feat/<topic>`
- `fix/<topic>`
- `refactor/<topic>`
- `docs/<topic>`
- `chore/<topic>`

## Expected flow

1. `git checkout develop && git pull --ff-only`
2. Crear rama
3. Implementar cambio + pruebas locales
4. Actualizar docs si cambia comportamiento
5. Abrir PR con alcance único

## CI/CD contract

- PR hacia `develop`:
  - ejecuta `Native Tests` (pytest, Linux) como validación funcional.
- PR hacia `main`:
  - ejecuta `Native Build` (Linux + Windows) como control de calidad.
- PR/push hacia `develop` o `main`:
  - ejecuta el secret scan (gitleaks).
- Push a `develop`:
  - no dispara pre-release (workflow deshabilitado).
- Push de tag `v*`:
  - ejecuta `Native Release` y publica release estable.

## Stable release process

1. Asegurar que `develop` esté validado y fusionado en `main` por PR.
2. Crear tag sobre `main`:
   - `git tag vMAJOR.MINOR.PATCH`
   - `git push origin vMAJOR.MINOR.PATCH`
3. Verificar assets y checksums en GitHub Releases.

## Gobernanza

El repo es **público**. `develop` ya tiene branch protection nativa (required
checks `Pytest (Linux)` + `Gitleaks Scan`, `strict: true`); `main` sigue sin
proteger y ninguna rama bloquea el push directo.

Mientras eso no cambie, aplica el protocolo temporal para lo que GitHub no aplica:

- Documento oficial: `docs/TEMP_GOVERNANCE_PROTOCOL.md`
- Regla clave: todo cambio entra por PR.
- Excepción hotfix: solo por PR abreviado con CI verde y motivo documentado.

## PR checklist

- Cambios acotados a un objetivo
- Sin artefactos generados
- Notas de validación incluidas
- Si toca captura/normalización: incluir pruebas o evidencia de verificación

## Seguridad

- No commitear archivos `.env` reales.
- Solo se aceptan `.env.example`.
