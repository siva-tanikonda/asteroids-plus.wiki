# Strategy
The AI is a heuristic that relies on 30 constants that are trained by a genetic algorithm.  

*Note: All distances calculated are based on the shortest distance among all possible wraps*
## Danger Calculation
This is the backbone of the AI, and it gives each danger (asteroid, saucer, or saucer bullet) a non-negative "danger value" that takes into account the following (we will define $\vec{r}$ as the vector from the player ship to the danger):
* Distance between danger and player 
* Projection of the danger velocity onto $\vec{r}$
* Projection of the player velocity onto $-\vec{r}$
* Projection of the player ship angle onto $-\vec{r}$

*To see the specifics of this calculations, go to lines 140-171 of the Scripts/ai.js file*
## Fleeing
If there is an object on the screen with danger value $\geq 1$, then we do the following actions:
### Flee Values
We first calculate the flee values, which are vectors to the left, right, front, and back of the current direction of our ship that tell us how much we "need" to move in certain directions. To start, we first calculate a "directional danger" for each danger (this is just $\text{danger level}\times(-\vec{r})$). Then, we add this vector (multiplied and exponentiated by some constants) to scalars that represent how much danger is in each direction relative to the player. The behaviors covered are the following:
* If there is a danger to the sides, then turn the opposite direction
* If there is a danger from the back, then accelerate
* If there is a danger coming-up ahead, don't accelerate
### Nudge Values
While the above will allow us to move left, move right, and accelerate in a useful way, there are some maneuvers we cannot program into the above system (ex. moving forward may be more advantageous instead of turning to the left when we have a danger coming in from the right). These will be distinguished from the flee-values because if we are told to move forward as a result of a nudge, it doesn't necessarily mean that there is a danger behind the player. The behaviors covered are the following:
* If there is a danger ahead, turn either to the left or the right
* If there is a danger from the back, turn either to the left or the right
* If there is a danger from the left or right, accelerate
### Action
The decisions will be as follows:
* If the flee-left value + the nudge-left value is $\geq 1$ and the flee-right value is $<1$, then turn left
* If the flee-right value + the nudge-right value is $\geq 1$ and the flee-left value is $<1$, then turn left
* If the flee-forward value + the nudge-forward value is $\geq 1$ and the flee-back value is $<1$, then accelerate

*To see the specifics of the fleeing process, look at lines 197-227 of Scripts/ai.js for the flee-value calculation and look at lines 229-248 for the action itself*
## Aiming
If the largest danger has a danger-value $<1$, then the AI calculates the target (saucer or asteroid) that will require the minimum amount of rotation to destroy, and "marks" it for destruction, and the AI will turn towards that object until it is destroyed or out-of-range

*To see the specifics of this process, you can look to lines 410-474 of Scripts/ai.js*

## Firing
This part of the AI is not dependent on any constants, and we assume all targets are circular (as it is too computationally intesive for the AI to perform polygon-perfect collision). Whether we are fleeing or aiming, we still take the following actions to decide if we should shoot a target or not:
* Look at the first object we should hit if we shoot right now (and if we can't hit anything, then do nothing)
  * Check if attempting to shoot this object could inadvertently destroy another asteroid we didn't want to destroy
  * If we have shot an entity marked by aim, then unmark that target so we can pick a different target to aim later
* If we found a target that we can hit, then press the shoot button

*Note: We will assume targets move at a constant velocity (which is technically true, except for the fact that saucers sometimes change directions) and that targets are circular, so checking collisions is a simple use of the quadratic formula.*

*To find the quadratic formula part of the collision, you can look to lines 250-268 of Scripts/ai.js. To find the code to check if a bullet will hit a target, you can look to lines 314-336. To find the collateral damage code, you can look to lines 338-345. And, to find the general shooting logic code, look to lines 365-392.*
## Optimizations
### Targeting Radius
There is a constant that states that we shouldn't shoot a medium-large asteroid if it will be destroyed close to our current position, because the splitting of the asteroid is unpredictable, and it is possible that the splitting will destroy our ship.  

*This is a small addition on line 331 of Scripts/ai.js*
### Clutter Management
If many asteroids are on the screen, it naturally makes it harder for the AI to take evasive maneuvers, so there are two constants that will establish a limit on the number of asteroids we want on the screen at any given time, and the AI won't shoot an asteroid if the asteroid will split and violate this limit.

*This is a small function on lines 347-363 of Scripts/ai.js*
### Saucer Evasion
This is a singular constant that says that the ship should move at a certain velocity at all times when a saucer is on the screen, and this is meant to exploit the fact that the saucer shoots in a direct line to the player's current position and that the bullet is very small.

*This is a small conditional statement on lines 416-417 of Scripts/ai.js*