* Modifiers: `public`
* Inherits/Implements: `SFS.IO.SettingsBase<SFS.Input.KeybindingsPC.Data>`

The manager for PC keybindings configuration.

# [C] Key
 * Modifiers: `public`
 * Inherits/Implements: `SFS.IO.I_Key`

## [M] Ctrl_
 * Modifiers: `public static`
 * Type: `SFS.Input.KeybindingsPC.Key`
 * Arguments:
   - `UnityEngine.KeyCode key` - The key to combine with Left Ctrl.

Creates a new key with a given KeyCode that additionally requires the Left Control key to be held.

## [M] operator Key
 * Modifiers: `public static implicit`
 * Type: `SFS.Input.KeybindingsPC.Key`
 * Arguments:
   - `UnityEngine.KeyCode key` - the key code to convert.

Converts an Unity KeyCode into a Key instance (with left ctrl check disabled)