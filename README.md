# Logger PSS

`Logger PSS` es una app de escritorio para analizar batallas de **Pixel Starships** a partir del tráfico de red del juego.

## Que hace

1. Captura respuestas de batalla (`GetBattle3`) usando `mitmproxy`.
2. Guarda el evento crudo y una versión limpia del payload.
3. Normaliza los datos en tablas relacionales (nave, salas, tripulación, comandos).
4. Muestra los resultados en una CLI con búsqueda, paginación e inspectores.
5. Mantiene estadísticas H2H (head-to-head) por pareja de jugadores.

## Para que sirve

- Revisar rápidamente el resultado de combates capturados.
- Inspeccionar IA de salas y tripulación.
- Consultar tendencias entre dos jugadores (wins/losses H2H).
- Tener historial local para depuración y análisis.

## Inicio rapido

```bash
cd src/pss_logger
python3 -m venv .venv
source .venv/bin/activate
pip install -e .
cp .env.example .env
pss-native
```

## TUI interactiva (opcional)

```bash
pss-native --tui
```

Interfaz Textual con Dashboard (estado de captura en vivo), explorador de
batallas paginado con búsqueda e inspector de detalle (naves/salas/tripulación).

Atajos: `n`/`p` paginar · `enter` detalle · `/` enfocar búsqueda + `enter` filtrar · `r` recargar · `s` captura on/off · `q` salir.

## Configuracion minima recomendada (opcional)

La app funciona sin `.env` usando defaults.  
Si quieres ajustar comportamiento avanzado, usa `src/pss_logger/.env`:

- `API_FLOW_ENABLED=true`
- `MITMPROXY_BINARY=mitmdump`
- `MITMPROXY_LISTEN_HOST=127.0.0.1`
- `MITMPROXY_LISTEN_PORT=8081`
- `MITMPROXY_MODE=regular`
- `API_FLOW_CAPTURE_HOST_ALLOWLIST=["api.pixelstarships.com"]`
- `API_FLOW_CAPTURE_PATH_ALLOWLIST=["/BattleService/GetBattle3"]`

Con esto la captura queda enfocada en batallas y evita ruido de otros servicios.

