# Question

The goal of this activity is to test how useful ChatBot LLMs are at providing feedback to our teaching.  The difference in this experiment is that I tried teaching a new game that I had never played before, or watched a video on.

# Method
1. Choose a game - Cafe Baras (https://boardgamegeek.com/boardgame/406498/cafe-baras) - includes pdf of ruleset [Rules](https://boardgamegeek.com/filepage/273591/cafe-baras-official-english-rulebook)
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
+1: Problem/Task: "Please evaluate my teach of the game Capa Barras to a group of 3 other people (nobody including myself played the game) and critique my teach of the game.  I used a prompt given to Notebook LM to teach the game, 
+read the rule book, but didn't watch a video or had any experience teaching the game.  Normally, I would watch a video and base it on how someone else teaches the game."

+Here is the response notebook gave for me to follow:
+"To effectively teach the café-building game to a group of gamers, consider the following steps, drawing from the provided rulebook:
+• Overview of the Game: Start by explaining the game's objective: to build the coziest café, make capybara customers happy, and score the most points. +Mention it's for 2-4 players and takes about 30 minutes.
+• Components: Briefly describe the game components: café cards, coin tokens, special guest cards, and counter cards.
+• Setup: Guide the players through the initial setup:
+◦ 	Shuffle the café cards to form a deck and reveal four cards face up as a display.
+◦ 	Shuffle the special guest cards and deal one per player plus one extra face up. Return the rest to the box.
+◦ 	Each player receives seven coins, draws four café cards for their hand, and selects a counter card.
+◦ 	Determine the start player.
+◦ 	Make a supply of coins.
+• Card Anatomy: Explain the dual nature of the café cards:
+◦ 	The top part of the card is something to add to the café. The banner on the top left indicates what kind of addition the card is. It could be +food (Coffee, Tea, Snack, Soup, Sweet, Drink), decor (Rustic, Retro, Modern), or equipment.
+◦ 	The bottom part represents a customer visiting the café. It displays the foods the customer wants and their preferred decor.
+• Gameplay: Describe the actions a player can take on their turn:
+◦	Add a card to your café: Pay the card's cost in coins and add it to the café, forming a horizontal row. Follow any action text on the card.
+◦	Serve a customer: Discard the customer card and gain coins for each desired food that the café provides. Serving a customer that would earn zero coins might be the only option. Decor symbols do not earn coins.
+◦	Refill your hand: Take cards from the display to refill your hand to four cards. Then, refill the display from the deck.
+• Gaining Regulars: Explain how to gain regulars: If the café provides all the foods a customer wants and has at least one instance of the customer’s preferred decor, tuck the card under the counter card to indicate they have become a regular. Regulars score 4 points at the end of the game. Customers without a preferred decor can never become regulars.
+• Special Guests: Explain that at any point during a turn, a player can claim a special guest card if their café meets the desires of the special guest. This is a free action.
+• Game End and Scoring: Explain how the game ends and how to tally scores: The game ends when a player gains their third regular (fourth in a two-player game) or claims the last special guest. Each other player gets one more turn. Tally scores for café cards, regulars, special guests, and remaining coins. +The player with the highest score wins.
+• Example: Walk through a turn or two, demonstrating adding a card to the café and serving a customer.
+• Clarify Rules: Highlight specific rules such as:
+◦ 	If a customer wants two of the same food, one matching symbol is not enough.
+◦ 	Some customers want multiple coffees.
+◦ 	Customers don’t want specific foods from their desired types. For example, a customer that wants a Snack will be happy with any Snack-type food.
+• Q&A: Allow time for questions and answers."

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
- After reviewing the transcript of your Cafe Baras teaching session, I can see that your teaching had both strengths and challenges. You jumped directly into explaining the dual-purpose nature of cards early on, which was effective, but the structure sometimes seemed a bit scattered. There were several moments where rule clarifications came up during play rather than being explained upfront. The teaching appeared somewhat improvised rather than following a structured approach, which led to some confusion but also created a relaxed learning environment where players felt comfortable asking questions.

- ## 1) Improved Teaching Outline
```
[Claude File](https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/blob/main/INDIVIDUAL_FOLDERS/jamie/MY_EXPERIMENT_AI_RESULTS/improved-outline_cafe_baras.md)
```diff
- ## 2) Step-by-Step Document with Reasoning
```
[Claude File](https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/blob/main/INDIVIDUAL_FOLDERS/jamie/MY_EXPERIMENT_AI_RESULTS/teaching-reasoning_cafe_baras.md)
```diff
- ## 3) Comparison of Outlines
```
[Claude File](https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/blob/main/INDIVIDUAL_FOLDERS/jamie/MY_EXPERIMENT_AI_RESULTS/comparison-analysis_cafe_baras.md)
```diff
- ## 4) Final Evaluation and Summary
```
[Claude File](https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/blob/main/INDIVIDUAL_FOLDERS/jamie/MY_EXPERIMENT_AI_RESULTS/final-evaluation_cafe_baras.md)
```diff
- ## 5) Problem-Solving Reflection
```
[Claude File](https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/blob/main/INDIVIDUAL_FOLDERS/jamie/MY_EXPERIMENT_AI_RESULTS/reflection_cafe_baras.md)
```diff
- ## 6) Rating

- Based on the transcript of your actual teaching session for Cafe Baras, and considering that you didn't have your usual preparation method of watching a tutorial video, I would rate your teaching a 6.5/10.

- Rating Justification:

- Strengths (+): You introduced the critical dual-purpose card concept early, maintained an engaging and interactive teaching environment, used physical components effectively to demonstrate concepts, and were responsive to player questions throughout.
- Opportunities (-): Your teaching lacked consistent structure, with some rules explained reactively during play rather than proactively before beginning. There was confusion around scoring, special guest acquisition, and decor functionality that a more systematic explanation could have prevented.

- The 6.5 rating acknowledges your strengths in creating an engaging learning environment and correctly prioritizing the dual-purpose card concept, while recognizing that more systematic rule coverage and clearer explanations of game-end conditions and scoring would have enhanced the learning experience.
- The transcript showed that players were able to play the game and have fun, but several clarification questions throughout gameplay suggest that some core mechanics weren't fully understood from the initial explanation.
```

# Analysis and Reflection

We discussed this teach with the group post game, and one idea of how the teach is complimented by the experience and how certain ideas nomatter how well presented, are not internalized until the experience of using it.

Overall, the feedback provided by the exercise is very interesting, and the process seems very useful as an approach to improve my teaching.  I'm happier with my 7/10 evaluation, and I think the evaluation is fair in retrospect.