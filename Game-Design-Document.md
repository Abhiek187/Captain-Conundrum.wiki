Welcome to the Captain-Conundrum wiki!

## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Aesthetics
- Challenge: The game gets more difficult as it progresses. Players compete for a high score that they will constantly try to beat.
- Expression (after MVP): Players can customize their vehicle to their unique tastes.

#### Gameplay Mechanics
The player is in a spaceship (and other vehicles after MVP) shooting down obstacles like meteoroids, rockets, and UFOs. Points are added every time one of these things is hit. Players take damage whenever their vehicle hits another object. Too much damage will result in loss.

#### Dynamics
In order to get a good score, players will have to try to shoot as many things as possible without having to dodge too many obstacles. The game gets tougher over time as the whole stage moves faster, causing the player to balance between shooting and dodging

[Back to top ^](#)

---

### Technical

#### Scenes
![Early Build](https://github.com/Abhiek187/Captain-Conundrum/blob/master/prototype_TitleScreen.jpg)
![Early Build](https://github.com/Abhiek187/Captain-Conundrum/blob/master/prototype_Options.jpg)
![Early Build](https://github.com/Abhiek187/Captain-Conundrum/blob/master/prototype_SpaceScene.jpg)
* MainMenu - The game starts with a title screen to prompt the player to start. (After MVP) leaderboards, achievements, and settings can be accessed through here.
* Options - The player has access to other features, including configuring the controls, customizing the vehicle, toggling music, and (after MVP) viewing leaderboards and achievements.
* SpaceScene - The first level takes place in space with the player taking control of a spaceship and facing obstacles like the ones listed above. This scene ends after a certain period of time has passed.
* (After MVP) the next few scenes will take place in other settings like in the air, streets, or underwater. The vehicle and obstacles will change to coincide with the level's environment, and like the space level, will end after a certain period of time.
//Player, Enemies, etc...

#### Controls/Input
To move the vehicle, players have to subtly tilt the screen left and right. They tap the screen to shoot projectiles to destroy enemies and obstacles.

#### Classes/SKS
* Classes
  * AppDelegate - controls what the player sees on screen and can interact with
  * Character - manipulates how the player interacts with the scene
  * MainMenu - handles the logic of the title screen
  * GameScene - handles the logic of the gameplay levels
  * GameOver - handles logic of the game over screen
  * GameViewController - controls how the game is loaded on screen
  * MSButtonNode - provides resources to include buttons in game scenes
  * CGFloat+Extensions - provides more functions for SpriteKit
* SKS
  * MainMenu.sks - title screen and settings
  * SpaceScene.sks - space gameplay scene
  * GameOver.sks - game over screen
  * Animations.sks - animations for enemies and other aesthetics
  * Actions.sks - other possible animations and transitions
  * Poof.sks - particle effects for explosions

[Back to top ^](#)

---

### MVP Milestones
The goal is to create a title screen and space level with a working algorithm.

#### Week 1
_planning your game_
* Team Hackathon
* Get art assets and music for scenes

#### Week 2
_finishing a playable build_
* Have basic space scene layout ready
* Main menu, settings, and space scene ready
* World scrolling
* Setup tutorial section
* Get core gameplay mechanic done (controls and collision detection)
* Add enemies
* End level/Have a scoring system w/ high score
* Implement health bar

#### Week 3
_debugging and tweaking_
* Debugging and user testing begins
* Start listening to feedback
* Develop algorithm for gameplay
* Create a loop for space scene and increase difficulty
* Add animations
* Create particle effects for obstacles and vehicle

#### Week 4
_completing the MVP_
* All scenes transition properly
* Add functionality to options
* Include Launch Screen
* Add music and sound effects
* Add power ups

#### Week 5
_starting the polish_
* All scenes look aesthetically pleasing
* Tweaking gameplay balance
* Release 1st version publicly

#### Week 6
_submitting to the App Store_
* Complete all finishing touches
* Look at reviews
* Prepare game pitch
* Demo Day!

[Back to top ^](#)