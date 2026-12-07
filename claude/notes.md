# Project notes (v1.0.0.2)

## Tooling lessons
- .rbxm files are binary (LZ4 chunks); Read shows garbage. Decompile with a local script (INST/PROP "Source" chunks), never paste the code back.
- No Lua/Luau runtime, `lz4`, `lupa` or npm access in the sandbox: pure-Lua logic is written in plain Lua syntax so a spec can run in Studio.
- A data layer is useless until the game's own state is bound to it: pets were "not stored" because PetManager kept private tables. Always get the server script that owns the state before wiring persistence.
- Patch user scripts via a copy + exact-match replace script (assert each match is unique); PetManager.luau is CRLF.

## Game facts
- PetManager runtime profile: pets (id -> {Id, Species, Stage, XP, Level, SizeMultiplier, Nickname}), order (array of ids), equipped, nextId; transient: busy, wildSpawning.
- Client remotes on PetEvent: RequestSync, RequestTame, Equip, Unequip, Evolve, ReleasePet, DebugXP, Spawn, TameNickname, TameFinish, AttackImpact.
- PetTaming_Service (server) is NOT in the attachments; it receives `profiles`, GivePet, Equip, Sync from PetManager.Init. No money system exists in game code yet (DataService has AddMoney/SpendMoney).

## Data layer (ServerScriptService/Data)
- ProfileSchema (pure): default/migrate/sanitize. DataService: session lock, retry, autosave 60s, SaveSoon (8s debounce), release, BindToClose.
- One key per player `p_<UserId>` = { lock, data }. Schema version 1 (order/nextId/Level/SizeMultiplier added without a bump: sanitize fills them).
- PetManager v1.0.0.0.8: runtime profile forwards PERSISTED fields to the saved profile via metatable; every mutation calls commit() = SaveSoon + sync.

## TODO
- Run ProfileSchema.spec in Studio (not executed yet) and test join/leave/rejoin with 2 clients.
- Confirm PetTaming_Service mutates profile.pets in place and calls Sync (nickname persistence depends on it).
- Wire money to a real source/sink; fill progress placeholder.
