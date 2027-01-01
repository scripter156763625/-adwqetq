# Obsidian Hub

Encrypted multi-game launcher (`ChaCha8 + SHA-256` authenticated vault + hardened Luau VM + Stealth AC Shroud).

- **Universal Load & Anti-Cheat Cloak**: C-side `request` / `http_request` HTTP bypass (never pokes `game:HttpGet`), `gethui()` hidden GUI container + `PlayerGui` `ChildAdded` masking fallback, client-kick / telemetry remote blocker, and `ScriptContext.Error` silencing.

## Supported Games
- **SNIPER ARENA** (`v4.2 [Anti-Lag + Protected]`, PlaceId `119259569670784`)
- **FLICK [FPS]** (`v5.0 [Protected]`, PlaceId `136801880565837`)
- **HELMETCAM [SKINS]** (`v5.0 [Protected]`, PlaceId `124079485347539`)
- **ARMAGEDDON** (`v4.0 [Obsidian]`, PlaceId `109353126672645`)
- **FIRECRACKER MAYHEM** (`v4.0 [Obsidian]`, PlaceId `91145445032382`)

## Loader
```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/scripter156763625/-adwqetq/main/hub.luau"))()
```

## Stealth Luau Bridge (Hardened VM)
```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/scripter156763625/-adwqetq/main/bridge.luau"))()
```


