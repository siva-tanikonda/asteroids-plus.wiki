# Genetic Algorithm
We have 30 constants to optimize with the above strategy, which is relatively low, meaning we can use a [genetic algorithm](https://en.wikipedia.org/wiki/Genetic_algorithm) to train the AI.
## Algorithm Setup
Important variables for the AI to function include the following:
- Constant Parameters: What values can the constants take, what are the default values for the constants, what are the separation points of different genes (which are just adjacent sets of constants)
- Thread Count: This algorithm is multithreaded, so define the number of threads to use in the algorithm
- Generation Size: What is the size of each generation of the algorithm?
- Carry-Over Count: What is the maximum number of best individuals we want to carry-over to the new generation of the algorithm
- Inclusion Threshold: What is the minimum STD above the mean do we want an individual to be to carry them over
- Inclusion Limit: What is the maximum STD we want an individual to dominate in the selection function?
- Mutation Rate: What is the rate at which we want the population to mutate
- Game Parameters: How many lives, how many FPS should we get in the game, what wave should we start in, what resolution should the game be?

*You can find the training parameters in lines 7-121 of Training/trainer.js and the parameters for each game in lines 11-31 of Training/tester.js.*

## Training Loop
The training loop is as follows:  
```
Create the first generation of individuals (with random/default values for the constants)
If we haven't reached our training goals:
  Test the current generation (calculate the fitness of each indvidual)
  Analyze the statistics of the results of the generation
  Select/create the new generation of individuals
```
*You can find the training loop on lines 432-491 of the Training/trainer.js file and the code for the creation of the random generation from lines 164-220.*
## Fitness Function
The fitness can be calculated from 3 separate variables:
- Score: The score achieved until the individual dies
- Time: The amount of time the individual survives
- Flee Time: The amount of time the individual spends fleeing
## Selection Function
The selection function goes through the following steps:
```
Create a blank list to store the next generation
Standardize all of the fitness scores
Sort the individuals by decreasing fitness scores
Carry-over individuals who pass the inclusion threshold up to a limit of the carry-over count
Calculate the partition_value of each individual with standardized fitness >= inclusion_threshold
Create the sampling distribution and include individuals who pass the inclusion_threshold
Create new entities by utilizing crossover
return the new generation
```
### Partition Values
First, for each individual (who passes the inclusion threshold, otherwise, their partition value is $0$), we get their partition-value as such:
$$\text{partition value}=[\text{partition exponentiator}]^{\min(\text{fitness std}, \text{inclusion limit})}$$
We then create a probability distribution by assigning the following:
$$\mathbb{P}(\text{Selecting Individual }i)=\frac{\text{partition value of }i}{\sum_{j\in\text{all individuals}}\text{partition value of }j}$$
*Note: This is often referred-to as [Roulette-Wheel Selection](https://www.sciencedirect.com/topics/computer-science/wheel-selection)*
### Crossover
The process of crossover is as such:
```
Pick 2 random individuals using the probability distribution created with the partition values
For each gene:
  Pick one of the two individuals' genes randomly using the partition values
  Copy over the gene
  Randomly check if we should mutate the gene:
    Mutate the gene by some random value
  Randomly check if we should do a shift mutation on the gene:
    Do a shift mutation on the gene by some random value
```
#### Gene Selection
We will pick either the first individual ($0$) or the second individual ($1$) according the following random variable:
$$X\sim\text{Bernoulli}(\frac{\text{partition value of individual }2}{\text{partition value of individual }1 + \text{partition value of individual 2}})$$

*Note: This is often referred-to as [Uniform Crossover](https://en.wikipedia.org/wiki/Crossover_(genetic_algorithm)#Uniform_crossover)*
#### Regular Mutation vs. Shift Mutation
The regular mutation does the following (where $C$ represents the vector of constants that characterize an individual):
$$C_i:=C_ie^X$$
$$X\sim\mathcal{N}(0,\text{mutation STD})$$
The shift mutation does the following (and is generally more rare):
$$C_i:=C_i+X(\text{maximum value of constant }i - \text{minimum value of constant }i)$$
$$X\sim\mathcal{N}(0, \text{shift STD})$$

*You can find the slection process on lines 284-384 of Training/trainer.js.*
## Optimizations
### Mulithreading
This is utilized to achieve a large speed-up on the training, along with increased CPU utilization.

*Note: This is in fact the primary reason Node.js was used, as web JavaScript cannot achieve "true" multithreading.*

*Warning: This is very CPU-intensive depending on how many software threads you spin-up. This is governed by the thread count variable on line 98 of Training/trainer.js*
### Dynamic Mutation
To prevent [premature convergence](https://en.wikipedia.org/wiki/Premature_convergence), the trainer will increase the mutation rate orand decrease it based on how wide the spread of the fitness scores of the previous generation is.

*This is governed by the variables on lines 118-119 of Training/trainer.js.*
### Trial Halting
The trainer progresses to different seeds as we progress in generations. But, sometimes we may have the population perform exceptionally poorly in a specific generation, where this feature will force the next population to try the same seed again instead of progressing.

*This is governed by the variable on line 102 of Training/trainer.js.*