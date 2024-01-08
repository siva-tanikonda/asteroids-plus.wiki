# Conclusion
## Training Results
After training the AI for around 150 generations while switching parameters throughout, I found that the following set of constants (after some manual tweaking of a few constants) works rather well empirically:
    
    [ 2, 1291.145791273453, 32.23526585564162, 1, 111.09537111091456, 1, 94.3496383832352, 1, 0.14892791990652504, 2, 0.1, 2, 0, 2, 0.45032563356067007, 1, 0.574957150858413, 2, 0.21534787885974632, 1, 1.339729100705285, 1, 0.033932958332917984, 2, 0.90315100413843, 2, 100, 5, 10, 1 ];

*This is the same set of constants used in the website AI, and is present in line 15 of [Scripts/main.js](https://github.com/siva-tanikonda/asteroids-ai/blob/main/Scripts/main.js).*

Utilizing the evaluator in [Training/evaluator.js](https://github.com/siva-tanikonda/asteroids-ai/blob/main/Training/evaluator.js), we get the following statistics for this AI's performance on 1000 different seeds of the testing environment:

    

## Final Remarks
The results from the training is a rather effective AI, but from observing where the AI fails, it is apparent that certain scenarios aren't able to be properly responded to under the current model of the AI, so there are definitely other additions that can be made to improve the AI's efficacy. With that said, feel free to leave any feedback/suggestions for the project.