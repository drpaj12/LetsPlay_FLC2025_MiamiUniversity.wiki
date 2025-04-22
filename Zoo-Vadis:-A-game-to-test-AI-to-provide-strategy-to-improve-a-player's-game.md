# Question

This activity aims to test how useful ChatBot LLMs are at providing feedback on a game strategy.  Strategy (a.k.a. how to win or succeed) is a level beyond understanding the game or system, and in our teaching, relates to how to do something well.  Note that the LLM is being used here as a first aspect of strategy, when in reality, improvement is slow with repetition. 

# Method
1. Choose a game - Zoo Vadis (https://boardgamegeek.com/boardgame/368061/zoo-vadis) - includes pdf of ruleset [Rules](https://boardgamegeek.com/filepage/258665/zoo-vadis-rules)
2. Teach all the players at the table the game and give them a faction to play.
3. With an LLM that has:
* Rules as PDF - converted to TXT below by an LLM
* Transcript of Full teach, Questions, and Play,
ask it with the following prompt below
4. Play Game, attempting to use LLM's strategic suggestions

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

+ 0) Rules summary from Claude LLM = 
+ # ZOO VADIS - RULES SUMMARY

+ ## OBJECTIVE
+ Earn laurels as you navigate your animals into the Star Exhibit. The game ends when all spaces in the Star Exhibit are filled. The player with the most + laurels wins and becomes Zoo Mascot, but your laurels are worth nothing unless at least one of your animals reaches the Star Exhibit.

+ ## SETUP
+ 1. Place the board in the center with the side matching your player count
+ 2. Place peacock figures on spaces matching your player count
+ 3. Place "I" laurel tokens beside the board; mix other laurels in the cloth bag
+ 4. Draw and place one laurel token face-up on each designated space
+ 5. Stack the Zoo Keeper token on the laurel below the Star Exhibit
+ 6. Each player selects a species and takes the screen, 2 ability tiles, and 6 animal figures
+ 7. Each player takes two "I" laurel tokens
+ 8. The player who most recently visited a zoo goes first

+ ## GAMEPLAY
+ On your turn, take ONE of these actions:
+ 1. Add an animal to the zoo
+ 2. Advance one of your animals
+ 3. Advance a peacock
+ 4. Move the Zoo Keeper

+ ### ADD AN ANIMAL TO THE ZOO
+ Take an animal from your supply and place it on any open space in one of the four exhibits at the bottom of the board.

+ ### ADVANCE ONE OF YOUR ANIMALS
+ Move one of your animals from one exhibit up a path to the next exhibit. You can only do this if:
+ - You have majority support (votes) from the exhibit you're leaving, OR
+ - The Zoo Keeper is on the path you want to advance along

+ #### Voting
+ - Each animal in an exhibit gets one vote
+ - You automatically get votes from your own animals
+ - Other players may offer or withhold their votes
+ - Peacocks can be bribed for votes with laurel tokens (minimum value "II")
+ - Vote requirements: 2 votes for 3-space exhibits, 3 votes for 5-space exhibits, 4 votes for 7-space exhibits

+ #### Collecting Laurels
+ - When moving an animal along a path, collect the laurel token there
+ - Replace it with a new token from the bag
+ - Players who give supporting votes earn "I" laurel tokens (if available)

+ ### ADVANCE A PEACOCK
+ Move a peacock from one exhibit up a path to the next exhibit.
+ - Peacocks don't need votes to advance
+ - You earn a "I" laurel token when you move a peacock
+ - Peacocks never collect laurel tokens
+ - Peacocks can enter the Star Exhibit

