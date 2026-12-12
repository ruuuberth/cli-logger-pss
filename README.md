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
cd native_app
python3 -m venv .venv
source .venv/bin/activate
pip install -e .
cp ../.env.example .env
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
Si quieres ajustar comportamiento avanzado, usa `native_app/.env`:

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

## Seguridad

- No se deben commitear archivos `.env` reales.
- Solo se permite `.env.example`.
- Secret scan (`gitleaks`) corre en `develop` y `main`.

## Logs en produccion

La app escribe el log junto a la base de datos local:

- Sin configurar: `native_app/pss_logger.log` (junto a `pss_logger.db`)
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

Base SQLite en `~/.pss_logger/pss_logger.db` (default de `configure_environment()`), o `native_app/pss_logger.db` si corres con el `DATABASE_URL` de `.env.example`:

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

## Build del binario nativo

```bash
cd native_app
./scripts/build.sh
```

Salida principal:
- `native_app/dist/pss-logger-native-linux-portable.zip` (Linux)
- `native_app/dist/pss-logger-native-windows-portable.zip` (Windows, desde runner Windows)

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

- `native_app/README.md` (detalle tecnico del modulo nativo)
- `docs/CODEBASE_ONBOARDING.md`
- `docs/TEMP_GOVERNANCE_PROTOCOL.md` (gobernanza; parcialmente cubierta ya por branch protection en `develop`)
- `CONTRIBUTING.md`
