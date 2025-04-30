* Modifiers: `public abstract`
* Inherits/Implements: Nothing

The base class for mods' entrypoints.

# [P] Mod.ModFolder

* Modifiers: `public`
* Type: `System.String (string)`
* Accessors: `get, set`

Returns the path to the mod DLL's folder.

# [P] Mod.ModNameID

* Modifiers: `public abstract`
* Type: `System.String (string)`
* Accessors: `get`

The mod's internal ID. Not shown to the end user, but used for mod configs. Should be unique.

# [P] Mod.DisplayName

* Modifiers: `public abstract`
* Type: `System.String (string)`
* Accessors: `get`

The mod's name displayed in the mods menu.

# [P] Mod.Author

* Modifiers: `public abstract`
* Type: `System.String (string)`
* Accessors: `get`

Mod author's name displayed in the mods menu.

# [P] Mod.MinimumGameVersionNecessary

* Modifiers: `public abstract`
* Type: `System.String (string)`
* Accessors: `get`

Should be formatted like `"1.5.10.2"`.

Checked by the game on mod load. If the game's version is lower than this property, it won't load the mod.

# [P] Mod.ModVersion

* Modifiers: `public abstract`
* Type: `System.String (string)`
* Accessors: `get`

The displayed mod version. Not used for anything except mods menu.

# [P] Mod.Description

* Modifiers: `public abstract`
* Type: `System.String (string)`
* Accessors: `get`

A longer (2-4 lines) description of what the mod does. Displayed in the mods menu.

# [P] Mod.IconLink

* Modifiers: `public virtual`
* Type: `System.String (string)`
* Accessors: `get`
* Default value: `null`

Optional.

Should return an URL to the mod icon's image file. Displayed in the mods menu if provided and not null/an empty string.

# [P] Mod.Dependencies

* Modifiers: `public virtual`
* Type: `System.Dictionary<string, string>`
* Accessors: `get`
* Default value: `null`

Optional.

For each dependency:
* Key: Dependency's ModNameID.
* Value: Minimum version of the dependency.

# [P] Mod.LoadKeybindings

* Modifiers: `public virtual`
* Type: `System.Action`
* Accessors: `get`
* Default value: `null`

Invoked just before Mod.Load(), intended for calling the mod's implementation of [`ModLoader.ModKeybindings`](https://github.com/VerdiX094/sfs-mod-api-docs/wiki/%5BC%5D-ModLoader.ModKeybindings)'s [`SetupKeybindings<T>`](https://github.com/VerdiX094/sfs-mod-api-docs/wiki/%5BC%5D-ModLoader.ModKeybindings#m-modkeybindingssetupkeybindings).

Note: Exceptions from this property are handled in the same try-catch block as [`Mod.Load()`](https://github.com/VerdiX094/sfs-mod-api-docs/wiki/%5BC%5D-ModLoader.Mod#m-modload), so an unhandled error here will stop `Mod.Load()` from executing.

# [M] Mod.Early_Load

* Modifiers: `public virtual`
* Type: `void`
* Arguments: Nothing

By default an empty method.
Called when the mod is loaded (equivalent of MonoBehaviour's `Awake()`, except it runs only once). It's recommended to put all Harmony-related code there.

# [M] Mod.Load

* Modifiers: `public virtual`
* Type: `void`
* Arguments: Nothing

By default an empty method.
Called later in the mod loading process (equivalent of MonoBehaviour's `Start()`). It's recommended to put the main mod code there.