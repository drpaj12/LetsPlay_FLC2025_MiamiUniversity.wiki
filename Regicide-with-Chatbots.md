You need a deck of cards (52 cards with Jokers) to play regicide for this activity.  The goal of this is to better understand what an AI chatbot can accomplish in playing a game.  One of the key insights is that the chatbot needs to be prompted (improving the prompts) such that it can play.  Consider the same when you are teaching a student to do something.  The process of interaction gives you insights into the skill and how better or worse instructions can lead to different results.   

### Follow these steps:
1. Here are the rules to regicide as a txt file: [here](https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/blob/main/INDIVIDUAL_FOLDERS/jamie/REGICIDE_with_CHATBOTS/rules_in_text.txt)
2. Learn to play the game—start solo, but assume you will play with two players (you and the chatbot).
3. Play the game solo
4. Now that you understand the game, set up a 2-player game (or 3 or 4) where one of the players will be an LLM chatbot
5. Open your chatbot of choice:
      * Gemini - Tried with Gemini, but as of Sept. 17, 2024, it makes lots of errors
      * Claude - Played well as of Sept. 17, 2024.  Sometimes, it gets confused with any player who can take an action but follows most other rules.
      * ChatGPT - untested by Peter
6. Download [prompt](https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/blob/main/INDIVIDUAL_FOLDERS/jamie/REGICIDE_with_CHATBOTS/prompts.txt).  This is a text file that includes three prompts separated by "-------------------."  The first prompt is used to teach the chatbot the game and note the game state at the bottom - this is the portion you will modify to represent the game state to the AI.  One of the key ideas with the prompt is that it represents the state of the game, where the state is the current situation.  This requires you to maintain and calculate the state and update the LLM.  Also, you do not need to prompt the LLM with every move; you just need to prompt it with its current state, the game state, and what you want it to do, as in action or discards.
7. Load the first prompt into the chatbot and play the game.  Note: Avoid paying too much attention to the AI's hand. Typically, this information would not be available to you, so you can enter it so the machine can play.
8. Complete the game with the chatbot.

Now **Reflect:** How was the game, and how did the chatbot strategically work?

In my first game with Claude, the bot tossed a diamond card (which, by chance, was our only diamond), and we lost because we couldn't draw.

10. Can you prompt the chatbot to play better strategically?  [Here](https://github.com/drpaj12/LetsPlay_FLC2025_MiamiUniversity/blob/main/INDIVIDUAL_FOLDERS/jamie/REGICIDE_with_CHATBOTS/Strategy.pdf) are some strategic ideas that people have come up with.  How might you write some of these ideas as a prompt?
11. Play again with your strategizing Regicide bot.

Finally, let's **Reflect - Is the LLM better with more informative prompts?**

## Other Ideas
* Ask the LLM to respond with a story of how your party is progressing in the game.  You can stay in the medieval theme or have it go into space...
* Start a "new" chat and ask the AI if it is familiar with the game Regicide - this means it is within the AI's training data.  Rename the game in the ruleset you prompt it with, and use these renamed prompts to differentiate the game.

### Key insights and ideas going forward in this process are:
* How do I improve the prompt for the chatbot?  Here is KUs CTE providing some basic [ideas](https://cte.ku.edu/prompting-ai-chatbots) to improve your prompts.  Chain-of-thought [more details](https://www.datacamp.com/tutorial/chain-of-thought-prompting) is a method to improve the chatbot's response.  Also, keep in mind that each chatbot has a token limit.  For example, some of the pro versions of chatbots have larger token limits [what's a token and what's a limit](https://www.supernormal.com/blog/gpt-token-limits), which you can think of in some way as the memory of the chatbot.  This is important when you expect a learner to remember something from the past portion of your discussion.
* What did you notice about your prompts and the chatbot's behavior if you tried different chatbots?  Note that we've been using zero-shot prompts.  Zero-shot is a one-off attempt by an AI agent (it doesn't have to be a chatbot) to solve a problem based on its training.  Another technique to improve your prompts is [multi-shot prompts](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/multishot-prompting) where in our case, providing example moves that could be made with some reasoning of why might improve the strategy/performance of the chatbot.  Note, we can think of multi-shot as examples we provide to the students to help them grasp a skill or idea.

