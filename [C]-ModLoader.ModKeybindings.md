* Modifiers: `public abstract`
* Inherits/Implements: Nothing

The base class for each mod's keybindings. Not required per se for the mod keybindings to work, but heavily recommended.

# [M] ModKeybindings.SetupKeybindings<T>

* Modifiers: `protected static`
* Type: `T`
* Arguments:
  - `ModLoader.Mod mod` - the instance of your mod that you're initializing the keybinds for.
* `T` must inherit from ModKeybindings

Tries to read the file `keybindings.txt` and resolve it into an instance of `T`. If the file doesn't exist, creates a new instance.
Then, calls the method `ModLoader.ModKeybindings

Should be called from `ModLoader.Mod.LoadKeybindings`.