# Question

The goal of this activity is to test how useful ChatBot LLMs are at providing feedback on a game strategy.  Strategy (a.k.a. how to win or succeed) is a level beyond understanding the game or system, and in our teaching, relates to how to do something well.  Note that the LLM is being used here as a first aspect of strategy, when in reality, improvement is slow with repetition. 

# Method
1. Choose a game - Zoo Vadis (https://boardgamegeek.com/boardgame/368061/zoo-vadis) - includes pdf of ruleset [Rules](https://boardgamegeek.com/filepage/258665/zoo-vadis-rules)
2. Teach all the players at the table the game and give them a faction to play.
3. With an LLM that has:
* Rules as pdf - converted to txt below by an LLM
* Transcript of Full teach, Questions, and Play
ask it to with the following prompt below:

# Prompt

Claude Prompt: 
For Claude (or an LLM of your choice) with Rules, and as 

```diff
+ Problem/Task: "Please provide me with a strategy to approach the game with given that I am the XXX in Zoo Vadis and am playing YYY of 7 players"
+ Prompt: Please solve the above prompt using the following steps encased in the step numbers:
+ 0) I have provided the rule set in step 0 as summarized by a Claude LLM with basic strategies for each of the factions
+ 1) Provide a basic strategy for me where you can ask additional questions.
+ 2) Explain how I should use my faction's ability to maximize my gains.
+ 3) Produce some heuristics I should use to make my decisions for the faction I am playing as.
+ 4) Provide a step-by-step document explaining your reasoning for why I should play the way you are suggesting.
+ 5) Provide me with some wild swing-like moves I might need to do if I'm having problems.
+ 6) Can you predict where I will finish in the game ranking?  This should be a number 1 through 7 with a confidence value.
```



# Analysis and Reflection

