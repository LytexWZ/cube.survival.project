# Cube Survival Offline Attempt 1

## Current State
- Bootstrap config is served by `frida/frida/local_server.py`.
- The server currently exposes `/static/ldoez_config.json`, `/Data/...`, `/1/...`, `/References/...`, `/ts`, `/auth`, `/get`, and request history endpoints.
- The latest `versions` shape change was reverted because it appeared to trigger the game's update popup.
- `/1` now returns a richer start payload with `players`/`locations`/`global_map_movement` plus broad alias keys (`Players`, `Locations`, `Resources`, `Events`) to satisfy post-bootstrap dictionary lookups.
- `/References` now returns a richer references payload with `migrations` aliases and empty description buckets (`locations`, `global_maps`, `events`, `resources`, `healers`, `descriptions`) instead of only `names/items`.

## IDA Findings So Far
- `Assets.Core.Manager.GameManager.Create(IDictionary<string, object> data)` is the main bootstrap handoff.
- `GameManager.Create` calls `PlayersManager_Init(...)`, `LocationsManager_Init(...)`, then `GameManager_SetUrl(...)`.
- `GameManager.SendStartUrl()` sends the first gameplay request after `RequestManagerInit` finishes.
- `GameManager.OnResponse(string result)` parses a top-level JSON object and then reads a nested node keyed by `1067800711` in the current decompile, which is the likely bootstrap payload subtree.
- `GameManager.OnResponse` then looks up a version-specific child node using the app version code as a string key (for this build, `"26"`) and reads multiple lists/flags from that node.
- `GameManager.LoadReferences()` builds a `References` object and calls `References_Load(...)` with the URL list from the bootstrap data.
- `PlayersManager_Init(...)` and `LocationsManager_Init(...)` both consume nested nodes from the bootstrap payload and rely on the `References` tree.
- `PlayersManager_Init(...)` dereferences a migration node from `References` and subscribes to a specific healer-spawn resource key; a missing key here can force null-path failures.
- `LocationsManager_Init(...)` dereferences `GlobalMapMovement.Events[<const-key>]` and then reads event description/location fields for trader-like migration checks; an empty events map can force null-path failures.
- IDA struct searches for `voxel`, `config`, `version`, and `server` did not return a dedicated UDT.
- The managed code uses `IDictionary<string, object>` plus `Assets.Core.Extensions.RawNodeExtension` helpers, so the bootstrap payload is currently modeled as nested dictionaries/lists rather than a rigid struct type.
- The last `versions` payload experiment was reverted because it appeared to trigger the game's update popup.

## GCS URL Access Finding (2026-04-14)
- The embedded URL `https://storage.googleapis.com/voxel-configs/static/voxel_config.json` still exists in dumped literals (`stringliteral.json` / `script.json`).
- Runtime request builders in IDA (`GetRequest_Load_m3789795962`, `GetWWWRequest_Load_m3453294793`, `Request__ctor_m1595397200`) perform a plain GET to the URL, optionally appending query params from a dictionary.
- No custom headers are added in these request paths for bootstrap config loading.
- No obvious GCS signed URL markers were found in binary strings (`X-Goog-Algorithm`, `X-Goog-Credential`, `GoogleAccessId`, `Signature`, `alt=media` all absent in relevant search).
- The 403 when trying to access https://storage.googleapis.com/voxel-configs/static/voxel_config.json is maybe caused by private GCS object ACL/IAM, not by a missing in-game header?

## Trace Instrumentation Added (2026-04-14)
- `ldoe_patch.js` now defaults to `MINIMAL_STABLE_MODE` to reduce `Trace/BPT trap` crashes:
	- keeps Java URL rewrite active
	- keeps lightweight bootstrap connectivity logs (`responseCode`, `getInputStream`) for `/static/ldoez_config.json`
	- disables IL2CPP/native trace hooks by default
	- optional minimal game callbacks remain available behind `ENABLE_MINIMAL_STABLE_GAME_LOGS`
