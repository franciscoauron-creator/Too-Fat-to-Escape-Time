# Too Fat to Escape Time: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Juego Unity jugable con 5 dimensiones de principio a fin.

**Architecture:** Las reglas viven en C# puro (`Core`, sin UnityEngine) y se prueban en la nube con `dotnet test`. La capa Unity monta cada nivel por código desde datos (una sola escena vacía), así no hay que escribir escenas ni prefabs a mano.

**Tech Stack:** Unity 6, URP 2D, C#, Input System, NUnit.

**Spec:** `docs/superpowers/specs/2026-12-27-primera-version-design.md`

## Global Constraints
- 25 dimensiones en total; esta versión trae 5 jugables.
- Ganar: siguiente dimensión, sin mejoras. Morir (vida u oxígeno a 0): la misma.
- 2D lateral, retro 32 bits, PC con teclado. Resolución base 480x270, pixel perfect.
- `Assets/Scripts/Core` no usa `UnityEngine`.
- En la nube no hay Unity: lo de `Assets/Scripts/Game` queda **sin compilar** hasta abrirlo en el ordenador del autor. No darlo por probado.

## Review Focus
1. Ganar y morir en el mismo frame: gana la muerte, y solo se resuelve una vez (Task 1).
2. Cerrar el juego y volver: se conserva la dimensión; un valor guardado fuera de rango vuelve a la 0 (Task 1).
3. Ganar la dimensión 5: pantalla "Continuará", no un nivel vacío (Task 1).
4. Pausa o ventana sin foco: no corren ni el oxígeno ni los peligros, y la música se pausa (Task 3).
5. Látigo o tirón del nudo contra una pared o sin vida: el ratón nunca queda dentro del suelo ni se mueve muerto (Task 5).

## Files
- `Assets/Scripts/Core/`: `RunState.cs`, `Vitals.cs`, `DimensionDef.cs`, `BeatDetector.cs`
- `Assets/Scripts/Game/`: `Bootstrap.cs`, `LevelBuilder.cs`, `Player.cs`, `Enemy.cs`, `Boss.cs`, `Hazards/*.cs`, `BeatBackground.cs`, `Hud.cs`
- `Assets/Resources/`: `Sprites/`, `Music/`; `Assets/Art/Source/` (GLB)
- `Tests/Core.Tests/`: proyecto dotnet que compila `Core` y sus pruebas
- `Packages/manifest.json`, `ProjectSettings/ProjectVersion.txt`, `.gitignore`

---

### Task 1: Proyecto y reglas de la partida
**Files:** proyecto Unity mínimo, `.gitignore` de Unity, `RunState.cs`, `Vitals.cs`, `Tests/Core.Tests/RunStateTests.cs`; copiar música y GLB al repo.

**Produces:**
- `RunState(int saved, int playable = 5, int total = 25)`; `int Index`; `bool Finished`; `Outcome Resolve(bool died, bool reachedExit)` con `enum Outcome { None, Retry, Advance, ToBeContinued }`; `void BeginLevel()`
- `Vitals(int maxHealth, float maxOxygen)`; `int Health`; `float Oxygen`; `bool Dead`; `void Hit(int dmg)`; `void Breathe(float dt, float drainPerSecond)`; `void AddOxygen(float a)`

- [ ] Instalar el SDK de .NET (`apt-get install -y dotnet-sdk-8.0`).
- [ ] Escribir las pruebas: `Death_and_exit_same_frame_retries` (`Resolve(true,true) == Retry`, Index igual); `Second_resolve_is_None`; `Win_advances` (0 -> 1); `Winning_last_playable_is_ToBeContinued` (desde 4); `Out_of_range_save_resets` (`new RunState(99).Index == 0`, igual con -1); `Zero_oxygen_or_health_is_Dead`; `Oxygen_is_capped_and_never_negative`; `No_drain_when_dt_zero`.
- [ ] `dotnet test Tests/Core.Tests` falla; implementar; pasa.
- [ ] Commit.

### Task 2: Ritmo de la música
**Files:** `BeatDetector.cs`, `Tests/Core.Tests/BeatDetectorTests.cs`
**Produces:** `BeatDetector(float sensitivity = 1.4f, float minInterval = 0.25f)`; `float Feed(float[] samples, float time)` devuelve el pulso 0..1 (1 en el golpe, decae).

