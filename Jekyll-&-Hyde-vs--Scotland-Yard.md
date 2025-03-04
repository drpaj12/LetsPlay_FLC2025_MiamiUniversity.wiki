# Question

The goal of this activity is to test how useful ChatBot LLMs are at providing feedback to our teaching.  The difference in this experiment is that I tried teaching a new game that I had never played before, or watched a video on.

# Method
1. Choose a game - Cafe Baras (https://boardgamegeek.com/boardgame/377793/jekyll-and-hyde-vs-scotland-yard) - includes pdf of ruleset [Rules](https://boardgamegeek.com/filepage/264997/official-english-rule)
2. Learn to teach the game by reading the rulebook and suggesting a prompt to Google Notebook on preparing on how to teach the game.
2. Start an audio recording device (Android - [Google Recorder](https://recorder.google.com/) provides Transcripts as text file): record teach + questions + play
3. With Claude created a project with:
* Rules as pdf
* Transcript of Full teach, Questions, and Play
4. Prompts (below in results) asking the tool to Evaluate the teaching of this game

# Results

Claude Prompt: 
For Claude Project with Rules, Transcript of everything and Just Teach 

```diff
+ 1: Problem/Task: "Please evaluate my teach of the game Jekyll & Hyde vs Scotland Yard to one other person (nobody including myself played the game) and +critique my teach of the game.  I used a prompt given to Notebook LM to teach the game, 
+read the rule book, but didn't watch a video or had any experience teaching the game.  Normally, I would watch a video and base it on how someone else +teaches the game.  I am somewhat familiar with coop tricktaking."

+Here is the response notebook gave for me to follow:
+"Here's a suggested approach to teaching "Jekyll & Hyde vs. Scotland Yard" to a group of gamers, based on the rulebook. This is structured to gradually +introduce the game's concepts and mechanics:
+•Start with the Game's Story and Objective:
+◦	Briefly introduce the theme: Dr. Jekyll trying to maintain balance with his evil side, Mr. Hyde, while evading Scotland Yard.
+◦	Emphasise that it is a cooperative game for two players. The players win or lose together.
+◦	Explain the players' objective: to reach the last position of the track by the end of the second round of each chapter.
+•Game Components:
+◦	Show the different components: Game board, Chapter cards, Character cards (Jekyll & Hyde), Playing cards, Turn order token, and Color rank +tokens.
+•Chapter Overview:
+◦	Explain that the game is divided into chapters, each with unique rules. Chapters 1-3 serve as tutorials, Chapter 4 is the standard game, and +Chapters 5-10 are variants.
+◦	Point out that each chapter is played over two rounds.
+◦	Mention the score tracker for recording progress. It can be downloaded from the website.
+•Chapter Setup (example from the rules):
+◦	One player takes the Jekyll character card, the other Hyde.
+◦	Place the game board in the centre.
+◦	Display two chapter cards for the current chapter, and read the story and chapter rules aloud.
+◦	Place the Jekyll & Hyde and Scotland Yard pawns on their starting positions as indicated by the Chapter Card.
+◦	Flip the Turn Order token to a random side.
+◦	Place the playing cards and colour tokens to the side of the board.
+•Playing a Round:
+◦	Explain the three phases: Day, Night, and End of Round.
+•Day Phase:
+◦	Players can discuss strategy freely before cards are dealt.
+◦	Once dealing begins, communication is restricted.
+◦	Each player is dealt 12 cards after shuffling the deck of 28 cards. The remaining cards form the Reserve.
+◦	Players secretly select and give 4 cards (including all 8s) to create the City Deck.
+•Night Phase:
+◦	The City Deck is shuffled and placed face down.
+◦	The top card of the City Deck is revealed as the opening card.
+◦	Players, following the turn order, play a card face up.
+◦	Explain the rules for which cards can be played: Players must follow the opening card's colour if possible, or play a potion. If the opening card +is a potion, any card can be played. The first colour card played determines the trick's opening colour.
+◦	The highest card of the highest colour rank wins the trick. The City wins if it plays the highest card of the highest colour rank.
+◦	The winner of the trick leads the next trick. The City always plays the top card of the City Deck.
+◦	Players can review previous tricks but not the Reserve, City Deck, or each other's hand.
+•Colour Ranks:
+◦	Colours are not initially ranked.
+◦	As cards are played, the first colour gets the lowest rank, the second the middle, and the third the highest.
+•Potion Cards and Reactions:
+◦	Explain that when a potion and a colour card are played one after the other, it triggers a Reaction.
+◦	Players can communicate to decide how to resolve the Reaction. The effect depends on the colour of the card.
+◦	The player who resolves the effect does so for themselves, even if the City triggered the Reaction. Resolving the effect is mandatory.
+◦	A Potion Card is considered to have the same colour as the colour card in the Reaction. Potions win ties. Only one Reaction can occur per trick.
+◦	Provide examples of Reaction effects:
+▪Ruse: One player takes the City's last trick.
+▪Manipulation: Players rearrange the colour tokens.
+▪Fear: One player exchanges the top card from the City Deck with a card from their hand.
+•End of Round Phase:
+◦	Players count their tricks (ignore the City's tricks).
+◦	The player who won the fewest tricks moves the Jekyll & Hyde pawn forward.
+◦	In early chapters, additional rules apply (e.g., moving the pawn for each 8 card).
+◦	If the Jekyll & Hyde pawn reaches the last position in the first round, play a second round.
+◦	Flip the Turn Order token and begin the second round.
+•End of Chapter:
+◦	Players succeed if the Jekyll & Hyde pawn is on the last position of the track after the second round.
+◦	Players are defeated under certain conditions:
+		▪The Jekyll & Hyde pawn moves beyond the last position.
+		▪The Scotland Yard pawn reaches the Jekyll & Hyde pawn.
+		▪The Jekyll & Hyde pawn is not on the last position after the second round.
+◦Record the outcome on the score tracker.
+•Communication Rules:
+◦	Reiterate the communication rules for the Day and Night phases.
+•Start with Chapter 1:
+◦	Begin teaching with Chapter 1 to gradually introduce the rules.

+By structuring the teaching in this way, you'll introduce the game's concepts incrementally, making it easier for new players to grasp the mechanics and enjoy the experience."

+2: Prompt: Please solve the above promt using the following steps encased in the step numbers:
+0) Give your feedback of how I taught the game.
+1) Produce an outline of how you would teach the game as a text file that might be better given how I followed the plan - highlight what would be key to emphasize.
+2) Provide a step-by-step document, explaining your reasoning of why you would teach based on your outline above.
+3) Compare your outline to my teach and provide an evaluation of the differences and similarities noting them.
+4) Summarize your final evaluation of how well the teach went noting the results from 3 and the questions/misunderstandings seen in the full transcript of the games progress.
+5) Reflect on the problem-solving process and suggest potential improvements.
+6) Rate the teach on a scale of 10

-I'll evaluate your teaching of the Cafe Baras game and provide a comprehensive analysis.

- ## 0) Feedback on Your Teaching Approach
- Your teaching of Jekyll & Hyde showed an understanding of the game's core concepts, but the presentation lacked structure and clarity. While you successfully communicated the objective (moving Jekyll & Hyde to the final space), your explanation of game mechanics was somewhat disorganized. You often jumped between concepts before fully explaining them, which created some confusion for your partner.

- The strongest elements of your teaching were:
- Starting with Chapter 1 as a tutorial approach
- Emphasizing the critical "exact landing" victory condition
- Demonstrating the mechanics through play

- Areas that needed improvement included:
- Clearer explanation of the color ranking system before beginning play
- More structured introduction of the potion cards and their reactions
- Better explanation of the turn order and trick-winning conditions

- ## 1) Improved Teaching Outline
```
[Claude File](https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/blob/main/INDIVIDUAL_FOLDERS/jamie/MY_EXPERIMENT_AI_RESULTS/improved-outline_jekyll.md)
```diff
- ## 2) Step-by-Step Document with Reasoning
```
[Claude File](https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/blob/main/INDIVIDUAL_FOLDERS/jamie/MY_EXPERIMENT_AI_RESULTS/teaching-reasoning_jekyll.md)
```diff
- ## 3) Comparison of Outlines
```
[Claude File](https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/blob/main/INDIVIDUAL_FOLDERS/jamie/MY_EXPERIMENT_AI_RESULTS/comparison-analysis_jekyll.md)
```diff
- ## 4) Final Evaluation and Summary
```
[Claude File](https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/blob/main/INDIVIDUAL_FOLDERS/jamie/MY_EXPERIMENT_AI_RESULTS/final-evaluation_jekyll.md)
```diff
- ## 5) Problem-Solving Reflection
```
[Claude File](https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/blob/main/INDIVIDUAL_FOLDERS/jamie/MY_EXPERIMENT_AI_RESULTS/reflection_jekyll.md)
```diff
- ## 6) Rating

- Teaching Rating: 6/10
-Your teaching successfully conveyed enough information for your partner to play and eventually enjoy the game, but the organization and clarity could have been significantly improved. The game's complexity requires a more structured approach to teaching than what was provided. However, your patience and willingness to clarify points during play helped overcome the initial explanation's shortcomings.
```

# Analysis and Reflection

There were ideas in the game that I was not clear on, and the AI clearly identified these (the turn-order).  I note that we played and had fun, but I think the 6/10 rating is justified.