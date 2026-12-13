# Protocolo Temporal de Gobernanza

> **Estado (2026-12-11): parcialmente sustituido por branch protection nativa.**
>
> Este documento ya no describe el estado real del repo completo. GitHub protege
> `develop` (required checks + strict) y el repositorio es público. Las reglas de
> abajo siguen vigentes **solo** para lo que GitHub no aplica:
>
> - Prohibición de push directo (ninguna rama lo bloquea realmente).
> - Aprobación manual de PRs (no hay `required_pull_request_reviews`).
> - `main`, que sigue **sin proteger**: sin required checks, sin require PR.
>
> Lo que ya quedó cubierto por GitHub y por tanto no debe leerse como "regla de proceso":
>
> - Required status checks en `develop` (`Pytest (Linux)` + `Gitleaks Scan`, `strict: true`).
>
> Estado verificado con `gh api`:
>
> | Rama | Required checks | Strict | Reviews | enforce_admins |
> |---|---|---|---|---|
> | `develop` | `Pytest (Linux)`, `Gitleaks Scan` | sí | ninguna | `false` |
> | `main` | ninguna | — | ninguna | `false` |
>
> Visibilidad: **pública**.

Objetivo: simular branch protection por proceso para evitar pushes directos a `develop` y `main`, mantener CI verde y releases confiables.

## Reglas obligatorias

1. `develop` es integración de desarrollo.
2. `main` es producción estable.
3. No se permite push directo a `develop` ni `main`.
4. Todo cambio entra por PR.

## Flujo estándar

1. `git checkout develop && git pull --ff-only`
2. Crear rama: `feat/...`, `fix/...`, `refactor/...`, `docs/...`, `chore/...`
3. Implementar y validar localmente.
4. Abrir PR a `develop`.
5. Si GitHub muestra "This branch is out-of-date with the base branch", ver
   "Rama desactualizada (`strict: true`)" más abajo.
6. Merge solo con checklist completo y CI verde.

## Rama desactualizada (`strict: true`)

`develop` tiene `strict: true` en sus required status checks: el head del PR debe
contener el último commit de `develop`. Por eso, en cuanto `develop` avanza,
cualquier PR abierto muestra el aviso "Update branch".

**No es un fallo del PR ni de CI.** En la rama feature:

```bash
git fetch origin
git merge origin/develop     # merge, no rebase: preserva el historial compartido
git push
```

Esto hay que repetirlo cada vez que `develop` avanza antes de mergear. Los
conflictos se resuelven igual que en cualquier merge; si el conflicto es
irresoluble, cerrar el PR, re-crear la rama desde `develop` actual y re-abrir.

## Regla de PR (no negociable)

Un PR se puede mergear solo si cumple:

- PR a `develop`: `Native Tests` (pytest) en verde, además del secret scan (gitleaks).
- PR a `main`: `Native Build` Linux y Windows en verde (además del secret scan).
- Plantilla de PR completa.
- Al menos una aprobación manual.
- Sin conflictos y sin commits WIP.

## Protocolo de release

### Pre-release (canal de pruebas)

- Trigger: push a `develop`.
- Estado actual: **deshabilitado** (`prerelease-develop.yml.disabled`).
- Assets que publicaría al reactivarse:
  - `pss-logger-native-linux-portable.zip`
  - `pss-logger-native-windows-portable.zip`
  - `SHA256SUMS.txt`
  - `SHA256SUMS.txt.asc` (solo si hay firma)

### Release estable

1. PR `develop -> main` (sin excepciones).
2. CI de ese PR en verde.
3. Merge a `main`.
4. Crear tag sobre `main`:
   - `git tag vMAJOR.MINOR.PATCH`
   - `git push origin vMAJOR.MINOR.PATCH`
5. Validar workflow `Native Release` y assets/checksum.

## Controles manuales

### Diario (2 min)

- Revisar `git log` en `develop` y `main` para confirmar que no hubo push directo.
- Revisar Actions recientes por fallos de release/pre-release.

### Semanal (10 min)

- Verificar uso de PR template e issue forms.
- Revisar últimos releases/pre-releases y checksum.
- Auditar que tags `v*` correspondan a commits de `main`.

## Escalación y excepciones

- Hotfix urgente:
  - permitido solo con PR abreviado + CI verde.
  - documentar motivo de urgencia en el PR.
- Si alguien hace push directo:
  - revertir por PR correctivo.
  - registrar incidente en issue interno.
  - restablecer regla estricta inmediatamente.

## Checklist operativo

### Antes de merge a `develop`

- [ ] PR abierto desde rama feature/fix/refactor/docs/chore
- [ ] `Native Tests` (pytest) en verde
- [ ] Secret scan (gitleaks) verde
- [ ] aprobación manual
- [ ] documentación actualizada si aplica

### Antes de tag estable

- [ ] `develop -> main` mergeado por PR
- [ ] CI en verde en PR a `main`
- [ ] tag `v*` creado sobre `main`
- [ ] release con binarios + `SHA256SUMS.txt` validado

## Protocolo post-history-rewrite

Si se reescribe historial por saneamiento de secretos:

- Recomendado: re-clone completo del repositorio.
- Alternativa:
  - `git fetch --all --prune`
  - `git checkout develop && git reset --hard origin/develop`
  - `git checkout main && git reset --hard origin/main`
- No hacer push desde clones antiguos hasta resincronizar.

## Criterio de salida

Cumplido de forma parcial. Lo que GitHub ya aplica y lo que falta:

| Requisito | `develop` | `main` |
|---|---|---|
| Require pull request before merge | **no** | **no** |
| Required status checks | **sí** (`Pytest (Linux)`, `Gitleaks Scan`, strict) | **no** |
| Block direct push | **no** | **no** |
| Dismiss stale approvals | **no** (no hay reviews requeridos) | **no** |

Pendiente para retirar este protocolo por completo:

1. Proteger `main` con los mismos required checks que `develop` (issue #57).
2. Activar "require PR before merge" (o equivalente) en `develop` y `main`.
3. Activar "block direct push" / restringir quién puede pushear a `develop` y `main`.
4. Decidir si `enforce_admins` pasa a `true`; hoy el owner puede puentear los checks.

Hasta que 1–4 estén activos, las reglas de abajo siguen siendo vinculantes por proceso.
