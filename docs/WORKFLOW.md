# Workflow

## Ramas

- Desarrollo nativo: `develop`
- Release: `main`

## Flujo diario (native)

1. `git checkout develop`
2. `git pull --ff-only`
3. `git checkout -b feat/<topic>`
4. Implementar + probar (`pytest -q`)
5. `git push -u origin <branch>`
6. Abrir PR a `develop`

## Regla operativa

- Prohibido push directo a `develop` y `main`.
  - `develop`: los required checks (`Pytest (Linux)`, `Gitleaks Scan`, strict) bloquean el merge de un PR desactualizado, pero **no** bloquean el push directo.
  - `main`: sin protección ninguna; la regla es solo por proceso.
- Merge solo por PR con CI verde.
- Si GitHub muestra "This branch is out-of-date with the base branch", hacer
  `git fetch origin && git merge origin/develop && git push` en la rama feature.
  Es el check `strict: true` funcionando, no un fallo (issue #57).
- Para detalle operativo completo ver: `docs/TEMP_GOVERNANCE_PROTOCOL.md`.

## Flujo de release (estable)

1. PR de promoción: `develop -> main`.
2. CI verde en ese PR.
3. Merge a `main`.
4. Crear tag `vMAJOR.MINOR.PATCH`.
5. Push del tag para disparar `Native Release`.

## Tipos de rama

- `feat/<topic>`
- `fix/<topic>`
- `refactor/<topic>`
- `docs/<topic>`
- `chore/<topic>`
