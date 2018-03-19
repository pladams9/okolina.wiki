Ok, here's the plan:

1. Generate a `base layer` (this is the ground, the tiles, the grass, water, dirt, etc.) based on the room's `seed` and `biome`. The `biome` will affect which tiles appear, how frequently they appear, and possibly how they are arranged. Noise function gets filtered through the `biome` settings. This base layer should be static for each room.
2. Apply any additional effects to the base layer such as paths due to `traffic` levels. This could be applied periodically (hourly, daily, weekly - maybe dependent on how often it is visited?).
3. Grow `object layer` on top of the base layer. Things like bushes, trees, and structures (even NPCs). Different tiles can grow different things. Other room variables like `brush-level` or `civilization` or `decay` will also affect the likelihood of certain things growing.
4. Confirm that all `exits` are reachable (as appropriate). For now, this means that any exit can be reached from any other. At some point I might build these paths into the world generation (every exit is reachable by some path in the game, but which direction you can leave a room by may depend on which direction you entered by).

- `base layer` - The tiles of the room
- `object layer` - The objects that populate that room

- `seed` - Every room as a seed INT
- `biome` - Grassland, forest, desert, swamp, etc.
- `exit` - Rooms are nodes connected by exits. Additionally, exits are nodes connected by paths.

- `traffic` - A measure of frequently a room is visited
- `brush-level` - Affects how much brush is generated in a room (how wild it is). Increases slowly over time; decreases when brush is cleared by players.
- `civilization` - Affects generation of structures. Increases with (unique?) player traffic, only decreases at a maxed out decay level.
- `decay` - Affects the state of generated structures. Inversely proportional to (unique?) traffic. Once it maxes out, it will push down the civilization level.