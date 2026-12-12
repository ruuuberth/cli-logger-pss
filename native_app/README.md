# PSS Logger Native

Paquete nativo de captura y normalización de replays de batalla.

## Quickstart

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e .
cp ../.env.example .env
pss-native
```

Alternativa:

```bash
python -m app.main
```

## Alcance funcional

La app captura tráfico desde `Flujo de la API` (excepto hosts en passthrough).  
La CLI y normalización están enfocadas en replay de batalla (`/BattleService/GetBattle3`).

Pipeline:
1. Captura con `mitmdump`.
2. Persistencia en `api_flow_events`.
3. Limpieza a `response_body_cleaned`.
4. Normalización a tablas replay.
5. Sync de catálogos de diseño (`ship_designs`, `room_designs`, `crew_designs`).
6. Consolidación H2H por pareja (`player_matchup_logs`, `player_matchup_stats`) y poda de replay obsoleto.

Arquitectura de la consola:
- `app/cli/cli_manager.py`: menú Rich de 9 comandos.
- `app/cli/concrete_commands.py`: implementación de cada comando (eventos, reportes, H2H, inspectores, captura, monitor, settings).
- `app/cli/cli_services.py`: wrappers de servicios para la CLI.
- `app/services/api_flow_runtime.py`: captura, backlog, flush y startup sync.
- `app/services/api_flow_list_service.py`: búsqueda, paginación, formateo de filas y cache de detalle.
- `app/services/process_resource_monitor.py`: lectura de CPU/RAM desde `/proc` (usada por el Monitor de Sistema).
- `app/daemon_manager.py`: daemon de captura en background (`pss-native --daemon`).

## Catalogos locales (inspectores)

Los inspectores CLI usan los catálogos locales del juego (`Data/Prod`) como fuente
principal para traducir nombres (naves, salas, tripulación y condiciones/acciones).
La ruta base se auto-detecta (`CatalogoResolver.default_base_dir()` →
`~/.config/unity3d/SavySoda/Pixel Starships/Data`); no hay UI de configuración.

Para acciones `SetItem` del inspector de salas, el proyecto mantiene un mapping
manual por sala en `app/resources/room_item_slot_mappings.json`. Ese archivo
resuelve placeholders de slot a nombres canonicos de item, y luego el nombre
visible sale de `ItemDesigns.txt` ignorando nivel.

El inspector de tripulación usa una capa equivalente, pero sin mapping manual:
- normaliza `CharacterActionsNormalized`
- normaliza `CharacterItemsNormalized`
- traduce IA con `ActionTypes.txt` y `ConditionTypes.txt`
- traduce equipamiento con `ItemDesigns.txt`

El inspector de tripulación muestra stats limpias (no el `character_attributes_json`
crudo).

## Rendimiento

La apertura de detalles de batalla usa cache en memoria para replays recientes
(`battle_detail_cache`), y el listado principal usa una query más ligera que evita
materializar filas ORM completas cuando no hace falta.

## Variables de entorno

- `API_FLOW_ENABLED`
- `MITMPROXY_BINARY`
- `MITMPROXY_LISTEN_HOST`
- `MITMPROXY_LISTEN_PORT`
- `MITMPROXY_MODE` — modo del listener de mitmproxy. `regular` (default): proxy explícito, sin cambios en el comando. `transparent`: añade `--mode transparent`, necesario para capturas en el mismo dispositivo redirigidas con iptables (issue #46). Contrato cerrado: cualquier otro valor falla al arrancar (#48).
- `API_FLOW_BODY_MAX_CHARS`
- `API_FLOW_RETENTION_DAYS`
- `API_FLOW_REPLAYS_PER_PAIR`
- `API_FLOW_MAX_DB_MB`
- `API_FLOW_IGNORE_HOSTS`
- `API_FLOW_CAPTURE_HOST_ALLOWLIST`
- `API_FLOW_CAPTURE_PATH_ALLOWLIST`

`.env` es opcional. Si no existe, la app usa defaults internos.

Defaults recomendados para rendimiento:
- `API_FLOW_CAPTURE_HOST_ALLOWLIST=["api.pixelstarships.com"]`
- `API_FLOW_CAPTURE_PATH_ALLOWLIST=["/BattleService/GetBattle3"]`
- `API_FLOW_IGNORE_HOSTS` debe incluir hosts Unity de auth/config/perf para evitar ruido TLS.

Formato requerido de listas en `.env`: JSON array, por ejemplo:
- `API_FLOW_IGNORE_HOSTS=["player-auth.services.api.unity.com","perf-events.cloud.unity3d.com"]`
- Una lista vacía se escribe `FIELD=[]`; un valor vacío (`FIELD=`) es inválido y falla al arrancar (issue #16).

## Reporting (CLI)

La aplicación puede generar reportes de batallas en `excel`, `csv` o `json` desde la línea de comandos.
Los reportes se escriben por defecto en `native_app/reports` (puedes cambiar esto con `--output-dir`).

Ejemplo no interactivo (genera `Reporte_Batallas_Test.xlsx` sin timestamp):

```bash
python -c "from app.cli.concrete_commands import GenerateBattleReportCommand; \ 
GenerateBattleReportCommand().execute(['--non-interactive','--format=excel','--output-dir=./native_app/reports','--filename=Reporte_Batallas_Test','--no-timestamp'])"
```

Ejemplo interactivo (menu):

```bash
python -m app.main
# luego seleccionar: 2 -> Generar Reportes
```

Variables de entorno útiles para reportes (ejemplos en `.env.example`):

- `REPORT_OUTPUT_DIR` : ruta por defecto para reportes
- `REPORT_DEFAULT_FORMAT` : `excel|csv|json`
- `REPORT_INCLUDE_TIMESTAMP` : `true|false`

## DB local

Con `.env.example`:
- URL: `sqlite:///./pss_logger.db`
- archivo: `native_app/pss_logger.db`

