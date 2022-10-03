# **Conference Poster**

# **Promotional Material**

# **Prototype**

# **Summary**
## Problem
Roguelikes are a subgenre of video games defined by permanent death, procedurally generated levels and random reward mechanisms all of which contribute to a highly replayable experience. The problem with roguelikes is that they are a single player experience and non-modal, generally lacking social interaction features and location interactivity.
## Opportunity Space
Roguelikes are built upon random reward mechanisms and procedural generation within the context of a 'run', which is a unique and independent play through of the game. Within 'runs', meta progression such as unlocks and achievements can be obtained to provide advancement within 'runs' and add to replayability of the game. Integrating meta progression into 'hyper' progression, in which the meta progression is shared with other players in a 'hyper' modality, a single player experience can become socially interactive, coordinated, aware and collaborative in an asynchronous mode. Coupled with a virtual modal map, location awareness and specificity can contribute to a gameplay experience that is both private and public asynchronously, with transient 'runs' that at the lowest level that are context specific and independent, while expanding out into context diversity and awareness at the meta and hyper levels. These novel and unique features further contribute to player engagement and experience, while expanding the dimensionality of random reward mechanisms within video games.
## Methodology
The user-centred design will be approached in various steps, contributing to a playable prototype that simulates the design outcomes outlined by the opportunity space:
1. **Research and Analysis:** [Week 7]
   1. Historical taxonomy study into RRMs in Roguelikes.
   2. Ethnographic study into the roguelike community.
   3. Case studies of specific roguelikes which will inform the design of new RRM systems addressing social and mobile computing.
2. **Design and Requirement Plan:** [Week 7]
   1. Write a brief requirement plan to understand key deliverables.
   2. Write a design plan that incorporates findings from research and analysis and outlines project system designs.
3. **Design and Early Prototyping:** [Week 8]
   1. Sketches and diagrams of integrated social and mobile RRMs.
   2. Wireframes and interaction diagrams of systems.
4. **Critique and Initial Evaluation:** [Week 8]
   1. Present systems to users for feedback.
   2. Critique summary and analysis.
5. **Prototype Iteration and Evaluation:** [Week 9]
   1. Convert designs into interactable paper prototypes.
   2. Create interview process
6. **Advanced Prototype Evaluation and Critique:** [Week 9]
   1. Present paper prototypes to users for feedback.
   2. Critique summary and analysis.
7. **Final Prototype Iteration:** [Week 10]
   1. Convert paper prototypes into digital prototype
   2. Integrate into game
   3. Internal testing
8. **Final Prototype Evaluation:** [Week 11]
   1. Present digital prototype to users
   2. Gather and summarise feedback
   3. Final analysis of prototype and systems
9. **Presentation:** [Week 12]
   1. Create advertising material
   2. Create kickstarter video
   3. Setup website
   4. Upload demo
   5. Final changes to documentation

# **Process**
## Research [Week 7]
List of studies undertaken to inform the design.
### Historical Taxonomic Study
Study of historical roguelikes, their random reward mechanisms and impact on the roguelike genre.
#### Rogue (1980)
<img align="right" src="https://raw.githubusercontent.com/MajorRedux/DECO3500_ERROR404/main/Richard%20Roth/images/Rogue_cover.jpg">

Considered to be the first roguelike and the eponym of the roguelike subgenre (Rogue Basin, 2008), Rogue pioneered many of the random reward mechanisms (RRM) found in the roguelike genre including permanent death, transient runs, procedural levels and random rewards (Toy & Wichman, 1980). The random reward mechanisms in Rogue made particular use of limiting the choice of the player, whether it be in an encounter, moving to another room/floor or when choosing a reward, to reduce the information load on the player (Miller, 1994) and to keep them engaged (Schwartz, 2005). The Berlin Interpretation created a strict guideline for what constituted a 'roguelike', but most of these factors were primarily due to technological limitations such as limited storage space forcing the use of ASCII characters or turn-based movement because of weak CPU power (Rogue Basin, 2008). Later interpretations culled these requirements, broadening the definition of roguelikes and opening it to a wider subgenre (Grey, 2013). 

<img src="https://github.com/MajorRedux/DECO3500_ERROR404/blob/main/Richard%20Roth/images/Rogue_game.jpg?raw=true">

Specific RRM that Rogue introduced (Manley, 2013) include:
1. Emergent gameplay -> random or procedural level generation
2. No saving
3. Permanent death
4. Randomised item effects (scrolls and potions)

> Grey, D. (2013). Screw the Berlin Interpretation!. Gamesofgrey.com. http://www.gamesofgrey.com/blog/?p=403

> Manley, S. (2013). Rogue - The Original Roguelike. Youtube.com. https://www.youtube.com/watch?v=vxF1osPkplA&t

> Miller, G. (1994). The magical number seven, plus or minus two: Some limits on our capacity for processing information. Psychological Review, 101(2), 343–352. https://doi.org/10.1037//0033-295X.101.2.343

