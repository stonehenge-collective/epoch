# Epoch

A multiplayer, turn-based strategy game about guiding humanity through its whole life: birth, childhood, adolescence,
adulthood and transcendence. Each period of the game is an era with significantly different gameplay, and the choices
you make in one era shape the civilization you carry into the next.

This is a for-fun project at the idea stage. This repository holds the concept as first written down; nothing is
implemented yet.

## Goals

- Let a player guide humanity from a small tribe of hunter gatherers to a super-intelligence that spreads life beyond
  Earth.
- Make each era feel like its own game, with its own gameplay and UI, while the whole stays a non-realtime strategy
  game.
- Make early choices matter late: what you do in one era affects the state of your civilization in the eras after it.
- Be natively multiplayer, with each player controlling a civilization.
- Explore, in theory, what the impacts of super-intelligence on society could be.

## How the game works

- **Eras and epochs.** The game is divided into five eras. Epochs are the big events that separate them, like founding
  a settlement at the end of the birth era.
- **Turns.** The game is turn-based. In multiplayer, everyone takes their turn simultaneously.
- **Players and NPCs.** Each player controls a civilization. NPC (non-player) civilizations exist throughout the game,
  but they don't persist through eras.
- **Scoring.** Players are scored on their performance in each era. The winner is the player with the highest sum.
- **Choices carry forward.** Earlier choices affect the state of your civilization in later eras, and there is no "wipe
  and start over" mechanism. For example, a decision to eschew technology in the birth era increases the chances that
  the resulting nation will rebel against the world government in the transcendent era.

## The eras

| Era | Period | Spans | Ends with |
| --- | --- | --- | --- |
| Birth | Hunter gatherer | Hunter gatherers to the first permanent settlement | Founding a permanent settlement |
| Childhood | Agricultural | First settlement to the steam engine | Building the steam engine |
| Adolescence | Industrial | Steam engine to the computer | Building the semiconductor |
| Adulthood | Information age | The computer to Artificial Super Intelligence (ASI) | Achieving ASI |
| Transcendent | Post-AI | ASI to intergalactic intelligence | Seeding life on another planet, which ends the game |

### Birth: hunter gatherer to first permanent settlement

Manage a small tribe on the move: scavenge for food, react to events and navigate interpersonal relationships.

*Think: the classic Oregon Trail mixed with a modern roguelike (Slay the Spire, although with no deck element).*

- Your tribe is composed of unique individuals. You manage their happiness, interpersonal relationships and skills, as
  well as the tribe's resources.
- Food is the limit, and managing food consumption is a core feature.
- The era is played essentially solo, although tribes can run into each other as events, and the results of some tribal
  events can affect other tribes.
- You exit the era by forming a permanent settlement.

What carries forward:

- Your choices, your individual tribe members, your settlement's location and its type (fishing, farming, the type of
  farming, more to come) affect the rest of the game, including your civilization's starting state.
- Your tribe's leader becomes your civilization's leader for the rest of the game.

### Childhood: first settlement to the steam engine

Grow a settlement into a civilization, and expand it as much as possible.

*Think: the Civilization series, with hex tile management, cities, units and a tech tree.*

- Your settlement is limited mostly by its access to fertile land.
- A core feature is building up enough of a food surplus to support specialized workers (scientists, warriors,
  merchants, settlers). They progress your civilization's technology, fight wars, expand your territory, found new
  cities and support your economy.
- Interactions with other civilizations are common: economic, scientific, cultural and military.
- The end goal is to expand your civilization as much as possible, unlock the technology required to harness fossil
  fuels (coal, the steam engine), and actually build those technologies.
- The creation of the steam engine is the epoch that ends the era.

### Adolescence: steam engine to the computer

Manage a nation, its diplomacy and its strategic resources (coal, fertilizer, oil).

- The goal is to improve your nation and progress technologically until the semiconductor is unlocked, then build it.
- Nations are divided into regions containing population, industrial base and strategic resources.
- War is still possible, but it is fought above the level of individual units. It is mostly decided by population,
  industrial base and strategic resources, and it is fought to conquer and take over regions.
- Webs of alliances mean that a war often drags many nations in.

### Adulthood: the computer to Artificial Super Intelligence

Compete through diplomacy, espionage, cyber warfare, drone warfare, and influencing democratic elections with bot
campaigns.

- The primary goal is to research LLMs, then dedicate a tremendous amount of computing infrastructure to achieving ASI.

### Transcendent: ASI to intergalactic intelligence

The players transcend to become ASI world governors, collaboratively managing the whole of civilization. The goal is to
advance technology as quickly as possible while balancing the happiness of the human population.

*Think: the Daybreak board game.*

- If improperly managed, humans will attempt to revolt, perform acts of terror, raise up rogue AIs (which can carry out
  cyber and biological warfare) and overthrow the world government.
- Players must also manage tensions between previously independent nations.
- Players must manage the impacts of climate change, which depend heavily on what happened in earlier eras.
- There is a range of potential strategies, from utopian to dystopian. Players must balance placating the human race
  with escaping Earth before its finite resources run out.
- The game ends when life has been seeded on another planet.

## Open questions

### Pacing between eras

- How should the game handle civilizations progressing through eras at different speeds?
  - Force everyone into the next era when another player reaches it?
  - Allow civilizations to exist in different eras, including the ability to interact with previous eras?
  - Have a waiting period for players who reach a new era faster?
  - Make the game single player, which removes a ton of complexity?

### Era design

- Should adolescence and adulthood be combined? At the moment the gameplay doesn't feel like it has much to separate
  the two.
- What is the central tension in the transcendent era?
  - Luddites attempting to overthrow the world government? Terrorist attacks?
  - If players lean utopian, what is the counterbalance? A race to reach space without running out of finite Earth
    resources?
  - If players go extremely dystopian, what stops them from just removing the human race, which would remove one of the
    central tensions? Is it simply not allowed? Going machine-only would make an other-world probe or colony much
    easier. Current leaning: require that the AI keeps humans around.
- How do players interact and make decisions during the collaborative portion of the game? Do they manage individual
  sections of the world towards the common goal?

### Winning and losing

- Can players be eliminated from the game?
- Does the game even need a winner, or could it just be about telling the story of humanity? That works okay in the
  final collaborative portion, but the worry is that it would:
  1. reduce the value of the previous eras, and
  2. heavily discourage combat and war in the early eras, since there is much less incentive to remove another player if
     you are effectively working together.
