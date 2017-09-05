# Welcome to the NullEngine wiki!  

This wiki contains a break down of how to get started, a few example projects, and a breakdown of the major components.

## How to get started.

Currently the game engine is **VERY ALPHA**, and as such is not super easy to use. Currently Program.cs is the entry point for the program.

### Program.cs  

### THIS IS UP TO DATE AS OF 9-4-17  

The GameStateManager object is a state machine for the included demo game. While there are primatives for a StateManager, one is not necessary for a game. What is necessary is an iState object. Whatever iState is in Game.currentState is what is currently being run by the engine. All you have to do to switch what is currently rendered is switch what iState is in Game.currentState.  

An iState requires one list, and three functions.

* List<Action> updaters;
* void enter();
* void update();
* void addUpdater(System.Action toAdd);

enter and update are entirely up to you, but it is recommended to have some sort of state machine to make the game easier. See the GameStateManager as an example. The only line in the constructor that is **COMPLETELY NECESSARY** is  

updaters = new List<Action>();  

addUpdater MUST be the following:  

> public void addUpdater(Action toAdd)  
> {  
> updaters.Add(toAdd);  
> }  

Otherwise, everything else is up to you!