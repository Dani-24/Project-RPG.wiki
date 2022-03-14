# GUI Design Document

## Index
- [Introduction](https://github.com/Dani-24/Project-RPG/wiki/GUI-Design-Document#introduction)
- [Flow Diagram](https://github.com/Dani-24/Project-RPG/wiki/GUI-Design-Document#flow-diagram)
- [GUI sketches](https://github.com/Dani-24/Project-RPG/wiki/GUI-Design-Document#GUI-sketches)
- [References](https://github.com/Dani-24/Project-RPG/wiki/GUI-Design-Document#References)

## Introduction
The purpose of this document is to show the different concepts we will use for the GUI of our project through sketches and diagrams.

## Flow Diagram


## GUI sketches
### Main menu 



| **Scene** | **Sketch/Diagram** | 
| :--------: | :--------: | 
| Main menu | ![main](https://user-images.githubusercontent.com/79161102/158032643-d37ba2c8-8422-43b9-9b54-9e2de61698e9.png) | 
| | ![main](https://user-images.githubusercontent.com/79161102/158072276-69edd502-f477-4760-bd53-e655f8a9028e.png) |
| **Layout** | **Description** | 
| Continue | if you have played before, start the game directly from the last checkpoint. |
| New game | start a new game from zero. | 
| Config | Clicking opens the Configuration menu. | 
| Credits | shows the credits of those who worked on the project and the license. | 
| X | Close the game |

| **Scene** | **Sketch/Diagram** |
| :--------: | :--------: |   
| Configuration | ![SETTINGS](https://user-images.githubusercontent.com/79161102/158043501-a580ca1b-4707-4e99-93e2-088ec98a70ce.png) | 
|  | ![config](https://user-images.githubusercontent.com/79161102/158072283-e204ab8b-6715-4507-ac5a-14d659ab4e16.png) |
| **Layout** | **Description** | 
| Music | Controls the intensity of Music |
| SFX | Controls the intensity of SFX |
| Full screen | Allows switching between full screen and minimized screen  |
| Vsync | enable or disable Vsync |
| FPS | switch between playing at 30 or 60 FPS |
| X | returns to the last scene |

| **Scene** | **Sketch/Diagram** |  
| :--------: | :--------: | 
| HUD in game | ![in game](https://user-images.githubusercontent.com/79161102/158076412-33a6b0cd-86c0-43bd-b8b4-e90c7c8ec30a.png) | 
| **Layout** | **Description** | 
| Pause Button( ll ) | Pause the game and opens the pause menu |
| On top | On top shows each member of the party with their amount of PS and PM |
| Right top | Shows which floor we are on and our amount of gold and gems.  |
| Bottom left | Shows the action controls that the player can do |

| **Scene** | **Sketch/Diagram** |  
| :--------: | :--------: | 
| Pause Menu |![pause](https://user-images.githubusercontent.com/79161102/158061499-33b0e5a1-b9ed-476b-af43-4e12c3af03fe.png) | 
| | ![paused](https://user-images.githubusercontent.com/79161102/158072257-851887eb-c399-4c3a-9ebb-eba9ab273bb9.png) |
| **Layout** | **Description** | 
| Party | Opens the party menu |
| Inventory | Opens the inventory |
| Return to town | Returns to the town |
| Resume | Resume the game |
| Settings | Opens the Settings menu |
| Save | Saves the game from the point where you are now |
| Load | Load from the last checkpoint |
| Exit the game | Close the game |
| ![image](https://user-images.githubusercontent.com/79161102/158082233-cc06af54-e065-4e15-a2fd-9ea6d1dcdf9d.png)| The arrow indicates where you are preselecting  |

| **Scene** | **Sketch/Diagram** |
| :--------: | :--------: |   
| HUD while main chracter talks | ![text](https://user-images.githubusercontent.com/79161102/158062116-6f2557f9-da11-4413-a21c-27f14bf81ec4.png) | 
| HUD while other chracter talks | ![chartext](https://user-images.githubusercontent.com/79161102/158075366-eb5fb71e-35f2-4af9-8dea-7d71c6d179f6.png) |
| **Layout** | **Description** | 
| Next | The conversation moves forward |
| Down box | where the text narrated by the characters will be shown. |

| **Scene** | **Sketch/Diagram** |  
| :--------: | :--------: | 
| Inventory | ![inventory](https://user-images.githubusercontent.com/79161102/158084060-023bd70a-7131-4379-b2ac-55157a3ec61f.png) | 
|  | ![inventoryd](https://user-images.githubusercontent.com/79161102/158084673-941edc74-c2f2-4abc-8411-4bc8933a126f.png) |
| **Layout** | **Description** | 
| At the Left | Displays the status information of the equipment. |
| Heal item list | There will be a list of life items with the quantity available. |
| Item selected & description | a picture of the object is shown in large format with a description of what it does. |
| ![image](https://user-images.githubusercontent.com/79161102/158083530-6dea8062-3c2c-49ae-ac42-01c3a0ca6541.png) | The white square indicates which tab is being selected |
| X | Returns to the pause menu |

| **Scene** | **Sketch/Diagram** |  
| :--------: | :--------: | 
| Party | ![inventori](https://user-images.githubusercontent.com/79161102/158075256-b54f7f6e-dcdd-4d77-855c-11efdc0ac58b.png) | 
| | ![partyd](https://user-images.githubusercontent.com/79161102/158084857-ad68ef8e-d781-4a21-89f3-acb0a7dcf10a.png) |
| **Layout** | **Description** | 
| ![image](https://user-images.githubusercontent.com/70697960/158083788-1cc709c9-c426-429b-8cdf-fae829877d59.png) | The white square indicates the selected character |
| HP | Health points|
| MP | Mana point |
| EXP | Experience you have to take it to the next level |
| Stats | Will show character's stats |
| History | Will show character's history |

| **Scene** | **Sketch/Diagram** |  
| :--------: | :--------: | 
| HUD in combat | ![combat](https://user-images.githubusercontent.com/79161102/158043547-79e6c8de-7007-4b8b-8915-6a28185d5832.png) | 
| HUD in combat, Special attack activated | ![special](https://user-images.githubusercontent.com/79161102/158043552-01b83d55-cd90-4154-b72b-489be2f65e53.png) |
| | ![loop](https://user-images.githubusercontent.com/79161102/158070652-c7a4e754-7b20-46c9-b5e9-34c6a25d6302.png) |
| **Layout** | **Description** | 
|  ![image](https://user-images.githubusercontent.com/70697960/158084096-26bcd86b-1cf5-484d-a77f-d8ea1ba5d6e8.png) | The white square indicates the selected character |
| Top part | Status of each party member  |
| The right side of the stats  | current and next turn |
| Action's box | Choices for the player |
| Red bar | Enemy's health |
| Especial | Only comes out in certain situations |


# References
| Game | Reference |
| :--------: | :--------: | 
| Persona 5 Royal | ![Persona 5 Royal_20220304201524](https://user-images.githubusercontent.com/79161102/158085058-607e9dab-80ed-476c-8af5-188a814266c4.jpg) |
| | ![Persona 5 Royal_20220304193039](https://user-images.githubusercontent.com/79161102/158085400-bc64ac32-f436-4daa-8ca7-656c8cc31143.jpg) |
| Dragon quest XI | ![WhatsApp Image 2022-03-06 at 18 23 44](https://user-images.githubusercontent.com/79161102/158085354-4ad57048-6b8f-4f88-9770-2eb54becadcd.jpeg) |
| Dragon quest IX | ![WhatsApp Image 2022-03-06 at 18 10 04](https://user-images.githubusercontent.com/79161102/158085438-0ccab993-a9a8-4074-9c54-7e80f1e859e1.jpeg)|
| [FF tactics(article)](http://www.destinorpg.es/2017/07/final-fantasy-tactics-20-anos-de-reinado.html) | ![image](https://user-images.githubusercontent.com/79161102/158085704-8146e9fe-306b-4377-b6c4-181151968fbd.png) |





 