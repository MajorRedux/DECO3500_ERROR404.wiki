# **Conference Poster**

# **Promotional Material**

# **Prototype**

# **Summary**
## Problem
Roguelikes are a subgenre of video games defined by permanent death, procedurally generated levels and random reward mechanisms all of which contribute to a highly replayable experience. The problem with roguelikes is that they are a single player, lacking social interaction features and experience, and they have low platform mobility, generally due to complicated control schema and complex user interaction requirements.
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

User Comments (Anonymised):
* About that "weirdo backwards difficulty curve": That is only true if you look at the game as a whole over multiple runs. In each single run, the difficulty increases the longer you play. What's important, is that you as a player are constantly challenged. If your character is stronger on the 20th run you will get further in the game, but you will also have to play through harder levels which only now you are equipped to beat. To me that's just rewarding game design.
* Fact is I don't play those games for the feeling of "achieving something by my skills" but rather for the pleasure of playing and discovering things.
* I like Hades' approach to the difficulty curve, first letting you power up, then unlocking extra difficulty (including restricting the previous power ups) after you've beaten the game.
* Most good roguelites make up that weird difficulty curve with increasing enemy strength and complexity. Compare the enemies from the hell area in Rogue Legacy to the ones in the first few rooms and its night and day. The attack patterns and more complex and deal more damage, as well as having more health, thus demanding more skill of the player to beat them. - Woah Now
* I like how FTL has a lot of different cruiser designs and layouts, each of which provide entirely new ways to play.
   * Yep, kind of same with Slay the spire. These two are one of my all time favorites.
* I really prefer lites because I feel like I'm progressing towards something even if I dont totally finish the run.  I think currently the best roguelite I've played is Hades.  Yes the upgrades you unlock do make you a lot more powerful but they do eventually reach a max and once you beat the finally boss for the first time you unlock difficulty modifiers so lots of players can feel like they still beat the game but then players who want more can bring the dificulty curve back up to wherever they want to.  It's kinda like the inverse of an assist mode.
* You should have mentioned that a few of the games you mentioned include mechanics that allow players to increase the difficulty,  even after significant improvements to either their skill or characters. Slay the Spire with ascension mode, Dead Cells eith god cells and Hades with the pact of punishment.

User Comment Analysis:
* Discovery is an important factor for some users.
* Additional unlocks after completing the base game are favoured.
* Unlocking new mechanics or ways to play after completing achievements is enjoyable for some users.
* Ascension or difficulty increase can contribute to player fulfilment. 

> GMTK. (2013). Roguelikes, Persistency, and Progression. Youtube.com. https://www.youtube.com/watch?v=G9FB5R4wVno

#### NieR: Automata - TruE Ending E: the [E]nd of YoRHa (Deleting Save Data) (Fairy Fantasy)
NieR: Automata (NA) (2017) was released with much critical acclaim, primarily from the emotional effect the narrative and gameplay systems had on the player. After repeated playthroughs from different character perspectives, the player is presented with an ending credits top down asteroids-like mini-game, where the player needs to destroy the ending credits with the ending theme being played in the background. The mini-game is extremely difficult and almost impossible to complete, however if the player dies they are given the option to accept help from another player in an asynchronous form. This powers up the player and displays a message from the player that helped them. When the player completes the mini-game they are prompted whether they want to help another player, as they were helped, but at the cost of deleting their save game. At this point the player realises that everyone who helped them did so by sacrificing their own save game altruistically, which could be hundreds of hours of gameplay. NA is a single player game, but this asynchronous interaction with other players created an emotional high point for the entire game, which affected many players very strongly emotionally.

This is an example of using an achievement system to create a meta social experience within a single player game.

