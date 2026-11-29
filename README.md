# Kin

A story-driven, turn-based dark fantasy RPG built in Construct 3. You play Kin, a young doctor haunted by a genetic curse, who travels through a ruined world in search of a cure after the death of her mother. The world has been shattered by Starfall, and the fragments of fallen stars transform anyone who consumes them into hungry, monstrous creatures.

**Content note:** *Kin* is a mature game with violence, body horror, themes of death and cannibalism, and strong language.

![Characters and locations from Kin](kin-art.png)

Built in 2024 for a game development course at Swarthmore College (FMST 035), with two other students (see [My role](#my-role)).

## The story

Twenty years ago, the stars began burning out and breaking away from the cosmos. A few of them crashed into Kin's planet, leaving craters that leak poisonous fumes, and those who live near them began to change. Kin has felt her own death coming for years, so when she sets out to investigate the nearest crash site, she is hoping the stars hold a cure. Along the way, she meets a witch who saves her life with star power, a town drunk on starlight, a cult that treats the Starfall as divine, and creatures that were once people.

The story is deliberately left a little cloudy, so players draw their own conclusions about the world, and Kin's interactions with other characters fill in the gaps.

## Themes

The design is built around fear of death, fear of the unknown, and the human urge to transcend our limits. The creatures who consume the stars get the immortality or power they wanted, but they become monstrous, hungry, and often ashamed. Each character reacts differently, as some take it as a religious calling, some give in to instinct, and some simply accept it, which mirrors the many ways people respond to crises they don't understand. The game also asks whether things are seen as "unnatural" only until they become normal. You can read more in the [interpretive statement](docs/interpretive-statement.md) and the [original proposal](docs/proposal.md).

## Gameplay

- **Exploration and dialogue.** Kin walks through side-scrolling locations and talks to the people she meets, with characters keeping their names hidden as question marks until they are properly introduced.
- **Turn-based combat.** Each fight is a turn-based battle where Kin can attack, defend, use items, or use abilities. Enemies choose their next move each turn, and each one fights with its own pattern of attacks, buffs, and debuffs.
- **Star fragments and hunger.** Star fragments are items that power abilities in combat, but eating them leaves Kin with a hunger bar that she has to keep feeding, which ties the combat system directly into the story.
- **Locations.** The journey runs through a forest, a witch's hut, a swamp, a river, a town, a church, and the site of the star crash, with recurring encounters including the Wendigo, a serpent in the river, and the leader of a star-worshipping cult.

## Technical highlights

- **Built entirely with Construct 3's event system.** The game has 18 scenes (layouts) and over 700 events across 18 event sheets, handling dialogue, scene transitions, combat, animations, and audio.
- **A reusable combat system.** The combat sheet is organized as a state machine of event groups (startup, turn switching, enemy intent, menu navigation, Kin's attack, defend, item and ability actions, enemy attack, defend, buff and debuff actions, and combat end), so the same system powers every fight in the game instead of being rebuilt for each one.
- **Custom dialogue system.** Typewriter-style text appears in themed dialogue boxes, with separate boxes for Kin and for monsters.
- **Animation and effects.** Sprite animations, tweened movement, particle effects (such as the star shards), and a damage overlay give combat visual feedback.
- **Art and audio.** Illustrated characters, backgrounds, and combat animations, plus a soundtrack with tracks for the forest, hut, town, church, fights, and ending.

## Running it

The project is a Construct 3 project folder. To open it:

1. Go to [editor.construct.net](https://editor.construct.net) (Construct 3 runs in the browser).
2. Choose Menu, then Open, then Open local folder, and select the `construct-project` folder from this repository.
3. Press the Preview button to play.

*Kin* was built with a paid Construct 3 license, and Construct's free edition limits project size, so a project this large may not open or export without a trial or license.

To make a playable web build, choose Menu, then Project, then Export, select the Web (HTML5) option, and export. The resulting zip can be hosted on a site such as itch.io or GitHub Pages.

## Project structure

| Path | Contents |
| --- | --- |
| `construct-project/` | The full Construct 3 project: layouts, event sheets, art, and audio |
| `docs/interpretive-statement.md` | The game's themes and design intentions |
| `docs/proposal.md` | The original concept proposal, with concept art |
| `kin-art.png` | Character and location art from the game |

## My role

I was the main programmer and main writer. One of my partners created the background art, did sub-programming and sub-writing, and worked on sound design, while the other created the character and cutscene art and did sub-programming and sub-writing.

## Credits

Character and cutscene art by Paris Kampel. Background art by Gaylin Davey. Music by Lane McKoy, a fellow student who generously contributed his work to this project. Sound effects all sourced from public sites.

## What we'd improve

Our notes from the end of the course listed a few polish items we wanted to finish: more and fancier monster animations, refined health and hunger bars, sprites for enemy intents and the menu background, and a sound effect for Kin's fire ability.
