* Modifiers: `public abstract`
* Inherits/Implements: Nothing

The base class for each mod's keybindings. Not required per se for the mod keybindings to work, but heavily recommended.

# [M] ModKeybindings.SetupKeybindings\<T\>

* Modifiers: `protected static`
* Type: `T`
* Arguments:
  - `ModLoader.Mod mod` - the instance of your mod that you're initializing the keybinds for.
* `T` must inherit from ModKeybindings

Tries to read the file `keybindings.txt` and resolve it into an instance of `T`. If the file doesn't exist, creates a new instance.
Then, calls the method `ModLoader.ModKeybindings

Should be called from `ModLoader.Mod.LoadKeybindings`.


# [M] ModKeybindings.CreateUI_Keybinding

## (SFS.Input.KeybindingsPC.Key[], SFS.Input.KeybindingsPC.Key[], string)

* Modifiers: `public`
* Type: `void`
* Arguments:
  - `SFS.Input.KeybindingsPC.Key[] keys` - the current assigned keys. These objects' values will be directly changed by the keybinds manager if the player decides to rebind.
  - `SFS.Input.KeybindingsPC.Key[] defaultKeys` - the default keys to be assigned for each key provided in the previous argument.
  - `string displayName` - the label for these keybinds to use in the UI.

Registers the keys in `SFS.Input.KeybindingsPC` and creates an UI element for them.

## (SFS.Input.KeybindingsPC.Key, SFS.Input.KeybindingsPC.Key, string)
* Modifiers: `public`
* Type: `void`
* Arguments:
  - `SFS.Input.KeybindingsPC.Key key` - the current assigned key. 
  This object's values will be directly changed by the keybinds manager if the player decides to rebind.
  - `SFS.Input.KeybindingsPC.Key defaultKey` - the default key to be assigned.
  - `string displayName` - The label for this keybind to use in the UI.

A wrapper for the overload above - creates a 1-element list for each Key argument and passes it into that overload.