- Frida (`frida/frida/ldoe_patch.js`) now includes optional trace hooks for:
	- `Request::.ctor` (`RVA 0x19ED812`) to log constructed request URL + requestId.
	- `GameManager.Start`, `GameManager.Init`, `GameManager.Create`, `GameManager.RequestManagerInit`, `GameManager.SendStartUrl`, `GameManager.LoadReferences`, and `GameManager.RequestManagerSetTs` to capture the bootstrap state machine itself.
	- `WWW::.ctor` (`RVA 0x22D3C05`) to catch direct bootstrap URL loads that bypass `RequestManager`.
	- `WWW.get_text`, `WWW.get_error`, and `WWW.get_bytes` to see when the response body is actually consumed.
	- `DownloadHandler.GetText` to capture the bootstrap body once the transport hands it off.
	- bootstrap-scoped `java.io.InputStream.read()` tracing to confirm whether the body is actually drained after `getInputStream()`.
	- concrete bootstrap stream-class tracing to catch wrapper implementations that bypass the base `InputStream` hooks.
	- stream-class tracing is now instance-scoped to tracked bootstrap streams with capped read logging to avoid global read spam from non-bootstrap traffic.
	- noisy Java close hooks (`BufferedInputStream` / `InputStreamReader`) are disabled by default.
	- both JSON parse entry points (`MiniJSON` and `JSONNode`) to show the parsed bootstrap payload head and a backtrace.
	- `GetRequest.Load` (`RVA 0x19EDCE5`) and `GetWWWRequest.Load` (`RVA 0x19EE685`) to log effective request URL.
	- `GameManager.OnLoadProgress` (`RVA 0x2370EFE`) to log response payload strings around bootstrap progress handling.
	- `GameManager.OnResponse` and `GameManager.OnError` are now enabled so the game's own result/error handling is visible during bootstrap.
- The first observed bootstrap URL request logs one native backtrace to show who built it.
- JSON key tracing is now disabled by default to avoid Unity Ads noise; enable only for short focused windows.
- Bootstrap rewrite now preserves original URL query/fragment (for example `?ts=...`) when mapping to local `/static/ldoez_config.json`.
- Java HTTP tracing added for bootstrap URLs:
	- request header writes via `URLConnection.setRequestProperty`
	- response status via `HttpURLConnection.getResponseCode`
	- connection creation via `URL.openConnection`
	- stream consumption via `URLConnection.getInputStream`
	- concrete `com.android.okhttp.internal.huc.HttpURLConnectionImpl` methods (`connect`, `getInputStream`, `getResponseCode`, `getErrorStream`)
- Python server (`frida/frida/local_server.py`) now records richer request metadata:
	- `full_path` (includes query string)
	- selected headers (`Host`, `User-Agent`, `Accept`, `Accept-Encoding`, `Connection`, `Authorization`, `Content-Type`)
	- new endpoint `/__bootstrap` to show recent bootstrap-config requests only.
	- conservative bootstrap compatibility aliases for `players` and `locations` were added after the config-load crash.
	- the local bootstrap response is now wrapped as `{ "result": "ok", "data": ... }` while preserving the existing root fields, because the decompiled bootstrap flow gates on `result == ok` before consuming a nested data subtree.
	- the local bootstrap now also includes a version-keyed compatibility node (`"26"`) with broad URL/list aliases for post-config parsing.
	- `/1` now includes post-voxel compatibility nodes (`players`, `locations`, `global_map_movement`, `events`, `resources`) with common alias casing to reduce null dereferences during `PlayersManager_Init` / `LocationsManager_Init`.
	- `/References` now includes `migrations` aliases and empty description collections used by early startup object creation.
	- crash breadcrumbs are now captured in-memory and dumped automatically when libc abort/signal paths are reached (`abort`, `raise`, `tgkill`, `kill`), so pre-crash IL2CPP/Java call order is preserved even when the process dies.
	- non-fatal control signals (for example `raise(SIGSTOP=19)`) are ignored by crash dump hooks so they do not mask the real fatal crash breadcrumbs.

## HUGE WIP
  - If you want to contribute contact me on discord, any info is useful!
