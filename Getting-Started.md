## The MiniGame class

Your Minigame should extend the class `MiniGame`. This class has some abstract methods which you have to implement:
- `registerModes` use this to register your GameModes
- `getDefaultMode` return your default GameMode (This will can be used as a fallback value)
- `getWorldPrefix` The Prefix used for Arena Worlds (The name does not matter that much, but it should not collide with other MiniGame Plugins!)
- `getName` The Name of your MiniGame

## The Mode class

As seen above, you have to create a Mode class too. This class has to extend `MiniGameMode`. You can use modes to create (slightly) different versions of your MiniGame e.g. 1v1v1v1, 2v2, a mode with very short rounds, multiple lifes, etc...

You have to implement two abstract methods. `getName` simply returns the name of the mode. `getStartingState` should return your starting GameState.

## GameStates

### What are GameStates and why should you use them?

Basically, a GameState defines the current state of the game. Those states can be something like waiting in a lobby, actually playing, a sudden death, etc...

GameStates may not be that useful for very small projects, but they are really powerful when it comes to reentering a gamestate. Let's say you are creating a Mario Party Plugin. You have multiple minigames in your MiniGame. Now you can have a state for the overworld (rolling the dice etc.) and one for every minigame. The overworld state calls one of the minigame states. And after the minigame is over, it switches back to the overworld state.

Additionally, you don't have to worry about cancelling runnables.

### Generic design

First of all, you will notice that `GameState` is a generic class which takes a subclass of `GameData`. The `data` attribute of your GameState will hold an instance of the class you specify in the generic parameter. This generic design is used because this way you can access important data via `data.value` instead of needing to cast to your custom Data class.

If you are scared of generics or don't like how the code looks here is what to do:
- create a class that extends your data class (`YourData`)
```
public abstract class YourBaseState extends GameState<YourData> {

}
```
- And then simply extend this subclass which might hold as many extra values as you like to make your life easier.

### How to use

You have to implement / override `onUpdate` which will be called every second. If you want, you can override `onStart` and `onEnd` as well. Those are useful for initializing and cleaning the state (removing bossbars, etc.). 

`onUpdate` returns the GameState which will be used for the next iteration. So if you want to keep the current gamestate, simply `return this`. If you want to switch to another gamestate `return new OtherState(this)`.