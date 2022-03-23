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

- **SDL:** library that, among other things, allows us to create the game window, render its elements and detect the player's inputs.
- **SDL_Image:** SDL extension to be able to load and display images in the game.
- **SDL_Mixer:** SDL extension to be able to load and play audios in the game.
- **SDL_TTF:** SDL extendion that allows loading fonts and displaying text.
- **Pugi XML:** library that allows us to implement the maps created in Tiled in the game.

## UML

The code will follow a structure typical of an entity system. Starting from some basic definitions and libraries, we will create some modules that will allow us to develop the video game. The main elements of this will be derived from entities. Finally, it will also be necessary to use various GUI elements.

![image_uml](https://user-images.githubusercontent.com/79161140/159665744-a6c3c1b2-3368-4357-b9fb-a89e058085ef.png)

## Guides

### Nomenclatures
 - The **images**, **audios** and **maps** that we use must follow the _snake_case _convention (for example: _**character_walking.png**_).

 - _**.h**_ and _**.cpp**_ files, **classes**, **enum **or** enum classes**, and **functions** will be written using _PascalCase _(for example: _**FadeToBlack**.cpp_, _class **FadeToBlack**_, _enum class **MainState**_, or _bool **PreUpdate()**_).

 - Element **definitions** and **enum** or **enum class** types will use _ALL_CAPS_SNAKE_CASE_ (for example: _#define **MAX_LISTENERS** 10_ or **_AWAKE_**).

 - **Variables** and **pointers** will be in _camelCase _(for example: _bool **isAlive** = “true”_ or _Animation* **currentAnimation**_).

 - Lastly, the **structs** will have _Pascal_Snake_Case_ (for example: _**SDL_Texture**_).

### Organization

 - Use **English** throughout the project, both for names and comments.

 - Use **full names** in case of confusion (_int position_ instead of _int pos_).

 - Briefly **comment** on what each function does and, if not clear, what a variable means (on the line above).

 - In case of using temporary variables, _**i**_ will be used and, if more are needed, _**j**_, _**k**_, _**l**_, _**m…**_

 - Use **getters** and **setters** to modify values ​​of items in the game.

 - Leave **separation** with the operators. For example use _**a + b = 3**_ and not _a+b=3_.

 - In case you have to create a **template class**, use _**<class T>**_.

 - Booleans should, if possible, start with _is_ or _has _(for example: _bool **isAlive**_ or _bool **has_enery**_).

 - Use _**enum class**_ instead of _enum _and separate each element inside by lines and separated by commas. For example:

```
enum class EnemyStates
{
AWAKE,
sleep,
ANGRY
};
```

 - Use _**static_cast<type>(variable)**_ to change the type of a variable and _**dynamic_cast<particular class>(general class)**_ to pass from a general class to a particular one (for example, a general class would be _figure _and a particular class would be _triangle_).

 - Input variables must clearly indicate the element they represent. For example: void SetSize ( int **width**, int **height**);

 - Try to add all possible _**#includes**_ in _**.h**_ files and not in _.cpp_ files.

 - The functions and variables of a class must be separated into **two clear blocks**. The first will be for **functions** and the second for **variables**. Inside these, other smaller blocks can be identified to group elements of the same theme.

 - Functions must be declared in an **intuitive order** in the _.h_ file and must follow the same order in the _.cpp_ file. The constructor and destructor will always come first and the _bool CleanUp()_ will always come last. For example:

```
Player();
~Player();

bool Awake();
bool Start();

bool PreUpdate();
bool Update();
bool PostUpdate();

voidSetPosition();
void GetPosition();

void OnCollision(Collider * collision1, Collider * collision2);

bool SaveState();
bool LoadState();

bool CleanUp();
```

 - Variables should generally be grouped into blocks of the same type (_ints_ first, then _floats_, then _bools_), but there can be variables of different types in a group of the same theme. Also, if several variables are variants of the same concept, they must be grouped on the same line. In addition, the priority order regarding the 8 directions that the elements of the game can have (including diagonals if necessary) will be: left -> right -> up -> down -> left-up -> right-up -> left-down -> right-down. For example:

```
int_position;
int level;

floatspeed;
floatexperience;
float-gravity;

bool isAlive;
bool hasSword;

Animation animIdleLeft, animIdleRight, animIdleUp, animIdleDown;

SDL_Texture * textureIdleLeft, * textureIdleRight, * textureIdleUp, * textureIdleDown;

intlife;
float damage;
float defence;
int luck;
intvelocity;
bool isProtected;
```

 - **Initialize **the values ​​of the variables in the _**.cpp**_ file, not in the _.h_, following the same structure and order.

 - Use _**if (bool)**_ and _**if (!bool)**_ instead of if _(bool == true)_ and _if (bool == false)_.

 - Write function code using _Allman style_. For example:

```
if (bool)
{
[...]
}
```

 - Use the **curly braces** even if there is only one line inside the _if()_.

 - Whenever convenient, _**switch()**_ should be used instead of several _if()_ or _else if()_, especially when working with numbers or elements of a list.

 - Whenever several conditions are grouped together, this should be made clear using **parentheses**. Also, if the global parenthesis is very long, you have to separate the groups by lines so that they are **aligned**, using _tabs_ if necessary. For example:

```
if ( ( col1.type == PLAYER && col2.type == ENEMY ) ||
     ( col1.type == PLAYER && col2.type == ITEM  ) ||
     ( col1.type == PLAYER && col2.type == WALL  )
{
[...]
}
```

 - In case of using an _if()_ and _else()_, if there is a case in which some conditions cause the break of a loop, try to put it first.

 - Use **++i** in iterations to be more optimal, but **variable++** in other code increments.

 - **Separate functions** with an empty line, as well as leaving a line before and after **public:** or **private:** and their respective methods. Take into account the commented lines as well.

 - Lastly, it's important **not to delete** code without thinking. You can always leave the code commented in case it is useful in the future. To comment out the code, two sidebars _**//**_ will be used on each line, even if it is an entire block. We won't use _/*_ and _*/_ as this can be tricky to manage when we want to comment a block with another smaller block commented inside. In order not to comment all the lines of a block one by one, it is recommended to create a shortcut to automatically comment out an entire selection in this way.

## Branches

We will use a 3 main branch system in this project. The first _**dev**_ will handle the development of the game. Its purpose will be to add elements in each version until we have all the content we want implemented in the game. From time to time, once different objectives are met, the version of the project will be added to _master_.

The _**master**_ branch will be in charge of registering the versions of the game that are more or less stable, that meet a series of requirements. These versions will be the ones we use in the releases.

The last _**bugs**_ branch will be in charge of fixing the different errors in the game that appear during development, once they are detected by _master_. When fixed, these fixes will be pushed both to the _dev_ branch, which will continue to develop the game in parallel, and to _master_, where the version of the game will be updated.

Finally, from the _dev_ branch will grow other **small branches**, each one focused on a different element of the game. These will avoid problems in the case that several people modify the same piece of code in different versions within the same branch. Once the desired element is correctly implemented, these branches are incorporated back into the main _dev_ branch.

![image_branches](https://user-images.githubusercontent.com/79161140/159665814-efefa6c9-40dd-4629-ad18-16b94a1a6940.png)

## Releases

To create a release, create a folder called **“SuspiciousTeam_GameName_vX.X”**, where _X.X_ means the version of the game. In that folder you have to add the _**readme.md**_, the _**license**_ and a copy of the _**output**_ folder (renamed to the name of the game) of the project. 

Finally, within that _output_ copy, you have to add, along with the rest of the files, _**GameName.exe**_. We will obtain this executable in the Build->Release folder once we run the game in _Release mode_ from Visual Studio, having configured the linking of libraries correctly. 

Once the folder is ready, it is compressed in _.zip_ and added to the Github releases, putting as title _**Name of the RPG vX.X**_ and giving a brief description of this new version and its improvements. The release tag will correspond to the uploaded version.