+ ### MOVE THE ZOO KEEPER
+ Move the Zoo Keeper to any other laurel token on the board.
+ - Animals can advance along a path with the Zoo Keeper without needing votes
+ - The Zoo Keeper covers the laurel token (animal doesn't collect it when passing)

+ ### SPECIAL LAUREL TOKENS
+ - Peacock Laurel (II): Advance a peacock as a bonus action
+ - Zoo Keeper Laurel (II): Move the Zoo Keeper as a bonus action
+ - Ability Laurel (II): Recover one of your used ability tiles

+ ## MAKING DEALS
+ - Players can trade laurels, promises of votes, or other in-game actions
+ - Promises within the same turn must be kept
+ - All other promises can be broken or kept at player's discretion
+ - Negotiations are allowed between any players at any time

+ ## ANIMAL ABILITIES
+ Each species has two unique ability tiles:
+ - You can't use your ability on yourself, only to help other players
+ - After using an ability tile, remove it from your screen
+ - You receive "I" laurel tokens (0-2) when your ability is used
+ - Special ability laurel tokens let you recover a used ability

+ ## SPECIES OVERVIEW AND STRATEGIES

+ ### HYENA
+ **Ability**: Allow an additional action to move the Zoo Keeper
+ **Strategy**: Help other players by offering them flexibility with Zoo Keeper movement, potentially allowing multiple animals to advance without votes + in a single turn. Use this to negotiate favorable deals.

+ ### TIGER
+ **Ability**: Allow an animal moving over the Zoo Keeper to collect the laurel
+ **Strategy**: Maximize the value of laurel tokens by helping players collect tokens that would otherwise be covered by the Zoo Keeper. Position yourself to negotiate when valuable laurels are covered.

+ ### MARMOSET
+ **Ability**: Allow a moving animal to collect a different laurel token from the board
+ **Strategy**: Help players target high-value laurels anywhere on the board. Watch the board for valuable laurels and offer your ability when they appear, demanding good compensation.

+ ### CROCODILE
+ **Ability**: Allow an animal to advance again after it enters a 1-space exhibit
+ **Strategy**: Help players advance quickly through the zoo by offering double movement. This powerful ability can help negotiate favorable positions and deals, especially for players looking to reach the Star Exhibit quickly.

+ ### IBIS
+ **Ability**: Allow a moving animal to enter a full exhibit
+ **Strategy**: Help players bypass bottlenecks by letting them enter full exhibits. This becomes increasingly valuable later in the game when exhibits fill up and movement becomes restricted.

+ ### ARMADILLO
+ **Ability**: Allow an animal to advance through a tunnel without majority support
+ **Strategy**: Offer players shortcuts through tunnels even when they don't have the votes. This can be particularly powerful for bypassing exhibits where gaining votes would be difficult.

+ ### RHINO
+ **Ability**: Allow a moving animal to move any second animal with it
+ **Strategy**: Help move two animals at once, which can be valuable for repositioning key animals. This ability can be used both to help others and to advance your own animals alongside others.

+ ## GAME END AND WINNING
+ The game ends immediately when all spaces in the Star Exhibit are filled.
+ - Only players with at least one animal in the Star Exhibit can win
+ - The player with the most laurels wins
+ - In case of a tie, the tied player who reached the Star Exhibit first wins

+ ## CLASSIC/BEGINNER VARIANT
+ - Play without animal ability tiles
+ - Treat ability laurel tokens as regular "II" laurel tokens
+ - Still use peacocks to tailor the board to player count

+ 1)

```

# Results from each LLM and related faction

We repeated this 3 times in a five-player (3 new players and two who had played), six-player (one new player), and five-player game (one new player).  We used Google Notebook, Claude, and ChatGPT depending on the player, and for each game, the faction and the first player changed. 

What we observed is that the strategy was helpful in playing out the game with some obvious choices and somewhat faction-focused ideas based on player order.   Here are the responses generated for the first game:
* 1st Player as the Marmosets using Claude (https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/wiki/Marmosets)
* 2nd Player as the Rhinos using ChatGPT (https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/wiki/Armadillos)
* 3rd Player (winner) as the Crocodiles (https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/wiki/Crocodiles)
* 4th Player as the Tigers using Google Notebook (https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/wiki/Tigers)
* 5th Player as the Armadillos using ChatGPT, but missing the prompt above, so the LLM was making up rules and ideas

Game 2 (Six Player)
* 1st Player as the Armadillo using ChatGPT (https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/wiki/g2_Armadillo)
* 2nd Player (winner) as the Marmosets using ChatGPT (https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/wiki/g2_Marmosets)
* 3rd Player as the Ibis using Google Notebook (https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/wiki/g2_Ibis)
* 4th Player as the Rhinos
* 5th Player as the Hyenas
* 6th Players as the Crocodiles using Claude (https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/wiki/g2_Crocodiles)

Game 3 (Five Players)
* 1st Player as the Marmosets
* 2nd Player as the Rhinos
* 3rd Player as the Ibis using Claude (https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/wiki/g3_Ibis)
* 4th Player as the Tiger using ChatGPH (https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/wiki/g3_Tiger)
* 5th Player (winner) as the Hyenas using ChatGPT (https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/wiki/g3_Hyennas)

# Discussion of what happened in the game and the LLM strategy

With the idea that the game is a dynamic game that is not zero-sum, learning negotiation and success is very hard.  In all 4 cases, the advice provided is good, but sits on the somewhat generic side.  Also, the amount of text in each case makes some of the prescribed suggestions hard to follow.  However, the approach to understanding how an LLM can help with deeper skills seems to be applicable.  The conclusion is that for tasks, a deeper conversation that went back and forth would provide better results, but this is not always doable in a real-time game like Zoo-vadis.

Some of the ideas such as "control the narrative" or "Talk constantly: Say things like, “I can move your animal and help mine move with it.”" are fascinating in that they are suggestions of behavior, which is a further level above strategy.  Our winner in all three games was amicable in almost all negotiations, but this wasn't mentioned as a strategic approach and was just in the nature of the player.

# Analysis and Reflection

The reality of this experiment is that it was fascinating.  This was our first attempt at not using LLMs to teach the basics of a game (the system and rules), but the strategy was to do well.  After this first attempt, we might argue that what needs to be thought out better is how to refine the information provided and create it as a growth plan, as opposed to all the information at once.
