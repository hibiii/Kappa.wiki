## Intent

Kappa is aimed at bringing OptiFine capes to snapshots without being fragile to code changes perceived unrelated. It was spawned after Dragonostic's OF Capes mod broke in 1.17 snapshots due to the screen refactor (originally as a fork) and then also broke again because entity models were refactored, and their mod duplicated the cape code, as well as pretty much every other mod in the block at the time.

Kappa uses a much more direct approach of injecting the cape texture directly into the metaphysical player. Additionally, it doesn't override any texture, and does not register its own cape renderer whatsoever. Kappa's implementation is as close as you are going to get to vanilla.

## How to use

Kappa's only requirement is Fabric Loader. There's no settings that need to be set before being used. With Kappa installed, any players with an OptiFine cape will have it be shown. If you'd like an OptiFine cape, consider [purchasing one from sp614x](https://optifine.net/donate). This mod does not allow players without OptiFine capes to have them.

If you have an OptiFine cape and would like to change it, you'll have to go to the skin customization screen, and press the "Open Cape Editor" button on the bottom right corner. A web browser window will show up where you can edit your cape. You'll have to restart your game for it to take effect.

## Testing

Kappa is tested on every new snapshot when they are published, including experiments. Testing has three major points:

- **Whether Kappa does not crash the game.** This includes injection errors, and undefined methods. Most likely, crashes will be because the underlying game changed some code that Kappa relies upon.
- **Whether cape loading is working properly.** This includes players with capes having their capes load correctly, free of graphical corruption, and players without capes not having capes applied to them.
- **Whether the cape editor button launches a working cape editor.** It's been noted that the OptiFine cape editor is either a hit or a miss. If it launches the editor properly, then all is good. If it doesn't launch anything at all, or the cape editor is complaining of anything that's invalid, then maintenance must be done.