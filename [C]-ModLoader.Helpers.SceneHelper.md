* Modifiers: `public static`
* Inherits/Implements: Nothing

This class contains delegates that will fire upon their assigned scene's (un)load.

# [F] OnSceneLoaded

* Modifiers: `public static`
* Type: [`OptionalDelegate<Scene>`](https://github.com/VerdiX094/sfs-mod-api-docs/wiki/%5BC%5D-OptionalDelegate(T))

Fires after any scene is loaded. Adds the `Scene` that's been loaded as an argument to all subscribing `Action`s that take it.

# [F] OnSceneUnloaded

* Modifiers: `public static`
* Type: [`OptionalDelegate<Scene>`](https://github.com/VerdiX094/sfs-mod-api-docs/wiki/%5BC%5D-OptionalDelegate(T))

Fires after any scene is unloaded. Adds the `Scene` that's been unloaded as an argument to all subscribing `Action`s that take it.

# [F] On(Home/Hub/Build/World)SceneLoaded

* Modifiers: `public static`
* Type: [`OptionalDelegate<Scene>`](https://github.com/VerdiX094/sfs-mod-api-docs/wiki/%5BC%5D-OptionalDelegate(T))

Fires after the relevant scene is loaded. Adds the `Scene` that's been loaded as an argument to all subscribing `Action`s that take it.

# [F] On(Home/Hub/Build/World)SceneUnloaded

* Modifiers: `public static`
* Type: [`OptionalDelegate<Scene>`](https://github.com/VerdiX094/sfs-mod-api-docs/wiki/%5BC%5D-OptionalDelegate(T))

Fires after the relevant scene is unloaded. Adds the `Scene` that's been unloaded as an argument to all subscribing `Action`s that take it.