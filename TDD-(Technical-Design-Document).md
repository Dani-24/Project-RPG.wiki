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

| Icon | Software | Version | Description | Why are we using this software |
| ------------- | ------------- | ------------- |------------- |------------- |
| ![visualIcon](https://iconarchive.com/download/i98390/dakirby309/simply-styled/Microsoft-Visual-Studio.ico)| Microsoft Visual Studio  | 17.1 (2022) |Microsoft Visual Studio is a free integrated development environment (IDE) used by many web or software developers to create their web pages. It allows working with multiple programming languages ​​such as C++, C#, Visual Basic .NET, F#, Java, Python, Ruby, PHP and XML. | We need this to write the game code, mostly in C++ language. |
| ![githubIcon](https://upload.wikimedia.org/wikipedia/commons/thumb/a/ae/Github-desktop-logo-symbol.svg/1024px-Github-desktop-logo-symbol.svg.png)| Github Desktop | 2.9.6 | Github is the most used development platform in the world. It is ideal for several people to work on the same software at the same time, from different parts of the world. It offers many possibilities such as separating development into branches, publishing a web page or wiki, and having a registry of versions and releases, among other things. |It allows all the members of the project to collaborate in its development in a comfortable and practical way, being able to upload modifications in different branches and finally combine our advances. |
| ![tiledIcon](https://dashboard.snapcraft.io/site_media/appmedia/2018/03/tiled-logo-256.png) | Tiled | 1.8.2 |Tiled is a free program focused on creating 2D tiled maps. Its first official version was published in 2017 and since then it has become a very useful and popular tool, in addition to offering different options such as extra information in each tile, which can be used in the video game code. | It allows us to create the game maps in a very comfortable way, using Tiles. |
| ![piskelIcon](https://alternativas-a.com/wp-content/uploads/piskel.png) | [Piskel](https://www.piskelapp.com) | 0.14.0 | Piskel is an online free-to-use tool to make pixel art. It allows you to use different layers, make sprite animations and directly export your work into pngs. | As we are making a pixel art game, this software is perfect for us to design characters, enemies and more. |
| ![PhotoshopIcon](https://icon-library.com/images/icon-photoshop/icon-photoshop-12.jpg) | [Photoshop](https://www.adobe.com/es/products/photoshop/landpb.html?mv=search&mv=search&sdid=LZ32SYVR&ef_id=CjwKCAiA1JGRBhBSEiwAxXblwbnqfBBWndV9IGpODq0mu4--PN_lVF-Pd-vuCGtpStUVlOmB9fNughoC-uoQAvD_BwE:G:s&s_kwcid=AL!3085!3!441887029672!e!!g!!photoshop!1445901735!56657232416&gclid=CjwKCAiA1JGRBhBSEiwAxXblwbnqfBBWndV9IGpODq0mu4--PN_lVF-Pd-vuCGtpStUVlOmB9fNughoC-uoQAvD_BwE) | Adobe Photoshop 2020 | Photoshop is one of the biggest and known image editors with illustration capabilities. Its also a paid product from Adobe. | When editing an image, photoshop is always your best partner. 
| ![photopeaIcon](https://www.photopea.com/promo/thumb256.png) | [Photopea](https://www.photopea.com) | Online Software | Photopea is an online tool for image editing | More or less the same functionality that photoshop grants us. |
| ![paintIcon](https://i.pinimg.com/originals/e1/e6/b4/e1e6b4856d178ad56149b5d0a70a3370.jpg) | Paint | v21H2 for Windows 10 | Paint is a free-to-use simple painting tool that comes preinstalled with all Windows versions. It allows you to paint with simple and limited tools. | This tool is simple and fast, and allow us to make concept arts, workflows & UIs when searching for ideas.  |
| ![audacityIcon](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e2/Audacity_Logo_nofilter.svg/2048px-Audacity_Logo_nofilter.svg.png) | [Audacity](https://audacity.es) | v3.1.3 | Audacity is a free open source software for audio editing and recording. It allows everybody to edit, fade, cut, filter and more audio options. | The main use in our project for Audacity is to cut audio files, change the volume to certain sounds and also to convert files into .ogg or .wav if it's needed. |
| ![jsfxr](https://sfxr.me/logo.svg) | [jsfxr](https://sfxr.me) | Online software | Jsfxr is a free online 8-bit sound maker which allows you to create sound effects for your game. You can create sounds mixing tons of options or you can just random pick some premade sound generators. | As the 8-bit sound fits with our game idea, we will use jsfxr for a lot of sounds as movement, attacks and items. |
| ![boscaIcon](https://i.ytimg.com/vi/fZeZ75gM9p4/maxresdefault.jpg) | [Bosca Ceoil](https://boscaceoil.net) | v2.0 | Bosca Ceoil is a super simple tool for creating music. Is free to use and targeted to indie games developers and beginners in music creation. | As we are the main targets of this program it that why we are going to use it. It allows us to make simple songs with a lot of retro-looking intrument sounds. |
| ![flStudioIcon](https://static.wikia.nocookie.net/logopedia/images/3/35/FL_Studio_20_Icon.png/revision/latest?cb=20181204192927) | [Fl Studio](https://www.image-line.com/fl-studio/) | v20.7.2 | FL Studio is a profeshional tool to compound music, as it allows musicians to connect their electrical instruments directly to the program. This is a paid software but it has a free trial version. | This program is the profesional version of Bosca Ceoil, as we are not profeshional musicians we will use this program just for some simple cool tunes. |

## External libraries

## UML

## Guides

### Nomenclatures

### Organization

## Branches

## Releases