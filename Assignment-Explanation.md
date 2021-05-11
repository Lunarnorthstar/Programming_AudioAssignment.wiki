# What Our Assignment Does
Our assignment functions similarly to an Asteroids game, but not quite a game. There is no score or lose state, it's just for fun. You can move around, push the obstacles, and shoot them.

# What The Controls Are
The arrow keys move the ship, and Space shoots.

# How It Works
The obstacles spawn based on the music, with their size independently fluctuating based on the music during their lifetime, and their color being based on their size. The obstacle Y position is randomized.

Shooting is on a cooldown, indicated by whether or not the player is filled in. If the player is solid white, they can shoot. If they are just an outline, they need more time to reload.