Sin `.env`, `configure_environment()` usa `~/.pss_logger/pss_logger.db` y el log
queda en el mismo directorio (`app/core/logging_setup.py`), salvo que
`APP_LOG_PATH` indique otra ruta.

## Migración de historico

```bash
python scripts/migrate_battle_replays_normalized.py
```

Backfill:
- `response_body_cleaned`
- `battle_replays_normalized`
- `battle_replay_ships`
- `battle_replay_rooms`
- `battle_replay_characters`
- `battle_replay_commands`
- `player_matchup_logs`
- `player_matchup_stats`

## Politica H2H

- Pareja canonica: `(min(attacker_user_id, defender_user_id), max(...))`.
- Quedan hasta N replays vigentes por pareja: los N mas recientes **por batalla distinta** (`API_FLOW_REPLAYS_PER_PAIR`, default 1 = solo el mas reciente por `captured_at/id`; una re-captura de la misma batalla no ocupa slot).
- El mini logger H2H guarda ganador por `battle_id` sin duplicados por pareja.
- El reporte H2H (comando 3) se genera desde logger como **un solo workbook Excel** con hojas `Resumen`, `Batallas`, `Tendencias` y `Flota` (si hay datos).
- Purga por TTL/tamano borra replay viejo, pero conserva logger/resumen.

## Build

```bash
./scripts/build.sh
```

Artifacts portables:
- `dist/pss-logger-native-linux-portable.zip`
- `dist/pss-logger-native-windows-portable.zip` (en build Windows)

Cada ZIP incluye:
- ejecutable
- `third_party/mitmproxy`
- `README_RUNTIME.txt`
- `THIRD_PARTY_NOTICES.txt`

## CI/CD de binarios

Workflows:
- `Native Tests` (`.github/workflows/native-tests.yml`):
  - corre en `PR` y push a `develop`
  - ruff (check + format) y suite pytest en **Linux y Windows** (liviano, sin builds PyInstaller)
  - el job Linux es el `Pytest (Linux)` exigido por la protección de `develop`, junto a `Gitleaks Scan`
- `Native Build` (`.github/workflows/native-build.yml`):
  - corre en `PR` a `main` (y manual)
  - compila Linux + Windows
  - publica artifacts de run:
    - `pss-logger-native-linux-portable.zip`
    - `pss-logger-native-windows-portable.zip`
- `Secret Scan` (`.github/workflows/secret-scan.yml`):
  - corre en PR/push a `develop` y `main`
- `Native Pre-release (develop)` (`.github/workflows/prerelease-develop.yml.disabled`):
  - **deshabilitado** — no hay canal `develop-latest` actualmente
- `Native Release` (`.github/workflows/release.yml`):
  - corre en tags `v*` (y manual)
  - publica release estable con ZIP portable Linux/Windows
  - adjunta `SHA256SUMS.txt` (+ firma opcional)
  - elimina assets legacy sueltos si existen en el release/tag

Firma opcional:
- si existe `SIGNING_PRIVATE_KEY` (y opcionalmente `SIGNING_PASSPHRASE`) se firma `SHA256SUMS.txt` como `SHA256SUMS.txt.asc`
- si no existen secretos, el release sigue sin fallo

Operación rápida:
1. CI: abrir PR hacia `develop` o `main`.
2. Pre-release: **no disponible** — el workflow está deshabilitado, no hay canal `develop-latest`.
3. Release estable: `git tag vX.Y.Z && git push origin vX.Y.Z`.
4. Verificar descarga: comparar hash local contra `SHA256SUMS.txt`.

Gobernanza (`develop` protegida con required checks + strict; `main` sin proteger):
- ver `../docs/TEMP_GOVERNANCE_PROTOCOL.md`
