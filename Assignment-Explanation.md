# What Our Assignment Does
Our assignment uses data from the music to spawn dynamically changing obstacles. You can move around, push the obstacles, and shoot them.

# What The Controls Are
The arrow keys move the ship, and Space shoots. P pauses and unpauses the music.

# How It Works
The obstacles spawn based on the music, with their size independently fluctuating based on the music during their lifetime, and their color being based on their size. The obstacle Y position is randomized.

Shooting is on a cooldown, indicated by whether or not the player is filled in. If the player is solid white, they can shoot. If they are just an outline, they need more time to reload.