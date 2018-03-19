# Thoughts/Ideas/Plans

## World/Room Generation
The basic idea is that the world will be generated first - unchanging base data for every room (`biome` or similar). Then there are secondary data points like:
- `brush-coverage` - Affects how much brush is generated in a room (how wild it is). Increases slowly over time; decreases when brush is cleared by players.
- `civilization` - Affects generation of structures. Increases with player traffic, only decreases at a maxed out `decay` level.
- `decay` - Affects the state of generated structures. Inversely proportional to traffic. Once it maxes out, it will push down the civilization level.

## DB Structure
rooms
*   id,
*   x_pos,
*   y_pos,
*   ...
*   room information
*   ...

items
*   id,
*   name,
*   ...
*   item information
*   ...

users
*   id,
*   username,
*   pasword_hash,
*   salt,
*   created_at,

user_details
*   user_id,
*   current_room_id,
*   ...
*   user stats
*   ...

inventory_details
*   user_id,
*   item_id,
*   quantity