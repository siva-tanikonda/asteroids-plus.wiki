# Game
## Description
This game is meant to be a remake of the old Atari arcade game "Asteroids" with a few changes/improvements (a different level progression system, different entity movement/shooting parameters, polygon-perfect collision, and dynamic resolution)
* The Player: The player is a triangular spaceship with a limited number of lives and the following controls:
  * A or Left Arrow - Turn Left
  * D or Right Arrow - Turn Right
  * W or Up Arrow - Accelerate
  * SpaceBar - Shoot a bullet
  * S or Down Arrow - Teleport (AI doesn't have access to this ability, as it is too unpredictable)
  * Escape - Pause (AI doesn't have access to this ability)
* Objective: Destroy as many asteroids as possible before running out of lives
* Dangers:
  * Asteroids: If the player gets hit by an asteroid they lose a life
  * Saucers: At any moment in the game, there can be at most one enemy saucer that can shoot bullets at the player and collide with the palyer (both which will make the player lose a life)
    * The saucer also sometimes changes directions
  * Wave Progression: You start the game at wave 1, but every time you destroy all the asteroids on the screen, the wave increases by 1, and this causes the following changes:
    * More asteroids appear on the screen
    * All dangers move faster
    * Saucers change directions faster, shoot faster, and the saucer bullets are faster
* Extra:
  * At every 10,000 points, the player gets an extra life
## Challenges for AI
* Acceleration: The player accelerates very quickly, and there are no breaks on the ship
* Rotation Speed: The player ship rotation speed is not fast
* Obstacles: Obstacles on the screen move at a constant velocity (with the saucers sometimes changing directions) and require maneuverability to escape
* Saucer: This entity is likely the most dangerous danger on the screen, as it can change directions and shoots bullets directly at the player
* Wrapping: The objects in this game (including the player) wrap around the screen when going out-of-bounds