`MITMPROXY_MODE=transparent` hace que el listener arranque en modo transparente
(`--mode transparent`), útil cuando la captura se redirige con iptables en el
mismo dispositivo y el juego no sabe que hay un proxy (issue #46).

Formato recomendado para listas en `.env`: JSON array.
Ejemplo: `API_FLOW_IGNORE_HOSTS=["host1","host2"]`

Listas: `FIELD=[]` es lista vacía; un valor vacío (`FIELD=`) es inválido y falla
al arrancar (issue #16).

Variables avanzadas (`src/pss_logger/`):

| Variable | Propósito |
|---|---|
| `API_FLOW_ENABLED` | activar captura (default true) |
| `MITMPROXY_BINARY` | `mitmdump` o ruta completa |
| `MITMPROXY_LISTEN_HOST/PORT` | bind del proxy (default 127.0.0.1:8081) |
| `MITMPROXY_MODE` | `regular` (default) o `transparent` (iptables, issue #46); otro valor falla al arrancar (#48) |
| `API_FLOW_BODY_MAX_CHARS` | truncado del body limpiado |
| `API_FLOW_RETENTION_DAYS` | TTL de purga de eventos |
| `API_FLOW_REPLAYS_PER_PAIR` | replays vigentes por pareja (default 1 = solo el más reciente por batalla distinta) |
| `API_FLOW_MAX_DB_MB` | purga por tamaño |
| `API_FLOW_IGNORE_HOSTS` | hosts en passthrough; debe incluir los Unity de auth/config/perf para evitar ruido TLS |
| `API_FLOW_CAPTURE_HOST_ALLOWLIST` | hosts capturados |
| `API_FLOW_CAPTURE_PATH_ALLOWLIST` | paths capturados |

`.env` es opcional: si no existe, la app usa defaults internos.

## Catálogos locales (inspectores)

Los inspectores traducen nombres usando los catálogos locales del juego
(`Data/Prod`) como fuente principal (naves, salas, tripulación, condiciones y
acciones). La ruta base se auto-detecta
(`CatalogoResolver.default_base_dir()` →
`~/.config/unity3d/SavySoda/Pixel Starships/Data`); no hay UI de configuración.

- Inspector de salas: las acciones `SetItem` se resuelven con el mapping manual
  `src/pss_logger/pss_logger/resources/room_item_slot_mappings.json` (placeholder de slot →
  nombre canónico de item); el nombre visible sale de `ItemDesigns.txt` ignorando nivel.
- Inspector de tripulación: capa equivalente sin mapping manual. Normaliza
  `CharacterActionsNormalized` y `CharacterItemsNormalized`, traduce la IA con
  `ActionTypes.txt` y `ConditionTypes.txt`, y el equipamiento con `ItemDesigns.txt`.
  Muestra stats limpias, no el `character_attributes_json` crudo.

## Rendimiento

El detalle de batalla usa cache en memoria para replays recientes
(`battle_detail_cache`) y el listado principal usa una query más ligera que evita
materializar filas ORM completas cuando no hace falta.

## Política H2H

- Pareja canónica: `(min(attacker_user_id, defender_user_id), max(...))`.
- Quedan hasta N replays vigentes por pareja: los N más recientes **por batalla
  distinta** (`API_FLOW_REPLAYS_PER_PAIR`, default 1; una re-captura de la misma
  batalla no ocupa slot).
- El logger H2H guarda el ganador por `battle_id` sin duplicados por pareja.
- El reporte H2H (comando 3) se genera desde el logger como **un solo workbook
  Excel** con hojas `Resumen`, `Batallas`, `Tendencias` y `Flota` (si hay datos).
- La purga por TTL/tamaño borra replay viejo, pero conserva logger y resumen.

Migrar histórico:

```bash
python scripts/migrate_battle_replays_normalized.py
```

Backfill: `response_body_cleaned`, `battle_replays_normalized`,
`battle_replay_ships`, `battle_replay_rooms`, `battle_replay_characters`,
`battle_replay_commands`, `player_matchup_logs`, `player_matchup_stats`.

## Seguridad

- No se deben commitear archivos `.env` reales.
- Solo se permite `.env.example`.
- Secret scan (`gitleaks`) corre en `develop` y `main`.

## Logs en produccion

La app escribe el log junto a la base de datos local:

- Sin configurar: `src/pss_logger/pss_logger.log` (junto a `pss_logger.db`)
- Con `DATABASE_URL` apuntando a `~/.pss_logger/pss_logger.db` (default de `configure_environment()`), el log queda en `~/.pss_logger/pss_logger.log`
- `APP_LOG_PATH` sobreescribe la ruta completa en cualquier caso

Cada arranque registra el build activo (`version`, `git_sha`, `build_time`) en el log (`event=build_info`) para que soporte pueda confirmar exactamente que ZIP se esta ejecutando.

Puedes personalizar:
- `APP_LOG_PATH` para ruta completa del log.
- `APP_LOG_LEVEL` (`INFO`, `DEBUG`, `WARNING`, etc.).

## Si hubo saneamiento de historial

Si se ejecuta purge de secretos con reescritura de historial:

- Recomendado: hacer re-clone del repo.
- Alternativa rapida:
  - `git fetch --all --prune`
  - `git checkout develop && git reset --hard origin/develop`
  - `git checkout main && git reset --hard origin/main`

## Datos que guarda

Base SQLite en `~/.pss_logger/pss_logger.db` (default de `configure_environment()`), o `src/pss_logger/pss_logger.db` si corres con el `DATABASE_URL` de `.env.example`:

- `api_flow_events`
- `battle_replays_normalized`
- `battle_replay_ships`
- `battle_replay_rooms`
- `battle_replay_characters`
- `battle_replay_commands`
- `player_matchup_logs`
- `player_matchup_stats`

## Flujo de uso

1. Abrir la app (`pss-native`).
2. Iniciar captura (si no arranca automaticamente).
3. Jugar batallas.
4. Volver a la app y usar los inspectores (`Consultar Eventos` → ID).
5. Revisar detalle por naves, salas, tripulación y comandos.

## Reporting

La app genera reportes de batallas en `excel`, `csv` o `json`. Salida por defecto:
`src/pss_logger/reports` (cambiable con `--output-dir`).

```bash
# no interactivo: genera Reporte_Batallas_Test.xlsx sin timestamp
python -c "from pss_logger.cli.concrete_commands import GenerateBattleReportCommand; GenerateBattleReportCommand().execute(['--non-interactive','--format=excel','--output-dir=./src/pss_logger/reports','--filename=Reporte_Batallas_Test','--no-timestamp'])"

# interactivo: python -m app.main, luego 2 -> Generar Reportes
python -m app.main
```

Variables de reportes (ejemplos en `.env.example`):

| Variable | Default | Propósito |
|---|---|---|
| `REPORT_OUTPUT_DIR` | `./src/pss_logger/reports` | directorio de salida |
| `REPORT_DEFAULT_FORMAT` | `excel` | `excel` / `csv` / `json` |
| `REPORT_INCLUDE_TIMESTAMP` | `true` | timestamp en el nombre del archivo |

## Arquitectura de la consola

- `pss_logger/cli/cli_manager.py` — menú Rich de 9 comandos.
- `pss_logger/cli/concrete_commands.py` — implementación de cada comando (eventos, reportes, H2H, inspectores, captura, monitor, settings).
- `pss_logger/cli/cli_services.py` — wrappers de servicios para la CLI.
- `pss_logger/services/api_flow_runtime.py` — captura, backlog, flush y startup sync.
- `pss_logger/services/api_flow_list_service.py` — búsqueda, paginación, formateo de filas y cache de detalle.
- `pss_logger/services/process_resource_monitor.py` — lectura de CPU/RAM desde `/proc` (usada por el Monitor de Sistema).
- `pss_logger/daemon_manager.py` — daemon de captura en background (`pss-native --daemon`).
- `pss_logger/tui/` — TUI Textual (`--tui`).

## Build del binario nativo

```bash
cd src/pss_logger
./scripts/build.sh
```

Salida principal:
- `src/pss_logger/dist/pss-logger-native-linux-portable.zip` (Linux)
- `src/pss_logger/dist/pss-logger-native-windows-portable.zip` (Windows, desde runner Windows)

## Publicación automática de binarios

- PR a `develop` (o push a él): ruff (check + format) y la suite pytest en **Linux y Windows** (`native-tests.yml`).
- PR a `main`: compila Linux + Windows (`native-build.yml`) y sube ZIP portable de CI.
- PR/push a `develop` o `main`: corre el secret scan (gitleaks).
- Push de tag `v*`: crea release estable con ZIPs Linux/Windows + `SHA256SUMS.txt`.
- Política de assets: no se publican binarios sueltos (`pss-logger-native` / `.exe`), solo ZIP portable.
- El build falla si el ejecutable no contiene los marcadores de diagnostico del fix del addon mitmproxy.

Si configuras `SIGNING_PRIVATE_KEY` (y opcionalmente `SIGNING_PASSPHRASE`), también se publica `SHA256SUMS.txt.asc`.

Los ZIPs incluyen runtime de mitmproxy y `THIRD_PARTY_NOTICES.txt`.

## Flujo de ramas

- `develop`: rama de desarrollo e integración. Protegida con required checks (`Pytest (Linux)` + `Gitleaks Scan`, `strict: true`).
- `main`: rama de producción estable. **Sin protección**: el merge por PR es regla de proceso, no de la máquina.
- Features/fixes normales: PR hacia `develop`.
- Publicación estable: merge controlado a `main` y tag `v*`.

Si GitHub muestra "This branch is out-of-date with the base branch", hay que
alinear la rama feature (`git merge origin/develop`) porque `develop` usa
`strict: true`. Ver "Rama desactualizada" en el protocolo de gobernanza.

## Documentacion relacionada

- `docs/CODEBASE_ONBOARDING.md`
- `docs/TEMP_GOVERNANCE_PROTOCOL.md` (gobernanza; parcialmente cubierta ya por branch protection en `develop`)
- `CONTRIBUTING.md`
