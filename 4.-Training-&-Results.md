# Training & Results
## Training Progress
The game is run with the settings as described in the *Testing/tester.js* file
Here is how the training was carried-out (results and progress at each generation can be found in *Training/Saves/Save1*):
```
Phase 1 (Seed: 404): flee_weight = -1
                     trial_count = 1
                     generations = 85
Phase 2 (Seed: 2048): flee_weight = 0
                      trial_count = 1
                      generations = 65
Phase 3 (Seed: 7777): flee_weight = 0
                      trial_count = 3
                      generations = 10
```

*Note: All variables not included above are the same as the ones in Training/trainer.js and Training/tester.js. The reason for the flee_weight variable is because in earlier training attempts, the AI would prematurely converge to a strategy where it would keep spinning (this is viable early-game because the game starts-off easy). The seeds are just numbers I chose arbitrarily.*
## Results
The game is tested under the same tester conditions in the *Training/tester.js* file, but with 3 lives.  
The following results are produced by the individual characterized in *Training/Saves/Save1/best_fitness.json*:
```
Median Fitness - 7275
Mean Fitness - 7250
STD Fitness - 1937.0596273734063
Min Fitness - 3700
Max Fitness - 12600
```
*To find the code for the evaluator that calculated these results, look to Training/evaluator.js.*
## Conclusion
This AI performs quite well for just being a heuristic, and there are likely many improvements that can be made to both the training methodology and strategy. Please feel free to suggest improvements/features for the project if you have any.