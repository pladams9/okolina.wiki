users

    id,
    username,
    pasword_hash,
    password_salt,
    created_at

user_details

    user_id,
    current_room_id,
    ...
    other user stats
    ...

rooms

    id,
    x_pos,
    y_pos,
    seed,
    biome,
    traffic_level,
    brush_level,
    civilization_level,
    decay_level

items

    id,
    name,
    ...
    other item information
    ...

inventory_details

    user_id,
    item_id,
    quantity