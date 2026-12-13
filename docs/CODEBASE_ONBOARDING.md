# Onboarding Técnico

## Arquitectura

- Entry point: `src/pss_logger/pss_logger/main.py`
- Menú CLI (Rich): `src/pss_logger/pss_logger/cli/cli_manager.py` (9 comandos)
- Comandos concretos: `src/pss_logger/pss_logger/cli/concrete_commands.py`
- Wrappers de servicios para la CLI: `src/pss_logger/pss_logger/cli/cli_services.py`
- TUI Textual (`--tui`): `src/pss_logger/pss_logger/tui/app.py` (dashboard + explorador) y `src/pss_logger/pss_logger/tui/screens.py` (detalle). Solo renderiza: reutiliza `cli_services` y `ApiFlowRuntime`, sin lógica de negocio propia.
- Captura runtime: `src/pss_logger/pss_logger/services/api_flow_capture.py`
- Coordinador runtime del flujo: `src/pss_logger/pss_logger/services/api_flow_runtime.py`
- Daemon de captura en background: `src/pss_logger/pss_logger/daemon_manager.py`
- Servicio de listado/paginación: `src/pss_logger/pss_logger/services/api_flow_list_service.py`
- Cache de detalle de batalla: `src/pss_logger/pss_logger/services/battle_detail_cache.py`
- Métricas ligeras de rendimiento: `src/pss_logger/pss_logger/services/perf_metrics.py`
- Monitor de recursos del sistema: `src/pss_logger/pss_logger/services/process_resource_monitor.py`
- Addon mitm: `src/pss_logger/pss_logger/services/mitm_api_flow_addon.py`
- Persistencia/normalización: `src/pss_logger/pss_logger/services/api_flow_storage.py`
- Configuración: `src/pss_logger/pss_logger/core/config.py`
- Modelos DB: `src/pss_logger/pss_logger/models/pss_models.py`
- Resolución de catálogos del juego (Data/Prod): `src/pss_logger/pss_logger/services/catalogo.py`
- Inspectores de batalla/salas/tripulación: `battle_inspector_resolver.py`, `room_item_mapping.py`, `character_inspector_resolver.py` (en `services/`)
- Reporting: `src/pss_logger/pss_logger/reporting/` (XLSX/CSV/JSON)

> **Nota histórica**: la UI Qt fue eliminada. No existe `app/ui/` — toda interacción es por consola (Rich). Los servicios que alimentaban la UI siguen vivos, consumidos por la CLI: `battle_detail_cache` y `perf_metrics` desde `api_flow_list_service`; `process_resource_monitor` desde el Monitor de Sistema (`concrete_commands`); `room_item_mapping` y `character_inspector_resolver` desde `cli_services` (inspectores).

## Flujo principal

1. Se captura tráfico vía proxy (mitmproxy, addon `mitm_api_flow_addon.py`).
2. Se aplica passthrough por `API_FLOW_IGNORE_HOSTS` y filtros por allowlist.
3. `ApiFlowRuntime` mantiene backlog, flush periódico y flush final.
4. Se guarda evento en `api_flow_events` (body crudo en `response_body_preview`).
5. Se limpia payload a `response_body_cleaned` (XML→JSON; atributos internos llegan HTML-escaped).
6. Se normaliza replay en tablas relacionales (same-call normalization).
7. Se sincronizan catálogos (`ship_designs`, `room_designs`, `crew_designs`) desde `DesignService/ListAllStaticDesigns2` (fallback).
8. Los inspectores CLI usan catálogos locales del juego (`~/.config/unity3d/SavySoda/Pixel Starships/Data/Prod`, auto-detectado por `CatalogoResolver.default_base_dir()`) como fuente principal de traducciones.
9. Se aplica ciclo H2H por pareja: logger mínimo + stats + poda de replays obsoletos.

## Responsabilidades

- El código de CLI (`app/cli/*`) no debe contener parsing ni persistencia — delega en `cli_services` y el resto de servicios.
- `ApiFlowRuntime` es la única capa que conoce simultáneamente `ApiFlowCaptureManager` y `ApiFlowRepository`.
- `ApiFlowListService` prepara las filas visibles del listado principal (paginación + cache de detalle).
- `BattleDetailCache` evita recomputar serialización completa al reabrir batallas recientes.
- `ProcessResourceMonitor` encapsula la lectura de `/proc` y el cálculo de CPU/RAM.
- La resolución de nombres (naves/salas/tripulación/items) pasa siempre por `CatalogoResolver`; el fallback es `Sin traducción`.

## Tablas de replay

- `battle_replays_normalized`
- `battle_replay_ships`
- `battle_replay_rooms`
- `battle_replay_characters`
- `battle_replay_commands`
- `player_matchup_logs`
- `player_matchup_stats`

## Ciclo H2H por pareja

- Clave de pareja: `user_id` sin dirección (A vs B = B vs A).
- Inserción nueva:
  1. Inserta log mínimo (`pair + battle_id + winner`, sin duplicados por pareja+battle_id).
  2. Poda replays obsoletos de esa pareja: conserva los N más recientes **por batalla distinta** (`API_FLOW_REPLAYS_PER_PAIR`, default 1).
  3. Recalcula stats agregadas de la pareja.
- Backfill de arranque: puebla logger histórico faltante, recalcula stats, poda replays obsoletos existentes.
- `delete_event` individual: elimina replay/evento y descuenta del logger/stats de la pareja.
- Reporte H2H (comando 3 del menú): genera **un solo workbook Excel** con hojas `Resumen`, `Batallas`, `Tendencias` y (si hay datos) `Flota`; JSON incluye `fleet_breakdown`.

## Inspectores CLI

- `Inspector de Tripulante` (4) y `Inspector de Salas` (5) usan `character_inspector_resolver` / `room_item_mapping` sobre las tablas normalizadas.
- Las acciones `SetItem` se resuelven con el mapping manual por sala en `src/pss_logger/pss_logger/resources/room_item_slot_mappings.json`, usando nombres canónicos del catálogo de items e ignorando nivel.
- El inspector de tripulación usa `CharacterActionsNormalized` y `CharacterItemsNormalized` dentro de `battle_replay_characters.character_attributes_json` para renderizar IA, equipo y stats limpias sin exponer el JSON crudo.
- `Inspector de Batalla` (6) imprime el detalle del replay por clave-valor tras sincronizar eventos pendientes (`runtime.flush_pending()`); no existe capa de exportación JSON: `battle_inspector_exporter.py` fue eliminado en #33 (código muerto desde que el merge `e7656b3` perdió su cableado en la CLI). Si se quiere recuperar el render rico, la wiring original está preservada en el commit `aa738a8`.

## Convenciones importantes

- El parser debe priorizar no perder datos del replay.
- El filtro de captura se aplica en addon (no en CLI).
- Retención por TTL/tamaño debe mantener coherencia entre tablas.

## Comandos

```bash
cd src/pss_logger
.venv/bin/python -m pytest -q          # suite completa (~4s)
python -m app.main                     # arranca la CLI
pss-native                             # entry point instalado
pss-native --tui                       # TUI interactiva (Textual)
pss-native --daemon start|stop|status  # daemon de captura
python scripts/migrate_battle_replays_normalized.py
```
