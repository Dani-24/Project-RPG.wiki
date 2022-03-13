# Technical Design Document:

## Index
* [Technical Goals](https://github.com/Dani-24/Project-RPG/wiki/TDD-(Technical-Design-Document)#technical-goals)
  * [Features](https://github.com/Dani-24/Project-RPG/wiki/TDD-(Technical-Design-Document)#features)
  * [Graphics and audio](https://github.com/Dani-24/Project-RPG/wiki/TDD-(Technical-Design-Document)#graphics-and-audio)
* [Technical Risks](https://github.com/Dani-24/Project-RPG/wiki/TDD-(Technical-Design-Document)#technical-risks)
* [Specifications](https://github.com/Dani-24/Project-RPG/wiki/TDD-(Technical-Design-Document)#specifications)
* [Software for developing](https://github.com/Dani-24/Project-RPG/wiki/TDD-(Technical-Design-Document)#software-for-developing)
* [External libraries](https://github.com/Dani-24/Project-RPG/wiki/TDD-(Technical-Design-Document)#external-libraries)
* [UML](https://github.com/Dani-24/Project-RPG/wiki/TDD-(Technical-Design-Document)#uml)
* [Guides](https://github.com/Dani-24/Project-RPG/wiki/TDD-(Technical-Design-Document)#guides)
  * [Nomenclatures](https://github.com/Dani-24/Project-RPG/wiki/TDD-(Technical-Design-Document)#nomenclatures)
  * [Organization](https://github.com/Dani-24/Project-RPG/wiki/TDD-(Technical-Design-Document)#organization)
* [Branches](https://github.com/Dani-24/Project-RPG/wiki/TDD-(Technical-Design-Document)#branches)
* [Releases](https://github.com/Dani-24/Project-RPG/wiki/TDD-(Technical-Design-Document)#releases)

## Technical Goals

### Features
Our goal is to create a 2D role playing game (RPG) that uses a turn-based combat system. It will use a 32-bit pixel art style and the action will take place on tilemaps, where free movement will be applied. A third-person camera with an orthogonal top-down view will be used. When the player comes into contact with an enemy, he will enter into combat and control up to 4 characters, being able to attack in a normal or special way, defend himself or use objects. Additionally, these items can be obtained from shops or as rewards after completing quests or defeating enemies. A system of levels, statistics, weapons, armor, checkpoints and dialogues will also be implemented.

### Graphics & audio
The game will have a resolution of 1920x1080p and would have an adjustable framerate of 30 or 60 fps. The tiles would be 32x32 pixels and 50x50 tiles would be used per level, with a total of 20 levels to overcome. Four of these will be special boss rooms which will become safe zones later. The images used in the game will use a _.png_ format.

The font that we will be using in the texts is [DungeonFont Regular](https://vrtxrry.itch.io/dungeonfont), by _0x72_.

In the audio section, we will be using .ogg files to load music and .wav files to load sound effects. Also, we will use these files in different audio channels, which allow us to reproduce more than one at a time.

## Technical Risks
As we do not have much experience in certain areas, we expect to have some trouble when doing the next things:
 - Scaling in game stats and difficulty.
 - Implementing AI.
 - Implementing the combat system.
 - Implementing objects

## Specifications 
To play the game we need a computer with a screen, keyboard and mouse. Optionally, the keyboard and mouse can be replaced by a controller. Below are the minimum requirements that would be needed to play and the recommended requirements to enjoy an optimal experience without worrying.
| Hardware      | Minimum Requirements | Recommended Requirements |
| ------------- | ------------- | ------------- |
| CPU  | Intel Core i3  | Intel Core i5-11400F 2.6GHz |
| GPU  | Integrated  | Asus GeForce GTX 1050 Ti 4GB |
| RAM | 4GB  | 8GB |
| System | Windows x64  | Windows x64 |
| OS | Windows 7  | Windows 8 |
| Free space on disc | 200MB  | 500MB |

## Software for developing

## External libraries

## UML

## Guides

### Nomenclatures

### Organization

## Branches

## Releases