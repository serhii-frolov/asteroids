# Roadmap

Planned improvements to the game, in order. Each item ships as its own pull request.

Status: ✅ done · 🚧 in progress · 📋 planned · ❓ needs design (decide details before starting)

## Now

### 1. Waves 📋

Replace the steady asteroid spawner with waves.

- `AsteroidField` becomes a wave manager; the 0.8 s spawner is removed.
- Wave N spawns `N + 2` large asteroids and `N` small ones, entering from off-screen. Speed grows slightly each wave.
- The next wave starts when **either** the screen is cleared (2–3 s pause with a "WAVE N" banner) **or** the wave timer runs out, whichever comes first.
- Wave timer: `30 + 5·N` seconds. No cap on asteroid count — uncleared waves stack up.
- Shots are removed once they leave the screen.

### 2. Screen wrapping 📋

- Asteroids wrap around screen edges. While straddling an edge, they are drawn on both sides.
- Collisions use wrap-around distance, so the visible copy on the far side can be hit.
- An asteroid starts wrapping only after it has fully entered the screen once, so spawning off-screen still works.
- The player does **not** wrap: the ship is kept inside the screen.
- Shots do **not** wrap (see the shot power-up below).

### 3. Bug fixes 📋

- Smallest asteroids split into invisible radius-0 asteroids that can still kill the player (`<` should be `<=` in `Asteroid.split`).
- One asteroid can split twice in a frame if two shots hit it at once.
- Game over exits with an error code (`sys.exit(1)`) instead of quitting cleanly.

## Later ❓

Each needs a design pass before work starts.

- Scoring system
- Multiple lives and respawning
- Acceleration for player movement
- Triangular hitbox for the ship
- Lumpy (non-round) asteroids
- Explosion effect for asteroids
- Background image
- Weapon types
- Bombs
- Shield power-up
- Speed power-up
- Shot power-up: shots wrap around or bounce off walls. Needs a shot lifetime so shots don't live forever.

## Conventions

- Tuning numbers live in `constants.py`.
- Pure game logic (wrapping, collisions, wave sizes, splitting) is covered by `pytest` tests.
