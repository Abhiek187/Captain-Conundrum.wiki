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
- Expression: Players can adjust the controls and customize and their vehicle to their unique tastes.

#### Gameplay Mechanics
The player is in a spaceship (and other vehicles after MVP) shooting down obstacles like meteoroids, satellites, rockets, and UFOs. Points are added every time one of these things is hit. Players will lose points if any of the objects pass by them. They also take damage whenever their vehicle hits another object. Too much damage will result in loss. Every once in a while, a power up will come down to give players either rapid fire, a spread shot, health, or invincibility.

#### Dynamics
In order to get a good score, players will have to try to shoot as many things as possible without having to dodge too many obstacles. The game gets tougher over time as the whole stage moves faster, causing the player to balance between shooting and dodging. They will also have to wait periodically for the power ups to come down to help ease the situation.

[Back to top ^](#)

---

### Technical

#### Scenes
![Release Build](https://github.com/Abhiek187/Captain-Conundrum/blob/master/Title%20Screen.PNG)
![Release Build](https://github.com/Abhiek187/Captain-Conundrum/blob/master/Options.PNG)
![Release Build](https://github.com/Abhiek187/Captain-Conundrum/blob/master/Space%20Scene.PNG)
* MainMenu - The game starts with a title screen to prompt the player to start. The settings can also be accessed through here. There is even an easter egg that involves shooting the game title.
* Options - The player has access to other features, including configuring the controls, customizing the vehicle, toggling music, and (after MVP) viewing leaderboards and achievements. Information is saved between play-throughs.
* SpaceScene - The first level takes place in space with the player taking control of a spaceship and facing obstacles like the ones listed above. The scene loops indefinitely. (After MVP) This scene ends after a certain period of time has passed to move on to the next scene.
* (After MVP) the next few scenes will take place in other settings like the air, streets, and underwater. The vehicle and obstacles will change to coincide with the level's environment, and like the space level, will end after a certain period of time.

#### Controls/Input
To move the vehicle, players have to subtly tilt the screen left and right. They tap the screen to shoot projectiles and destroy enemies and obstacles. They can also hold down to continuously fire. Players can pause whenever they need to. (After MVP) players have the option to move with a joystick.

#### Classes/SKS
* Classes
  * AppDelegate - controls how the game interacts with background UI or third-party software
  * MainMenu - handles the logic of the title screen
  * GameScene - handles the logic of the gameplay levels
  * Options - handles the logic of the options screen
  * GameViewController - controls how the game is loaded on screen
  * MSButtonNode - provides resources to include buttons in game scenes
  * CGFloat+Extensions - provides more functions for SpriteKit
  * JoystickNode - provides resources for joystick support
* SKS
  * MainMenu.sks - title screen
  * SpaceScene.sks - space gameplay scene
  * Options.sks - settings screen
  * Actions.sks - animations for all objects
  * Fire.sks - particle effects for thrusters in rocket and spaceship

[Back to top ^](#)

---

### MVP Milestones
The goal is to create a title screen and space level with a working algorithm. I got more done than expected and was able to include power ups, sound, and functionality in the settings outside of game center compatibility and joystick support.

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
* Add game center compatibility
* Include Ishawn's joystick
* Prepare game pitch
* Demo Day!

[Back to top ^](#)