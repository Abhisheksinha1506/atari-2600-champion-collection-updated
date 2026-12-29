# Atari 2600 Champion Collection

The most curated, hand-tested, English-friendly ROMset for the Atari 2600 game console.

---


![atari-2600-champion-collection-updated Architecture](docs/architecture.svg)

<details>
<summary>Technical Architecture &amp; Audit Flowchart (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Entry["1. Entry & Interface (Source)"]
        UI["Root Entry"]
    end
    subgraph Core["2. Audited Code Modules"]
        Logic["S, M, C"]
    end
    subgraph Data["3. State, Assets & Integrations"]
        Store["Local Runtime"]
        Audit["[AUDIT] No CI/CD workflow (.github/workflows)"]
    end
    UI -->|"Invokes / Events"| Logic
    Logic -->|"Reads / Writes"| Store
    Logic -.->|"Audit Finding"| Audit
```

</details>

## About This Collection

The Atari 2600 was the first videogame console I grew up with, and I spent hours playing Combat, Pitfall, Pong, and more. You never forget your first.

The 2600 revolutionized the industry and Atari became the trusted household name for gaming in the late '70s and early '80s. This era marks the birth of many game companies that still exist today, and a lot of legal precedents regarding hardware, software, advertising, and creative ownership rights.

This collection represents a preservation effort to maintain a complete, high-quality archive of Atari 2600 games that are:
- **Hand-tested** for functionality
- **English-friendly** for accessibility
- **Curated** to remove duplicates and non-working dumps
- **Organized** for easy navigation and use

---

## Collection Statistics

- **Total Games**: 615 titles
- **Total Size**: 33 MB (uncompressed)
- **File Formats**: `.a26` and `.bin`
- **Prototypes**: 99 unreleased games
- **Non-NA Region Games**: 31 (European, Brazilian, German)
- **Tested With**: Stella 3.9.3.3 emulator
- **Organization**: Alphabetical folders (A-Z, plus "3" for numeric titles)

---

## Technical Specifications

### ROM Formats

This collection uses two primary ROM file formats:

- **`.a26`**: The standard file extension for Atari 2600 ROM files
- **`.bin`**: Binary format, also commonly used for Atari 2600 ROMs

Both formats are functionally identical and can be used interchangeably with most Atari 2600 emulators. The difference is primarily in file naming convention.

### File Size Distribution

Atari 2600 cartridges came in various sizes, reflecting the hardware limitations of the era:

| Size | Count | Description |
|------|-------|-------------|
| 2K | 59 files | Smallest cartridge size |
| 4K | 341 files | Most common size |
| 8K | 150 files | Enhanced games |
| 8.3K | 9 files | Special bank-switching |
| 12K | 4 files | Larger cartridges |
| 16K | 44 files | Advanced games |
| 25K | 3 files | Special formats |
| 32K | 1 file | Maximum standard size |
| 64K | 1 file | Extended format |

### Hardware Context

The Atari 2600 (originally released as the Atari VCS in 1977) had significant technical limitations:
- **RAM**: 128 bytes
- **ROM**: Typically 2K to 4K (later expanded to 32K with bank-switching)
- **Resolution**: 160×192 pixels (NTSC), 160×228 pixels (PAL)
- **Colors**: 128 possible colors (limited palette per line)
- **Sound**: 2-channel audio with simple waveforms

### Region Information

Games in this collection include region tags:
- **(NA)**: North American version
- **(EU)**: European version (PAL)
- **(BR)**: Brazilian version
- **(DE)**: German version
- **(Prototype)**: Unreleased prototype
- **(NTSC Conversion)**: Modified to work on NTSC systems

---

## What's Included

### Commercial Releases
- North American releases of published games
- Selected European releases when no NA version exists
- Region-converted versions for compatibility

### Unreleased Prototypes (99 titles)
Includes never-released games and beta versions that provide historical insight into game development.

### English-Patched Translations
Games originally in other languages that have been patched for English accessibility.

### Non-Game Applications
Special multimedia and utility programs important for preservation:
- **BASIC Programming** - Educational programming tool
- **Colors** - Color demonstration
- **Diagnostic Cartridge** - Hardware testing tool
- **FM Sound Tool** - Audio testing utility
- **Grover's Music Maker** - Educational music program
- **Imagic Selector** - Game selection menu
- **MagiCard** - Programming and utility cartridge
- **Monkey Music** - Music creation tool
- **Morse Code Tutor** - Educational communication tool
- **Test Pattern** - Video testing utility
- **Venetian Blinds** - Visual demonstration
- **Zoo Keeper Sounds** - Audio effects collection

---

## What's Excluded

To maintain quality and avoid clutter, the following have been removed:
- Non-working dumps and corrupted files
- Absolute duplicates (same game data, different names)
- Hacks and unauthorized modifications
- Modern homebrew games (post-2600 era)
- Prototypes of games that eventually saw official release
- European versions when a North American version is available

---

## File Organization

### Directory Structure
```
atari-2600-champion-collection-updated/
├── 3/           (5 games starting with numbers)
├── A/           (28 games)
├── B/           (40 games)
├── C/           (47 games)
├── D/           (30 games)
├── E/           (14 games)
├── F/           (30 games)
├── G/           (26 games)
├── H/           (13 games)
├── I/           (11 games)
├── J/           (7 games)
├── K/           (14 games)
├── L/           (10 games)
├── M/           (48 games)
├── N/           (6 games)
├── O/           (11 games)
├── P/           (39 games)
├── Q/           (5 games)
├── R/           (34 games)
├── S/           (118 games)
├── T/           (40 games)
├── U/           (3 games)
├── V/           (11 games)
├── W/           (17 games)
├── X/           (3 games)
├── Y/           (1 game)
├── Z/           (4 games)
├── README.md    (This file)
└── Metadata files
```

### Naming Convention
Files follow the format: `Game Name (Region Tag).extension`

Example: `Pitfall! (NA).a26`

---

## Categorized Game Lists

### By Type

#### Commercial Releases (516 titles)
The majority of the collection consists of commercially released games from 1977-1992.

#### Prototypes (99 titles)
Unreleased games and development versions that never saw commercial release.

#### Applications/Utilities
Non-game software including programming tools, diagnostic utilities, and educational programs.

### By Region

#### North American (NA) - 584 titles
Primary region for this collection, featuring NTSC versions.

#### European (EU) - 24 titles
PAL versions of games not released in North America.

#### Brazilian (BR) - 3 titles
Region-specific releases.

#### German (DE) - 1 title
Language-specific release.

#### NTSC Conversions - 8 titles
Games modified from PAL to NTSC format.

### By File Size

#### 2K Cartridges (59 titles)
Early games with minimal memory: Combat, Air-Sea Battle, Street Racer, Video Olympics, etc.

#### 4K Cartridges (341 titles)
Standard size for most Atari 2600 games: Pitfall!, River Raid, Space Invaders, etc.

#### 8K Cartridges (150 titles)
Enhanced games with additional content: Pitfall II, Solaris, Secret Quest, etc.

#### 16K+ Cartridges (53 titles)
Advanced games using bank-switching technology: Summer Games, Winter Games, etc.

### Special Categories

#### Star Wars Games (6 titles)
- Star Wars: Jedi Arena
- Star Wars: Return of the Jedi: Death Star Battle
- Star Wars: Return of the Jedi: Ewok Adventure (Prototype)
- Star Wars: The Arcade Game
- Star Wars: The Empire Strikes Back
- Star Trek: Strategic Operations Simulator

#### Sports Games (45+ titles)
Including RealSports series, Activision sports games, and various athletic simulations.

#### Educational Games (25+ titles)
Sesame Street titles, math games, reading programs, and children's educational software.

#### Movie/TV Licensed Games (30+ titles)
Games based on films and television shows from the era.

---

## Emulator Compatibility

### Recommended Emulator: Stella

**Tested Version**: Stella 3.9.3.3

Stella is the most accurate and feature-rich Atari 2600 emulator, actively maintained and compatible with all major platforms.

#### Setup Instructions

1. **Download Stella**: Visit [stella-emu.github.io](https://stella-emu.github.io/)
2. **Install**: Follow the installation guide for your operating system
3. **Load ROMs**: 
   - Open Stella
   - File → Open ROM
   - Navigate to the game folder
   - Select the `.a26` or `.bin` file
4. **Recommended Settings**:
   - Display: OpenGL mode for best performance
   - Audio: 44.1kHz or 48kHz
   - Controls: Configure your gamepad or keyboard

#### Other Compatible Emulators

- **MAME** (Multiple Arcade Machine Emulator) - Supports Atari 2600
- **RetroArch** with Stella core - Multi-system frontend
- **a2600** - Lightweight emulator for older systems
- **Javatari** - Browser-based emulator (JavaScript)

### Configuration Tips

- **NTSC vs PAL**: Most games in this collection are NTSC. If you experience speed issues, check your emulator's region setting
- **Controllers**: Use a gamepad that supports at least 2 buttons for authentic experience
- **Display**: Enable CRT simulation filters for period-accurate visuals
- **Save States**: Most emulators support save states for convenient gameplay

---

## Usage Instructions

### Loading Games

1. Choose your preferred emulator (Stella recommended)
2. Navigate to the appropriate letter folder
3. Select the game file (.a26 or .bin)
4. The game will load automatically

### Recommended Settings for Authentic Experience

- **Aspect Ratio**: 4:3
- **Filtering**: CRT scanline simulation
- **Audio**: Original mono sound
- **Controls**: Joystick emulation with one button

### Troubleshooting

**Game won't load**: Ensure you're using a compatible emulator and the file isn't corrupted

**Wrong colors/speed**: Check region settings (NTSC vs PAL) in your emulator

**No sound**: Verify audio settings in emulator and system volume

**Controls not working**: Reconfigure controller mapping in emulator settings

---

## Source Attribution

### Original Collection

This collection is sourced from the **Atari 2600 Champion Collection (Updated!)** on Archive.org.

- **Archive.org URL**: https://archive.org/details/atari-2600-champion-collection-updated
- **Curator**: madhattersez@gmail.com
- **Upload Date**: September 25, 2022
- **Collection**: softwarecapsules_consoles

### Community

For more information about vintage game collections, preservation efforts, and the retro gaming community:

- **Website**: retrogamechampion.com
- **Discord**: Retro Game Champion community
- **Social Media**: Follow for updates on new collections and preservation projects

### Credits

This collection was curated and hand-tested by the Retro Game Champion project, dedicated to preserving video game history and making classic games accessible to new generations.

---

## Legal and Preservation Notes

### Copyright Context

This collection is maintained for archival, educational, and historical preservation purposes. The Atari 2600 console was released in 1977, and many of these games are no longer commercially available.

### Educational Use

This collection is intended for:
- Historical preservation of video game history
- Educational study of early game design
- Research and archival purposes
- Personal enjoyment of abandoned software

### Preservation Ethics

- Support official re-releases when available
- Use this collection to preserve gaming history
- Respect the work of original developers
- Consider supporting modern retro game publishers

---

## Special Items Documentation

### Non-Game Applications Explained

These items are included because they represent important aspects of the Atari 2600's capabilities and software ecosystem, even though they are not traditional games:

1. **BASIC Programming** - Allows users to write simple programs on the Atari 2600
2. **Colors** - Demonstrates the console's color capabilities
3. **Diagnostic Cartridge** - Used by technicians to test console hardware
4. **FM Sound Tool** - Tests the console's audio capabilities
5. **Grover's Music Maker** - Educational music program from Children's Computer Workshop
6. **Imagic Selector** - Menu system for Imagic games
7. **MagiCard** - Programming and utility cartridge
8. **Monkey Music** - Music creation tool
9. **Morse Code Tutor** - Educational tool for learning Morse code
10. **Test Pattern** - Video signal testing utility
11. **Venetian Blinds** - Visual demonstration of graphics capabilities
12. **Zoo Keeper Sounds** - Collection of sound effects

**Note**: If you only want traditional games, you may safely delete these titles from your collection.

---

## Complete Game Index

### 3 (5 titles)
- 3-D Genesis (Prototype)
- 3-D Ghost Attack (Prototype)
- 3-D Havoc (Prototype)
- 3-D Tic-Tac-Toe (NA)
- 3-D Zapper (Prototype)

### A (28 titles)
- A Mysterious Thief (NA)
- Acid Drop (NTSC Conversion)
- Action Man: Action Force (EU)
- Actionauts (Prototype)
- Adventure (NA)
- Adventures of Tron (NA)
- Air Raid (NA)
- Air Raiders (NA)
- Air-Sea Battle (NA)
- Airlock (NA)
- Alien (NA)
- Alligator People (Prototype)
- Alpha Beam With Ernie (NA)
- Amidar (NA)
- AndroMan on the Moon (Prototype)
- Apples and Dolls (BR)
- Aquaventure (Prototype)
- Armor Ambush (NA)
- Artillery Duel (NA)
- Assault (NA)
- Asterix (NTSC Conversion)
- Asteroids (NA)
- Astroblast (NA, Rev 1.1)
- Astrowar (EU)
- Atari Video Cube (NA)
- Atlantis (NA)
- Atlantis II (NA)
- Atom Smasher (Prototype)

### B (40 titles)
- Bachelor Party (NA)
- Bachelorette Party (NA)
- Backgammon (NA)
- Balthazar (NA)
- Bank Heist (NA)
- Barnstorming (NA)
- Base Attack (EU)
- Basic Math (NA)
- BASIC Programming (NA)
- Basketball (NA)
- Battlezone (NA)
- Beamrider (NA)
- Beany Bopper (NA)
- Beat 'em & Eat 'em (NA)
- Bermuda Triangle (NA)
- Berzerk (NA)
- Big Bird's Egg Catch (NA)
- Bionic Breakthrough (Prototype)
- Birthday Mania (NA)
- Black Jack (NA)
- Bloody Human Freeway (Prototype)
- Blueprint (NA)
- BMX Air Master (NA)
- Bobby is Going Home (NA)
- Boggle (Prototype)
- Boing! (NA)
- Bouncin' Baby Bunnies (Prototype)
- Bowling (NA)
- Boxing (NA)
- Brain Games (NA)
- Breakout (NA)
- Bridge (NA, Rev 1.1)
- Buck Rogers: Planet of Zoom (NA)
- Bugs (NA)
- Bugs Bunny (Prototype)
- Bump 'n' Jump (NA)
- Bumper Bash (NA)
- BurgerTime (NA)
- Burning Desire (NA)
- Busy Police (NA)

### C (47 titles)
- Cabbage Patch Kids: Adventures in the Park (Prototype)
- Cakewalk (NA)
- California Games (NA)
- Canyon Bomber (NA)
- Care Bears (Prototype)
- Carnival (NA)
- Casino (NA)
- Cat Trax (NA)
- Cathouse Blues (NA)
- Centipede (NA)
- Challenge (NA)
- Championship Soccer (NA)
- Chase the Chuck Wagon (NA)
- Checkers (NA)
- China Syndrome (NA)
- Chopper Command (NA)
- Chuck Norris Superkicks (NA)
- Circus Atari (NA)
- Coco Nuts (NA)
- Codebreaker (NA)
- Col. 'N' (EU)
- Colors (Prototype)
- Combat (NA)
- Combat Two (Prototype)
- Commando (NA)
- Commando Raid (NA)
- Communist Mutants from Space (NA)
- Computer Chess (Prototype)
- Condor Attack (NA)
- Confrontation (Prototype)
- Congo Bongo (NA)
- Cookie Monster Munch (NA)
- Cosmic Ark (NA)
- Cosmic Commuter (NA)
- Cosmic Creeps (NA)
- Cosmic Swarm (NA)
- Crack'ed (Prototype)
- Crackpots (NA)
- Crash Dive (NA)
- Crazy Climber (NA)
- Cross Force (NA)
- Crossbow (NA)
- Cruise Missile (NA)
- Crypts of Chaos (NA)
- Crystal Castles (NA)
- Cubicolor (Prototype)
- Custer's Revenge (NA)

### D (30 titles)
- Dancing Plate (NA)
- Dark Cavern (NA)
- Dark Chambers (NA)
- Deadly Duck (NA)
- Death Trap (NA)
- Defender (NA)
- Defender II (NA)
- Demolition Herby (NA)
- Demon Attack (NA, Rev 1)
- Demons to Diamonds (NA)
- Depth Charge (Prototype)
- Desert Falcon (NA)
- Diagnostic Cartridge (NA)
- Dice Puzzle (NA)
- Dig Dug (NA)
- Dishaster (NA)
- Dodge 'em (NA)
- Dolphin (NA)
- Donald Duck's Speedboat (Prototype)
- Donkey Kong (NA)
- Donkey Kong Junior (NA)
- Double Dragon (NA)
- Double Dunk (NA)
- Dragon Defender (NTSC Conversion)
- Dragonfire (NA)
- Dragonstomper (NA)
- Dragster (NA)
- Dukes of Hazzard (Prototype)
- Dumbo's Flying Circus (Prototype)
- Dune (Prototype)

### E (14 titles)
- E.T.: The Extra-Terrestrial (NA)
- Earth Attack (NA)
- Eggomania (NA)
- Elevator Action (Prototype)
- Elf Adventure (Prototype)
- Eli's Ladder (NA)
- Elk Attack (Prototype)
- Encounter at L-5 (NA)
- Enduro (NA)
- Entombed (NA)
- Escape from the Mindmaster (NA)
- Espial (NA)
- Exocet (EU)
- Extra Terrestrials (NA)

### F (30 titles)
- FM Sound Tool (Prototype)
- Fantastic Voyage (NA)
- Farmer Dan (NA)
- Farmyard Fun (NA)
- Fast Eddie (NA)
- Fast Food (NA)
- Fatal Run (NA)
- Fathom (NA)
- Final Approach (NA)
- Fire Fighter (NA)
- Fire Fly (NA)
- Fireball (NA)
- Firebug (EU)
- Firefox (Prototype)
- Fishing Derby (NA)
- Flag Capture (NA)
- Flash Gordon (NA)
- Football (NA)
- Forest (EU)
- Frankenstein's Monster (NA)
- Freeway (NA)
- Frisco (NA)
- Frog Demo (Prototype)
- Frog Pond (Prototype)
- Frogger (NA)
- Frogger II: Threeedeep! (NA)
- Frogs and Flies (NA)
- Front Line (NA)
- Frostbite (NA)
- Funky Fish (Prototype)

### G (26 titles)
- G.I. Joe: Cobra Strike (NA)
- Galaxian (NA)
- Gamma-Attack (NA)
- Gangster Alley (NA)
- Garfield (Prototype)
- Gas Hog (NA)
- Gauntlet (NA)
- Ghost Manor (NA)
- Ghostbusters (NA)
- Ghostbusters II (NTSC Conversion)
- Gigolo (NA)
- Glacier Patrol (NA)
- Glib: Video Word Game (NA)
- Go Go Home, Monster (EU)
- Going-Up (Prototype)
- Golf (NA)
- Good Luck, Charlie Brown (Prototype)
- Gopher (NA)
- Gorf (NA)
- Grand Prix (NA)
- Gravitar (NA)
- Great Escape (NA)
- Gremlins (NA)
- Grover's Music Maker (Prototype)
- Guardian (NA)
- Gyruss (NA)

### H (13 titles)
- H.E.R.O. (NA)
- Halloween (NA)
- Hangman (NA)
- Harbor Escape (NA)
- Hard-Head (Prototype)
- Harem (Prototype)
- Haunted House (NA)
- Hell Driver (EU)
- Hole Hunter (NA)
- Holey Moley (Prototype)
- Home Run (NA)
- Human Cannonball (NA)
- Hunt & Score (NA)

### I (11 titles)
- I Want My Mommy (NA)
- I.Q. 180 (NA)
- Ice Hockey (NA)
- Ikari Warriors (NA)
- Imagic Selector (NA)
- Immies & Aggies (Prototype)
- Inca Gold (NA)
- Indy 500 (NA)
- Infiltrate (NA)
- International Soccer (NA)
- Ixion (Prototype)

### J (7 titles)
- James Bond 007 (NA)
- Jawbreaker (NA)
- Journey Escape (NA)
- Joust (NA)
- Jr. Pac-Man (NA)
- Jungle Fever (NA)
- Jungle Hunt (NA)

### K (14 titles)
- Kabobber (Prototype)
- Kaboom! (NA)
- Kamikaze Saucers (Prototype)
- Kangaroo (NA)
- Karate (NA)
- Keystone Kapers (NA)
- Killer Satellites (NA)
- King Kong (NA)
- Klax (NA)
- Knight on the Town (NA)
- Kool-Aid Man (NA)
- Krull (NA)
- Kung-Fu Master (NA)
- Kyphus (Prototype)

### L (10 titles)
- Lady in Wading (NA)
- Laser Blast (NA)
- Laser Gates (NA)
- Lasercade (Prototype)
- Lilly Adventure (NA)
- Lochjaw (NA)
- Lock 'n' Chase (NA)
- London Blitz (NA)
- Looping (Prototype)
- Lost Luggage (NA)

### M (48 titles)
- M.A.D. (NA)
- M.A.S.H. (NA)
- MagiCard (NA)
- Malagai (NA)
- Mangia' (NA)
- Marauder (NA)
- Marine Wars (NA)
- Mario Bros. (NA)
- Master Builder (NA)
- Masters of the Universe: The Power of He-Man (NA)
- Math Gran Prix (NA)
- Maze Craze: A Game of Cops 'n Robbers (NA)
- Mazy Match (Prototype)
- McDonald's: Golden Arches Adventure (Prototype)
- Mega Force (NA)
- MegaBoy (NA)
- MegaMania: A Space Nightmare (NA)
- Mein Weg (DE)
- Meltdown (Prototype)
- Midnight Magic (NA)
- Millipede (NA)
- Mind Maze (NA)
- Miner 2049er Volume II (NA)
- Miner 2049er, Starring Bounty Bob (NA)
- Mines of Minos (NA)
- Miniature Golf (NA)
- Miss Piggy's Wedding (Prototype)
- Missile Command (NA)
- Missile Control (NTSC Conversion)
- Mission 3,000 A.D. (NA)
- Mission Survive (NTSC Conversion)
- Mogul Maniac (NA)
- Monkey Music (Prototype)
- Monstercise (Prototype)
- Montezuma's Revenge, Featuring Panama Joe (NA)
- Moon Patrol (NA)
- Moonsweeper (NA)
- Morse Code Tutor (NA)
- Motocross (NA)
- Motocross Racer (NA)
- MotoRodeo (NA)
- Mountain King (NA)
- Mouse Trap (NA)
- Mr. Do! (NA)
- Mr. Do!'s Castle (NA)
- Mr. Postman (NA)
- Ms. Pac-Man (NA)
- My Golf (EU)

### N (6 titles)
- Name This Game (NA)
- Night Driver (NA)
- Night Stalker (EU)
- Nightmare (NA)
- No Escape! (NA)
- Nuts (NA)

### O (11 titles)
- Obelix (NA)
- Ocean City Defender (NA)
- Off the Wall (NA)
- Off Your Rocker (Prototype)
- Oink! (NA)
- Omega Race (NA)
- Open Sesame (NTSC Conversion)
- Oscar's Trash Race (NA)
- Othello (NA)
- Out of Control (NA)
- Outlaw (NA)

### P (39 titles)
- Pac-Man (NA)
- Panda Chase (EU)
- Parachute (NTSC Conversion)
- Party Mix (NA)
- Peek-a-Boo (Prototype)
- Pengo (NA)
- Pepsi Invaders (Prototype)
- Pete Rose Baseball (NA)
- Phantom Tank (EU)
- Phantom UFO (NA)
- Pharaoh's Curse (NA)
- Phaser Patrol (NA)
- Philly Flasher (EU)
- Phoenix (NA)
- Pick n Pile (NTSC Conversion)
- Pick Up (Prototype)
- Picnic (NA)
- Piece o' Cake (NA)
- Pigs in Space, Starring Miss Piggy (NA)
- Pitfall II: Lost Caverns (NA)
- Pitfall! (NA)
- Pizza Chef (Prototype)
- Planet of the Apes (Prototype)
- Planet Patrol (NA)
- Plaque Attack (NA)
- Pleiades (Prototype)
- Polaris (NA)
- Pole Position (NA)
- Polo (Prototype)
- Pompeii (Prototype)
- Pooyan (NA)
- Popeye (NA)
- Porky's (NA)
- Power Lords (Prototype)
- Pressure Cooker (NA)
- Private Eye (NA)
- Pursuit of the Pink Panther (Prototype)
- Pygmy (EU)
- Pyramid War (EU)

### Q (5 titles)
- Q-bert (NA)
- Q-bert's Qubes (NA)
- Quadrun (NA)
- Quest for Quintana Roo (NA)
- Quick Step! (NA)

### R (34 titles)
- R Hood (NA)
- Rabbit Transit (NA)
- Racer (Prototype)
- Racing Car (NA)
- Racquetball (NA)
- Radar Lock (NA)
- Raft Rider (NA)
- Raiders of the Lost Ark (NA)
- Ram It (NA)
- Rampage! (NA)
- Reactor (NA)
- RealSports Baseball (NA)
- RealSports Basketball (Prototype With NTSC Conversion)
- RealSports Boxing (NA)
- RealSports Football (NA)
- RealSports Soccer (NA)
- RealSports Tennis (NA)
- RealSports Volleyball (NA)
- Red Sea Crossing (NA)
- Rescue Terra I (NA)
- Revenge of the Beefsteak Tomatoes (NA)
- Riddle of the Sphinx (NA)
- River Patrol (NA)
- River Raid (NA)
- River Raid II (NA)
- River Raid III (BR)
- Road Runner (NA)
- Robot Tank (NA)
- Roc 'n Rope (NA)
- Rocky & Bullwinkle (Prototype)
- Room of Doom (NA)
- Rubik's Cube (NA)
- Rubik's Cube 3-D (Prototype)
- Rush Hour (Prototype)

### S (118 titles)
- S.A.C. Alert (Prototype)
- Saboteur (Prototype)
- Save Mary! (Prototype)
- Save Our Ship (NA)
- Save the Whales (Prototype)
- SCRMNN (Prototype)
- Sea Battle (NA)
- Sea Hawk (NA)
- Sea Hunt (NA)
- Sea Monster (NA)
- Seahawk (EU)
- Seaquest (NA)
- Secret Agent (Prototype)
- Secret Quest (NA)
- See Saw (EU)
- Sentinel (NA)
- Shark Attack (NA)
- Shootin' Gallery (NA)
- Shooting Arcade (Prototype)
- Shuttle Orbiter (NA)
- Sinistar (Prototype)
- Sir Lancelot (NA)
- Six Pack (Prototype)
- Skate Boardin' (NA)
- Skeet Shoot (NA)
- Ski Hunt (NTSC Conversion)
- Ski Run (NA)
- Skiing (NA)
- Skindiver (EU)
- Sky Alien (EU)
- Sky Diver (NA)
- Sky Jinks (NA)
- Sky Patrol (Prototype)
- Sky Skipper (NA)
- Slot Machine (NA)
- Slot Racers (NA)
- Smurf: Rescue in Gargamel's Castle (NA)
- Smurfs Save the Day (NA)
- Sneak 'n Peek (NA)
- Snoopy and the Red Baron (NA)
- Snow White and the Seven Dwarfs (Prototype)
- Solar Fox (NA)
- Solar Storm (NA)
- Solaris (NA)
- Sorcerer (NA)
- Sorcerer's Apprentice (NA)
- Space Attack (NA)
- Space Canyon (NA)
- Space Cavern (NA)
- Space Invaders (NA)
- Space Jockey (NA)
- Space Robot (EU)
- Space Shuttle: A Journey into Space (NA)
- Space Tunnel (NA)
- Space War (NA)
- Spacechase (NA)
- SpaceMaster X-7 (NA)
- Spider Fighter (NA)
- Spider Maze (NA)
- Spider-Man (NA)
- Spiderdroid (NA)
- Spike's Peak (NA)
- Spinning Fireball (Prototype)
- Spitfire Attack (NA)
- Springer (NA)
- Sprint Master (NA)
- Spy Hunter (NA)
- Squeeze Box (NA)
- Squirrel (NA)
- Squoosh (Prototype)
- Sssnake (NA)
- Stampede (NA)
- Star Fox (NA)
- Star Gunner (BR)
- Star Raiders (NA)
- Star Ship (NA)
- Star Strike (NA)
- Star Trek: Strategic Operations Simulator (NA)
- Star Voyager (NA)
- Star Wars: Jedi Arena (NA)
- Star Wars: Return of the Jedi: Death Star Battle (NA)
- Star Wars: Return of the Jedi: Ewok Adventure (Prototype)
- Star Wars: The Arcade Game (NA)
- Star Wars: The Empire Strikes Back (NA)
- Stargate (NA)
- StarMaster (NA)
- Steeplechase (NA)
- Stellar Track (NA)
- Stone Age (NA)
- Strategy X (NA)
- Strawberry Shortcake: Musical Match-Ups (NA)
- Street Racer (NA)
- Stronghold (NA)
- Stunt Cycle (Prototype)
- Sub-Scan (NA)
- Submarine Commander (NA)
- Subterranea (NA)
- Suicide Mission (NA)
- Summer Games (NA)
- Super Baseball (NA)
- Super Breakout (NA)
- Super Challenge Baseball (NA)
- Super Challenge Football (NA)
- Super Cobra (NA)
- Super Ferrari (EU)
- Super Football (NA)
- Superman (NA)
- Surf's Up (Prototype)
- Surfer's Paradise: But Danger Below! (NTSC Conversion)
- Surround (NA)
- Survival Island (NA)
- Survival Run (NA)
- Sweat! The Decathlon Game (NA)
- Sword Fight (NA)
- Sword of Saros (NA)
- SwordQuest: EarthWorld (NA)
- SwordQuest: FireWorld (NA)
- SwordQuest: WaterWorld (NA)

### T (40 titles)
- Tac-Scan (NA)
- Tanks, But No Tanks (NA)
- Tapeworm (NA)
- Tapper (NA)
- Tax Avoiders (NA)
- Taz (NA)
- Telepathy (Prototype)
- Tempest (Prototype)
- Tennis (NA)
- Test Pattern (NA)
- The Texas Chainsaw Massacre (NA)
- The A-Team (Prototype)
- The Activision Decathlon (NA)
- The Berenstain Bears (NA)
- The Challenge of Nexar (NA)
- The Earth Dies Screaming (NA)
- The Entity (Prototype)
- The Lord of the Rings: Journey to Rivendell (Prototype)
- The Music Machine (NA)
- The Official Frogger (NA)
- Threshold (NA)
- Thunderground (NA)
- Thwocker (Prototype)
- Time Pilot (NA)
- Time Warp (NA)
- Title Match Pro Wrestling (NA)
- Tomarc the Barbarian (NA)
- Tomcat: The F-14 Fighter Simulator (NA)
- Tooth Protectors (NA)
- Towering Inferno (NA)
- Track and Field (NA)
- Treasure Below (NTSC Conversion)
- Treasure Island (EU)
- Trick Shot (NA)
- Tron: Deadly Discs (NA)
- Tuby Bird (EU)
- Tunnel Runner (NA)
- Turbo (Prototype)
- Turmoil (NA)
- Tutankham (NA)

### U (3 titles)
- UFO Patrol
- Universal Chaos (NA)
- Up 'n Down (NA)

### V (11 titles)
- Vanguard (NA)
- Vault Assault (NA)
- Venetian Blinds (Visual Demo)
- Venture (NA)
- Video Checkers (NA)
- Video Chess (NA)
- Video Jogger (NA)
- Video Life (NA)
- Video Olympics (NA)
- Video Pinball (NA)
- Video Reflex (NA)

### W (17 titles)
- Wabbit (NA)
- Walker (EU)
- Wall Ball (NA)
- Wall Break (EU)
- Wall-Defender (NA)
- Warlords (NA)
- Warplock (NA)
- Weltraumtunnel (EU)
- Wing War (NTSC Conversion)
- Wings (Prototype)
- Winter Games (NA)
- Wizard (Prototype)
- Wizard of Wor (NA)
- Word Zapper (NA)
- Words-Attack (Prototype)
- World End (NA)
- Worm War I (NA)

### X (3 titles)
- X-Man (NA)
- Xenophobe (NA)
- Xevious (Prototype)

### Y (1 title)
- Yars' Revenge (NA)

### Z (4 titles)
- Z-Tack (NA)
- Zaxxon (NA)
- Zoo Fun (NA)
- Zoo Keeper Sounds (Prototype)

---

## Download Instructions

For the complete collection with all files, visit the Archive.org page:

https://archive.org/download/atari-2600-champion-collection-updated

**Note**: Archive.org's torrent feature may not work reliably with large collections. Direct download is recommended for best results. Consider using a download manager like JDownloader 2's Link Grabber feature for reliable, fast downloads.

---

## Version History

- **Updated Version** (2022): Complete re-work with 57 new titles, upgraded revisions, and cleaner organization
- **Original Collection**: Earlier version with fewer games and less organization

---

## Contributing

This collection is maintained as a preservation project. For suggestions, corrections, or to contribute to the Retro Game Champion community, visit retrogamechampion.com.

---

*Preserving video game history, one ROM at a time.*
