This section includes more implementational details. Any vanilla field and method names will be using [Yarn mapping names](https://github.com/FabricMC/yarn) as they're unencumbered.

## Cape provider

Historically, Kappa v. 3.0.0 was intented to have multiple cape providers for a one-size-fits-all. This would include Mantle, MinecraftCapes, Wynntils, LabyMod, and even Lunar Client with a bit of reversing, however that was dropped in favor of keeping only OptiFine. The upside of this is that the provider (OptiFine) is completely separate from any code handling integration with the videogame.

The cape provider is defined in `hibiii.kappa.Provider` and defines the following fields and methods:

  - **`void loadCape(GameProfile, CapeTextureAvailableCallback)`**\
    `loadCape` first checks if the cape has already been loaded to prevent it from being downloaded again. Then, the provider attempts to download with `tryUrl()`, first from the secure URL at `https://optifine.net/capes/<username>.png` but if that's unavailable, then try with `http://s.optifine.net/capes/<username>.png`, where historically has been used but does not support HTTPS. The callback is used to put the cape texture into the player profile. This workflow is pushed onto the main thread to prevent stutters.

  - **`boolean tryUrl(GameProfile, CapeTextureAvailableCallback, String)`**\
    `tryUrl` attempts the full workflow of retrieving a cape. It reads the contents of the URL given by the string, turns into an image, uncrops it with `uncrop`, resizes into a power of 2, and registers this texture. The `Identifier` for this cape is stored, and the callback provided is called. For logic's sake, it returns `true` if it could successfully get a cape, or check if the player doesn't have one, or it returns `false` if it fails to connect, as a signal to retry.

  - **`NativeImage uncrop(NativeImage)`**\
    `uncrop` takes an input image and pads it such its dimensions are powers of two because the original images are cropped. The workflow is as follows:
     1. Calculate the pixel density ratio from input:expected ratio, rdpx = ⌈ h ÷ 32 ⌉, known as `zoom` in the code. The height is used because some OptiFine server implementations don't use elytra textures, but cape textures with or without elytra don't go taller than 32 pixels.
     2. Create a new `NativeImage` with width w' = 64 × rdpx and height h' = 32 × rdpx.
     3. Individually copy each pixel from the old image to the new image, anchoring the old one to the top left. This is a workaround for `NativeImage.copyFrom()`.
     4. Return the new image.

  - **`String getChangeUrl(Session)`**\
    `getChangeUrl` returns an URL where the current player can change their OptiFine cape. It does more than generate a change URL because OptiFine uses vanilla auth, and vanilla auth requires the username, the UUID, and randomly generated salt. No login details are required as long as you have a valid Minecraft session.

## Cape injection

Cape injection is done by mixing into `PlayerListEntry`, and calling the provider to load the cape from the shadowed `GameProfile`. The injection is defined in `hibiii.kappa.mixin.PlayerListEntryMixin`. The callback that's required simply saves the `Identifier` to the cape texture onto the profile's textures map if there's no cape already present. This check makes sure an official vanilla cape isn't overwritten by an OptiFine cape.

## Cape editor button

Inserting the cape editor button onto the skin customization screen is done with a mixin into `SkinOptionsScreen` and code inserted at the end of init. The inserted code is only a button, on the very bottom right corner with five pixel padding on both sides. The button is set to open a web browser with the URL to the editor provided. Additionally, the button text is a translatable text where the key isn't a more traditional `kappa.cape_editor`, but a deliberately much more human legible `Open Cape Editor...` because Fabric API's Resource Loader may not be present to load the localization files and indeed, without them, only the key is displayed. The button is defined in `hibiii.kappa.mixin.SkinOptionsScreenMixin`.

## Displaying the cape

There's no Kappa-specific code to display the cape, as, instead, it relies on the vanilla code to render capes, a simple check to see if the cape is there, regardless of source. Because of this, giving a player a cape in game is as simple as assigning a texture to their profile, which is exactly what Kappa does during cape injection.