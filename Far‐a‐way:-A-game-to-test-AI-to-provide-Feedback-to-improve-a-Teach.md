# Question

The goal of this activity is to test how useful ChatBot LLMs are at providing feedback to our teaching.  The game chosen is notable in that there is a **threshold concept on how the scoring works**.  This concept makes the teaching of the game more challenging.

# Method
1. Choose a game - Faraway (https://boardgamegeek.com/boardgame/385761/faraway) - includes pdf of ruleset [Rules](https://boardgamegeek.com/file/download_redirect/f78672f6215dc701798c7cd980b9ec93a49370fa029b2ead/Faraway-rules-EN.pdf)
2. Start an audio recording device (Android - [Google Recorder](https://recorder.google.com/) provides Transcripts as text file): record teach + questions + play
3. With Claude created a project with:
* Rules as pdf
* Transcript of Full teach, Questions, and Play
4. Prompts (below in results) asking the tool to Evaluate the teaching

# Results

Claude Prompt: 
For Claude Project with Rules, Transcript of everything and Just Teach 

```diff
+ Problem/Task: "Please evaluate my teach of the game Faraway to a group of 5 other people (two of the five had already played the game) and critique my teach of the game"
+ Prompt: Please solve the above promt using the following steps encased in the step numbers:
+ 0) Give your feedback of how I taught the game.
+ 1) Produce an outline of how you would teach the game as a text file.
+ 2) Provide a step-by-step document, explaining your reasoning of why you would teach based on your outline above.
+ 3) Compare your outline to my teach and provide an evaluation of the differences and similarities noting them.
+ 4) Summarize your final evaluation of how well the teach went noting the results from 3 and the questions/misunderstandings seen in the full transcript + of the games progress.
+ 5) Reflect on the problem-solving process and suggest potential improvements.}

-I'll analyze your teaching of Faraway and provide structured feedback.

- 0) Initial Feedback:
- Your teach focused heavily on the mechanical aspects of gameplay but skipped the thematic context and overall goal. 
- While you did cover the core mechanisms, the teaching order made it challenging for players to understand the strategic implications, particularly around scoring. 
- The interactive approach of starting play while teaching helped, but some key concepts like the scoring direction versus play direction remained unclear until late in the game.

- 1) Proposed Teaching Outline: In file [teaching-outline.md](https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/blob/main/INDIVIDUAL_FOLDERS/jamie/MY_EXPERIMENT_AI_TEACH_FEEDBACK/teaching-outline.md)

- 2) Teaching Strategy Reasoning:
- Start with theme and goal to provide context for mechanical decisions
- Introduce core concepts before details to build a framework for understanding
- Show card anatomy early as it's referenced throughout the teach
- Demonstrate turn structure with an example round to reinforce concepts
- Leave detailed scoring explanation until after basic flow is understood
- End with strategic considerations to help players make informed decisions

- 3) Comparison to Your Teach:
- Similarities:
-  Interactive approach using actual gameplay
-  Focus on mechanical execution
-  Progressive revelation of concepts

- Differences:
-  Your teach skipped thematic context
-  Started with hand management before core concepts
-  Delayed explanation of scoring direction vs play direction
-  Less emphasis on resource rarity and strategic implications
-  More reactive to questions rather than structured presentation

- 4) Evaluation Summary:
- The teach was partially successful but had some notable issues:
-   Players showed confusion about scoring direction vs play direction
-   Resource requirements and prerequisites weren't fully understood initially
-   Sanctuary card mechanics required multiple clarifications
-   Players struggled with strategic planning due to unclear scoring implications
-   The game's results (tied scores) suggest players managed to grasp core concepts by game end

- 5) Suggested Improvements:
- Begin with theme and goal to provide context
- Explicitly state the play direction vs scoring direction early
- Use visual aids to demonstrate scoring progression
- Explain resource rarity and its strategic implications upfront
- Provide a clear example of complete round scoring before starting
- Create a quick reference guide for quest types and scoring conditions
- Consider teaching scoring system before starting actual play
- Use pre-arranged hands for first round to demonstrate key concepts

- The teach succeeded in getting players through the game but could be more effective with a more structured approach 
- focusing on strategic understanding rather than just mechanical execution. The frequency of clarifying questions during 
- play suggests that some core concepts could have been explained more clearly upfront.

+ Assuming the game has to be experienced due to the challenging concept of scoring from right to left (which is a hard concept to understand) 
+ can you update your outline such that more people will understand this key idea without having to experience it.

- File created is [teaching-outline (1).md](https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/blob/main/INDIVIDUAL_FOLDERS/jamie/MY_EXPERIMENT_AI_TEACH_FEEDBACK/teaching-outline (1).md)

+ Can you rate how well I taught this game based on the transcript and suggest what I should do the next time I teach this.

- I'll analyze your teaching performance based on the transcript and provide structured feedback.

- Rating: 6/10 - Functional but with significant room for improvement

- Strengths demonstrated in transcript:
- 1. Interactive approach - You got players involved quickly
- 2. Patient with questions - You consistently answered player queries
- 3. Supportive tone - You reassured players when they made mistakes
- 4. Real-time corrections - You allowed players to adjust moves when they misunderstood rules

- Areas that needed improvement:
- 1. Structure - Your teach was reactive rather than proactive, leading to scattered information delivery
- 2. Scoring explanation - The critical right-to-left scoring mechanism wasn't clear until late in the game
- 3. Theme omission - You explicitly skipped the theme ("first two pages are literally about the world and I decided to leave that out")
- 4. Strategic context - Players didn't understand the importance of their choices until after making them

- Evidence of confusion from transcript:
- 1. Multiple players expressed uncertainty about scoring:
-   "I have no idea what this card does"
-   "I don't think I have like any points here"
-   "My dyslexic brain reversed all this"

- 2. Resource understanding issues:
-   "Does the color matter for that?"
-    "Oh, the color doesn't matter for that?"

- 3. Sanctuary card confusion:
-    Multiple discussions about how many cards to draw
-    Uncertainty about when they could be played

- Recommendations for next teach:

- 1. Pre-game Setup:
- Prepare a sample 3-4 card tableau for scoring demonstration
- Have reference cards ready for resource frequency
- Keep your theme introduction very brief but don't skip it entirely

- 2. Structure Your Teach:
- Start with the game's goal
- Demo scoring with pre-set cards before any gameplay
- Use consistent directional language ("journey forward, score backward")
- Show a complete round with sample hands before real play begins

- 3. Visual Aids:
- Lay out cards in a clear line while teaching
- Use arrows or gestures to show play direction vs scoring direction
- Keep sample resource combinations visible during early rounds

- 4. Practice Phrases:
- "We're building our journey from left to right"
- "When we look back at our journey, we'll score right to left"
- "Earlier cards can help later cards score, but not the other way around"

- 5. Early Game Support:
- Narrate the first few turns' implications
- Point out scoring opportunities as they arise
- Highlight resource frequency importance early

- Key Quote from Transcript:
- "You will understand it the second time you play, first time it's a disaster."
- While this proved true, your goal should be to minimize the "disaster" feeling of the first play.

- Your teach wasn't bad - players completed the game and some even tied for the win. However, you can make it significantly clearer by implementing these - changes. The key is to front-load the critical scoring concept while keeping the early rounds more guided.

- This is evidenced by this player quote near the end:
- "Now, I realize the beginning. So... yeah, yeah. Sometimes 16... You said 16? Yes. Well done."
- Players eventually understood, but earlier comprehension would have led to more strategic play throughout.

```

# Analysis and Reflection

I found the feedback from the session very interesting.  In particular, I like the example that Claude suggested, and I will try this entire process again with a different group to see if it works.

Overall, the feedback provided by the exercise is very interesting, and the process seems very useful as an approach to improve my teaching.  I'm disappointed with my 6/10 evaluation, but I think the evaluation is fair in retrospect.