![Nier_endingE](https://user-images.githubusercontent.com/28383340/193745485-7063c04b-da21-4e28-8496-6c9f89c47570.jpg)

Any NA player who has completed the game has an extremely strong emotional response to the ending theme and video of the ending credits. This is evidenced by comments made by users in response to Fairy Fantasy's video, detailing the ending of the game (2017).

User Comments (Anonymised):
* I actually cried. When you see “data has been lost” you know someone else sacrificed themselves to help you. Dozens to hundreds of hours sacrificed to help you, a total stranger. To help you never admit that life is pointless.
The single singer becoming a chorus as we become united....
Simply beautiful.
   * At that moment, I felt supported and loved... I did not cry cus I was too shocked during the ending... Hope I could be a support to other people
   * What does it mean when it says you will support someone? In what way?
   * Your save data is used to help someone else in that segment of the credits fight. Your data could be the ship that takes the blow that saves another player from dying. It's beautiful.
* This ending was self healing. I’ve always been a person who would deny help whenever being offered. Sometimes, people reacted poorly when I rejected help. While playing, I had that same mentality and just kept going on my own until I gave up. This game made me realize that it’s okay to reach out for help. Thank you whoever you are that sacrificed their save data.
* The ending is just so unique it makes the game a true masterpiece. Everything will eventually ends, However, it's not about the end, but the struggle within the circle, the journey. That's why when you reach the end. It's time for all of your progress to be deleted, so you can now start to be in the circle, from the start, again. This whole game is a metaphor for life and how meaningless everything is. But in the end, you get to pass all of what you have achieved to help the future generations.
* If somebody told me before that an "end game credit boss fight" would be so emotional I would have never believed it.
* I got actual tears when my helpers came, and the music changed. And I lost all my data to become a helper in turn.
* It's a beautiful gesture that you can give up all your progress to help a complete stranger at an ordeal you'll never witness. I did it gladly. Amazing game.
* “Perhaps we now understand that not everything has to have an answer” That line broke me, for some reason.
* My favorite thing about this is the true morality of giving up your save data. There is no special ending to it. No quest reward. No exp. Nothing. You gain NOTHING one exchange for EVERYTHING. It is genuinely out if the goodness of your heart. You loose it all to help someone you don't know. Thats what I like about it.
* Even after a year later, this always brings tears to my eyes. Such a perfect game to bring players together in such a wholesome way. The music is literally unbeatable. I can't stop crying from this game. I hope whoever had my data's help passed the ending. God bless you all, the players. NieR is not a game made this popular from the creators. No... it's the players who make this game amazing. And I love it.
* Late to the party.  When I had previous players help me I was crying and it was all I could do to keep my stuff together. I sacrificed my save immediately and I hope I helped someone, you have my help and my love.  This game warns you, the people you help you might dislike.  It also taught us we are all family
* Not going to lie, I cried when my helpers came for the first time, and when I replyed the game and saw that there were still people out there helping others, I cried again.
* For me it felt like the game finally started when I deleted my save to become a helper.
* it has been 3 years... I am still not over this game, I will never recover from the experience of it...
* I had network features turned off so I would always try to beat square enix with no helpers. I never got past the marketing division.

User Comments Analysis:
* Users had a very strong emotional response to the ending credits, not because it was an emotional experience, but because it tied in so well to the context of the game and the struggles the player faced while playing the game
* Generally, users were willing to altruistically delete their save file for no reward, knowing that it was purely to help someone else. This created a strong emotional response in users who made the sacrifice.
* The social experience is asynchronous, as the other player who comes to assist the player is not actually present in the experience, but only an echo with a message and a gameplay trigger. Despite its simplicity, it is a very effective tool for evoking an emotional response and making the game memorable and critically acclaimed. 
* It was a highly creative use for a segment of a game that most people skip or don't read. It gave weight to the ending credits and ensured players would stay to the end to gain a benefit from the experience.

> Fairy Fantasy. (2017). NieR: Automata - TruE Ending E: the [E]nd of YoRHa (Deleting Save Data). Youtube.com. https://www.youtube.com/watch?v=WCmnOvidOn8&t=1044s

> Square Enix & PlatinumGames. (2017). NieR: Automata [Computer Game]. Square Enix/PlatinumGames Inc. https://store.steampowered.com/app/524220/NieRAutomata/

#### Journey - Story Explanation and Analysis (Max Derrat)

<img align="right" src="https://user-images.githubusercontent.com/28383340/193750274-019b26c9-26b9-4b7e-9826-ea5ac945e2e7.png">

Journey released in 2012 was an adventure game where the player would travel through a desert  world, explore and uncover secrets. Journey was released as a single player game, but what most players didn't know was that they could encounter other players in the world and travel together. As there was no feature for players to communicate, many players assumed that these other characters were non-player characters or guides created by the game to assist them. This lead to emergent social gameplay where two real human players would interact with each other assuming the other was a programmed part of the game. It also demonstrated that by limiting interaction, it was possible to create a social experience, even if the player assumed they were playing a single player game with a non-player character (Derrat, 2019).

User Comments (Anonymised): 
* the first time completing it i tought the other toon that sticked with me was a npc. hooked after i knew it was another person
   * DUDE... I was exactly the same. When I got to the end of the credits and I saw people's names popped up, my mind was BLOWN.
   * same here, just played it for the first time last night and never realized it was another player playing with me until the end. My question is how that works since you don’t meet this second character until you get to that part of the game? Does this mean if a third player was playing the game and they met me or you then we would be the second character?
   * You can meet a new player in every section of the game, so long as they are in the same area as you are at that time. If you keep up with one another it's possible to play with the same person the entire game, if you lose contact you can play with a different person in every single area.
* I just played Journey for the first time today, and it was a beautiful experience.  I met a traveler not soon after the first altar, I just didn't know it until they pinged me to follow them.  We started to communicate back and forth with each other, eventually giving each other the ability to fly in formation.  They were very helpful in pinging for artifacts to extend our time in flight, but the trials that awaited us made me care even more when I screwed up by accidentally getting ourselves spotted, but only he was scooped up and his scarf was torn.  I stood by him to make sure he and I would make it through, even in the bitter cold near the end, we pinged each other to keep warm and survive more of those creatures lurking around.  We eventually made it to the end, and I was thankful to have such a faithful companion alongside me.
* When it comes to your partner, the game is very beautiful. I played this game for the first time yesterday and I had no idea I would have a companion through out my journey. While there were several places that I had gotten lost, they were patient and waited for me to find them. I noticed that their cloth has more symbols on it which lead me to believe that they were my guide through the world to show me where I needed to go. When it comes to the red cloth creatures being the messiah, I believe that the one with more symbols on their cloth are the others guide. To help them free themselves which allows the other player to help others. This game was so beautiful and I am glad I was paired with a partner that had shown me through it.
* The companion part is the most powerful to me. To learn it was a real person made me feel bad for leaving a few people when I went away. But knowing they were real made me want to stay with them and play longer. A metaphor for reality, when people are around us they can keep us going more than when we are alone. We need each other more than anything
* I played the majority of the game with one person till we got to the end, I wondered who he was but I considered him my friend. We supported each other by lighting each other up so we could fly and we waited on the other when one of us fell behind. I saw the credits to the end and was given the name of my companion. 
* Jumped in to find the last scarf upgrade I was missing, fully intending to log out straight after that. Met a fellow wanderer and ended up playing though the entire game again, because I didn't want to leave them. That's Journey.
* I kept playing and playing because I didn’t want to leave my partner alone

User Comment Analysis:
* Many players didn't even realise they were playing with other players until it was pointed out in the end credits
* The assisting player added another dimension to the experience, deepening the player's engagement with the game
* Most players would support each other, wait for each other and try to complete the game together. This created a social experience despite the limited communication tools available to the player.
* There was a strong emotional response when meeting and leaving other players, whether the player themselves knew they were human or thought they were NPCs

> Derrat, M. (2019). Journey - Story Explanation and Analysis. Youtube.com. https://www.youtube.com/watch?v=8DsK3eTrMGM

> Thatgamecompany & Annapurna Interactive. (2012). Journey [Video Game]. Thatgamecompany/Annapurna Interactive. https://store.steampowered.com/app/638230/Journey/

### Case Studies

#### Darkest Dungeon
#### Dragon's Dogma
#### FTL: Faster than Light
#### Hades
#### Slay the Spire

### Contextual Inquiry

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
Brief outline of the design plan which will detail the process for the project based on social and mobile computing research, analysis and synthesis.
### Process

<img align="right" src="https://user-images.githubusercontent.com/28383340/194042186-2361ab21-4ef0-43f2-be45-5e677a62c23d.jpg">

The project will use the user-centred design (UCD) process outlined in various phases, each focusing on gaining a deeper understanding of who will be using the project. The process will draw from ISO 9241-210:2019 (2019) to define the design life cycle and requirements.

Each phase of the project will focus on an explicit understanding of the user, tasks and environment to drive and refine user-centred evaluation, and to address the user experience. The process will be iterative, utilising a three staged prototype approach (low, mid, high).

The design phases for this project will be as follows:
* Context of use: This was covered by assessment 1 and 2. Users are video game players that play roguelikes and are seeking a more engaging experience, increasing replayability and game longevity. 
* Requirements: These are the metrics by which the success of the prototype is measured against. In this case, it is the level of social interaction (without actual multiplayer) and the mobility of the game across various platforms.
* Design solutions: Starting with a rough concept, these design solutions will be evaluated based on feedback from users from a low fidelity prototype (sketches), through to a medium fidelity paper prototype, and finally ending with a high fidelity digital simulation.
* Evaluation: At each stage; low, mid, and high, feedback will be gathered from users and integrated into design considerations and analysis.

> International Standards Organisation. (2019). Ergonomics of human-system interaction — Part 210: Human-centred design for interactive systems. ISO 9241-210:2019. https://www.iso.org/standard/77520.html

## Initial Design Solution and Low Fidelity Prototyping [Week 8]

<img align="right" src="https://user-images.githubusercontent.com/28383340/194188819-0847da94-2f9c-4d14-b298-070d28028ccd.jpg">

The reality of this project is that its primary success metrics are defined by the marking rubric for the project assignment. This is broadly outlined by the Requirements section. The requirements target three key aspects that the project should target; innovation, insight and realism. In terms of this project, these aspects are understood as:
* Innovation: Novel and original idea which may be inspired by existing systems, but modified in a significant way
* Insight: Research and user centred analysis into the technologies, systems and concepts regarding the innovation
* Realism: Any solution needs to be implementable in a reasonable amount of time using existing resources

Social should target any or more of these areas:
* Awareness: The knowledge or perception of others in the setting or environment.
* Collaboration: Working together with others towards a common goal.
* Coordination: Working together in cohesion, completing more complex tasks.
* Articulation work: The work around a task that cooperation makes possible. Secondary work processes.
* Conversation: Engaging in dialogue or sharing of ideas/concepts.
* Interaction: Social interacting with one another in any sense.
* Mutual Learning: Learning cooperatively or together, learning from each other.
* Presence: Feeling of being inside a mediated world.
* Activity Traces: Detailed behaviour about another user, process or system.
* Synchronous/Asynchronous Interaction: Interacting together or interacting through a time lag.

Mobile should target any or more these areas:
* Context-specific: Does the user gain satisfaction from the specific context of use of the app
* Context-diverse: 
* Context-independent:
* Context-aware: 
* Location-specific: Is the app functionality specific to the user location
* Location-aware: Does the app know about the environment of the user
* Transience: Is the app experience repeatable and unchanging, or unique and can only be experienced once
* Public/Private: Is the app for private use or public use

Any solution will be integrated into BrightStar: Last Stand (BS:LS), so there is an added restriction of the solution being implementable and adding to the user experience of BS:LS. A potential solution must also integrate random reward mechanisms in some fashion.

![initial_design_solution_iteration1](https://user-images.githubusercontent.com/28383340/194182114-ab9ebaae-dbde-41e8-8569-f0eb28316091.jpg)

The initial design solution will consider asynchronous player interaction, inspired primarily by NieR Automata and Darkest Dungeon, and platform mobility , inspired by Slay the Spire and FTL. The idea of the roguelike is that should the player fail to reach the goal, everything acquired during the run is lost, including currency, meta currency and progression. Thus, players reaching the end of the run should be offered a difficult choice, namely returning to the main menu with what they acquired, or foregoing that reward in altruism to help another player complete their run. As we do not want to implement multiplayer, the helping players data (of their run) is copied and applied to an NPC, which helps another player asynchronously. This creates a social interaction between two players that addresses:
* Awareness: The helped player is aware that other players are playing and thus, is aware they were helped by another player who sacrificed their run to help someone else. This encourages the player into 'pay it forward' behaviour when they get deeper into the game.
* Collaboration: More experienced and advanced players will sacrifice their runs to help newer players, thus creating a cycle of collaboration and mutual assistance towards a common goal (fully completing the game).
* Articulation work: Players, over successive runs, become aware of how to maximise runs and achieve high scores and achievements. At some point, they will require assistance from other players, thus the 'run sacrifice' becomes part of the articulation toward the final goal.
* Interaction: Although players do not interact in synchronous, there is an asynchronous interaction between players when they help each other by proxy, through the NPCs.
* Mutual Learning & Activity Trace: As roguelikes rely heavily on builds and random rewards, there is a strategy to maximising the effectiveness of the player avatar (ship), thus this 'helping' functions as an activity trace, showing what choices other players made and contributing to mutual learning between players asynchronously, observing other builds as they come to help players in need.
* Presence: Players feel like the world has consistent rules and that their experience is mediated by the game system, additionally they can feel the meta presence of all the other players striving toward the same goals.
In terms of the mobile aspects of the project. Video games are delivered on a variety of devices which are used in different contexts, whether the player is on the bus travelling to work, at home playing on their PC or sitting on the couch playing on a console with their television. Portability of the game allowing its use in different locations is not just a matter of technology, but also of design and user interaction. A game with a complex control schema is difficult to use on a mobile device, but at the same time a game with non-reactive UI does not look aesthetically pleasing on a PC screen or television, so a balance needs to be struck in terms of visual and UI design or the game interaction needs to be reactive. BS:LS will focus on a balance between the two strategies, developing reactive design in the UI and in-game camera to suit various contexts of interaction, while also limiting the design such that it does not stray too far into a mobile or PC design modality. The systems within the app will address:
* Context-Specific: The game will be playable on various platforms in different contexts, be it in a social space like a bus, or a personal space like at home on the couch or on a PC.
* Context-Diverse: The game will target a diversity of context of use, including mobile devices, PC, consoles and different operating systems (Mac, Linux, Win X).
* Context-Independent: Each version will be built specifically to the platform, so its individual parameters like UI sizing, control system, and resolution will be independent on the context of use.
* Context-Aware: The game will be aware of its context of use and platform, as each version will be targeted at a specific platform and will scan for user input mechanism, knowing whether player is using a controller, keyboard, or built-in control system (eg. mobile touch, control stick, etc.)
* Location-Specific: 
* Location-Aware:
* Transient:
* Public/Private: 





## Initial Design Solution User Evaluation [Week 8]




## Prototype Iteration and Evaluation [Week 9]

## Advanced Prototype Evaluation and Critique [Week 9]

## Final Prototype Iteration [Week 10]

## Final Prototype Evaluation [Week 11]

## Presentation [Week 12]