> Rogue Basin. (2008). Berlin Interpretation. Roguebasin.com. http://www.roguebasin.com/index.php?title=Berlin_Interpretation

> Schwartz. (2005). The paradox of choice : why more is less (1st paperback edition.). Harper Perennial.

> Toy, M., & Wichman, G. (1980). Rogue [Computer Game]. Epyx. https://store.steampowered.com/app/1443430/Rogue/

### Ethnographic Study
Study of the roguelike community; their views, thoughts and ideas in relation to the roguelike genre.
#### Roguelikes, Persistency, and Progression (Game Maker's Toolkit)
Game Maker's Toolkit is a video game analysis and synthesis YouTube channel that investigates a wide range of concepts in regard to video games. In this particular episode, GMTK looks at roguelikes and roguelites and their relationship to persistency and progression. This is particularly important when considering meta and hyper progression.

Takeaways:
1. Roguelikes -> 
   1. \+ Focus on Skill
   2. \+ No barriers to victory
   3. \- Unchanging difficulty
   4. \- No progression
2. Roguelites ->
   1. \+ Every run has meaning
   2. \+ Anyone can win
   3. \- Artificial barriers to victory
   4. \- Ambiguity over player skill
3. Advancement through Meta Progression ->
   1. Additional variety through unlocks
   2. New characters
   3. Advantages and disadvantages for unlocks
   4. Cosmetic upgrades and rewards
   5. Lore unlocked through items found in game world
   6. Meta narrative advancement
   7. Don't keep resources when you lose
   8. Meta level challenges
4. Social Features ->
   1. Leaderboards for runs

User Comments:
* About that "weirdo backwards difficulty curve": That is only true if you look at the game as a whole over multiple runs. In each single run, the difficulty increases the longer you play. What's important, is that you as a player are constantly challenged. If your character is stronger on the 20th run you will get further in the game, but you will also have to play through harder levels which only now you are equipped to beat. To me that's just rewarding game design. - Kar Sten
* Fact is I don't play those games for the feeling of "achieving something by my skills" but rather for the pleasure of playing and discovering things. - Lou Couchard
* I like Hades' approach to the difficulty curve, first letting you power up, then unlocking extra difficulty (including restricting the previous power ups) after you've beaten the game. - Saykoya
* Most good roguelites make up that weird difficulty curve with increasing enemy strength and complexity. Compare the enemies from the hell area in Rogue Legacy to the ones in the first few rooms and its night and day. The attack patterns and more complex and deal more damage, as well as having more health, thus demanding more skill of the player to beat them. - Woah Now
* I like how FTL has a lot of different cruiser designs and layouts, each of which provide entirely new ways to play. - Mr. McWeasel
   * Yep, kind of same with Slay the spire. These two are one of my all time favorites. - Henrique Bitencourt
* I really prefer lites because I feel like I'm progressing towards something even if I dont totally finish the run.  I think currently the best roguelite I've played is Hades.  Yes the upgrades you unlock do make you a lot more powerful but they do eventually reach a max and once you beat the finally boss for the first time you unlock difficulty modifiers so lots of players can feel like they still beat the game but then players who want more can bring the dificulty curve back up to wherever they want to.  It's kinda like the inverse of an assist mode. - aaron2718
* You should have mentioned that a few of the games you mentioned include mechanics that allow players to increase the difficulty,  even after significant improvements to either their skill or characters. Slay the Spire with ascension mode, Dead Cells eith god cells and Hades with the pact of punishment. - Martin R

> GMTK. (2013). Roguelikes, Persistency, and Progression. Youtube.com. https://www.youtube.com/watch?v=G9FB5R4wVno


## Requirement Plan [Week 7]
Brief outline and plan that defines the core requirements of the project.
### Criteria
* **Purpose:** Innovative project that provides insight and realistic idea of how social and mobile technologies can be used in an aspect of problem domain.
* **Prototype:** Balances functionality and simulation to provide interaction with intended experience.
* **Pitch:** Effectively explains project.
  * 60 second oral pitch
* **Poster:** High production values tailored to the project domain.
  * A2 page size (420mm * 594mm) portrait
* **Promotional Material:**
  * Kickstarter video (3 minutes)
  * Website
  * Brochure
  * Social Media presence
* **Documentation:** Comprehensive that captures work completed consistently and coherently. Includes:
  * Methods
  * Results and analysis of user-centred research
  * Task and work management
  * Interim designs and prototypes
** Other relevant work outputs
* **Design Process:** Clearly and concisely communicates user-centred process evidenced through critical research and creative design
* **Style:** Fluent, literate, coherent, logical structure.
### Structure
* **Conference poster:** Link
* **Promotional material:** Link
* **Prototype:** Link and instructions for use
* **Summary:** Problem and opportunity space and how it was addressed (methodology).
* **Process:** How problem was approached (images, captions, limitations, relevant theory).
### Restrictions & Requirements
* Link how project integrates with other members of group
* Max 1000 words. References excluded. APA 7 reference style.

## Design Plan [Week 7]