# [C] ModLoader.Mod

* Modifiers: `public abstract`
* Inherits/Implements: Nothing

The base class for mods' entrypoints.

## [P] Mod.ModFolder

* Modifiers: `public`
* Type: `System.String (string)`
* Accessors: `get, set`

Returns the path to the mod DLL's folder.

## [P] Mod.ModNameID

* Modifiers: `public abstract`
* Type: `System.String (string)`
* Accessors: `get`

The mod's internal ID. Not shown to the end user, but used for mod configs. Should be unique.

## [P] Mod.DisplayName

* Modifiers: `public abstract`
* Type: `System.String (string)`
* Accessors: `get`

The mod's name displayed in the mods menu.

## [P] Mod.Author

* Modifiers: `public abstract`
* Type: `System.String (string)`
* Accessors: `get`

Mod author's name displayed in the mods menu.

## [P] Mod.MinimumGameVersionNecessary

* Modifiers: `public abstract`
* Type: `System.String (string)`
* Accessors: `get`

Should be formatted like `"1.5.10.2"`.

Checked by the game on mod load. If the game's version is lower than this property, it won't load the mod.

## [P] Mod.ModVersion

* Modifiers: `public abstract`
* Type: `System.String (string)`
* Accessors: `get`

The displayed mod version. Not used for anything except mods menu.

## [P] Mod.Description

* Modifiers: `public abstract`
* Type: `System.String (string)`
* Accessors: `get`

A longer (2-4 lines) description of what the mod does. Displayed in the mods menu.

## [P] Mod.IconLink

* Modifiers: `public virtual`
* Type: `System.String (string)`
* Accessors: `get`

Optional.

Should return an URL to the mod icon's image file. Displayed in the mods menu if provided and not null/an empty string.