- [ ] Pruebas: silencio da 0; un pico tras energía baja da 1; dos picos a 0.1 s cuentan uno; sin picos decae por debajo de 0.1 en 0.5 s.
- [ ] Ver fallar, implementar (energía media contra media móvil), ver pasar, commit.

### Task 3: Ratón, nivel y HUD
**Consumes:** Task 1 y 2.
**Files:** `DimensionDef.cs`, `Bootstrap.cs`, `LevelBuilder.cs`, `Player.cs`, `BeatBackground.cs`, `Hud.cs`
**Produces:**
- `DimensionDef { string Name; string[] Rows; float MoveScale; float OxygenDrain; string Color; }`, `static DimensionDef[] All` (5). Leyenda de `Rows`: `#` suelo, `P` inicio, `E` salida, `e` enemigo, `B` jefe, `o` burbuja, `h` peligro.
- `Player.Hit(int)`, `Player.Pull(Vector2 target, float speed)`, `Player.Teleport(Vector2)`, `Player.Vitals`

- [ ] Prueba en `Core`: cada dimensión tiene filas del mismo ancho, exactamente un `P` y un `E`. Ver fallar y pasar.
- [ ] Correr 6 u/s, salto variable con margen de 0.1 s, ataque cuerpo a cuerpo; vida 3; A/D o flechas, espacio, J, Escape pausa.
- [ ] Fondo en capas que escala y brilla con `BeatDetector`; las dos pistas alternan; la dimensión se guarda en `PlayerPrefs`.
- [ ] Pausa y pérdida de foco: `Time.timeScale = 0` y `AudioListener.pause = true`.
- [ ] Commit.

### Task 4: Sprites del ratón
**Files:** `tools/bake_sprites.py`, `Assets/Resources/Sprites/mouse_*.png`
- [ ] Desde el GLB, renderizar de perfil con color añadido y huesos posados: reposo (2), correr (6), salto (2), ataque (3), 64x64, filtro Point.
- [ ] Mirar la hoja de sprites y corregir hasta que se reconozca; enseñársela al autor. Si el GLB no se puede posar bien, decirlo y usar sprites dibujados.
- [ ] Enlazar la animación en `Player.cs`; commit.

### Task 5: Cordones de Plata y Sueño de Queso
**Files:** `Enemy.cs`, `Hazards/KnotPull.cs`, `Hazards/ThickCheese.cs`
- [ ] Látigo: a menos de 5 u avisa 0.5 s y llama a `Pull`; chocar con pared detiene el tirón.
- [ ] Nudo (`h`): te devuelve a `P` con `Teleport`, sin quitar vida; anula cualquier `Pull`; ignorado si `Vitals.Dead`.
- [ ] Queso: `MoveScale 0.55`, te hundes si paras; bolas que ruedan. Mapas de ambas dimensiones; commit.

### Task 6: Bostezo, Ego y Registros
**Files:** `Hazards/ExhaleWind.cs`, `Hazards/Meteor.cs`, `Hazards/KarmaTome.cs`
- [ ] Bostezo: oxígeno 20 s, burbuja +8 s, mantener K para exhalar y avanzar en zonas `h`; sin aire mueres.
- [ ] Ego: senda arcoíris, enemigos que lanzan meteoritos; un meteorito caído queda como bloque que se rompe de un ataque.
- [ ] Registros: enemigos de bambú; tomos que caen con sombra de aviso 0.7 s y devuelven a `P`. Mapas; commit.

### Task 7: Jefes
**Files:** `Boss.cs`
- [ ] Un jefe por dimensión: 10 de vida, dos patrones reutilizando los peligros de su nivel, con aviso; la salida `E` se abre al vencerlo. Commit.

### Task 8: Probar en Unity
- [ ] `README.md` en español: cómo abrirlo y controles.
- [ ] En el ordenador del autor: abrir con Unity 6, consola sin errores, jugar las 5 dimensiones, morir en una, cerrar y reabrir.
- [ ] Corregir lo que salga; commit y push.
