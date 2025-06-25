# Disclaimers

- **These docs assume that you have at least basic C# and Unity knowledge.**
- **Since these docs are unofficial, I cannot guarantee that they won't become out-of-date at one point or another.**
- **You need to have Visual Studio 2022 with the .NET packages installed.**
- **.NET supports using either C#, Visual Basic or F#, but the code examples will be written fully in C#, since that's the most common language.**

# Dictionary

* [C] - Class
* [S] - Struct
* [E] - Enum
* [P] - Property
* [F] - Field
* [M] - Method

# Setting up the project

With Visual Studio 2022 opened, click Create New Project, then as the project type select `Class Library (.NET Framework)` (yes, the framework part is important). Then, pick your project's name and click Create. The graphic below should help if you got lost at some point.

![tut](https://github.com/user-attachments/assets/83d3cdf2-c1df-4718-b987-663b96997ddd)

Now you should have the project opened, but the configuration part is not done yet. You'll need to import the game DLLs first, I'll show how to do that.

First, right-click your project in the panel on the right (not the solution), then go into Add... > Reference. There, click Browse, go into your game's folder, and then select the following files:

`Spaceflight Simulator_Data/Managed/0Harmony.dll`

`Spaceflight Simulator_Data/Managed/Assembly-CSharp.dll`

`Spaceflight Simulator_Data/Managed/UnityEngine.(all).dll`

`Mods/UITools/UITools.dll` (if you intend to use stuff like auto mod updating, window position saving and such)

You can add more DLLs the same way if you need to.

Again, if you got lost, here's a visual explanation.

![tut2](https://github.com/user-attachments/assets/a3f7dd20-cc6d-465a-b201-1c2a38e1939b)

From there, your project should be ready for you to start coding.

# Barebones mod template

```c#
using HarmonyLib;
using ModLoader;
using ModLoader.Helpers;
using UnityEngine;

namespace YourModName
{
    public class Main : Mod
    {
        // This has to be an unique text ID. It won't be shown to the user, but it appears in SFS' mod config files.
        public override string ModNameID => "verdix-example-mod";

        // This is the name of your mod that will be displayed in the mods menu.
        public override string DisplayName => "Example Mod";

        // Set this to your username. It will be displayed in the mods menu.
        public override string Author => "VerdiX";

        // The game will check for this at startup and not load the mod if the game's version is lower than this.
        public override string MinimumGameVersionNecessary => "1.5.10.2";

        // This will be displayed in the mods menu, but also checked by mods that might depend on your mod to see if it's up-to-date.
        public override string ModVersion => "1.0";

        // The more in-detail description of the mod
        public override string Description => "A barebones template SFS mod.";

        //
        // THE CODE BELOW IS OPTIONAL AND IS NOT REQUIRED FOR THE MOD TO PROPERLY LOAD
        //

        // Link to the image file of your mod's icon (like https://yourimghosting.com/fhawogfhwoe.png)
        public override string IconLink => "";

        public override Dictionary<string, string> Dependencies => new() { { "UITools", "1.0" } }; // Here you should list your dependencies and their minimum versions for your mod.

        public static Harmony patcher;

        // This will run regardless of if your mod is enabled in the mods menu or not,
        // and does not provide any execution priority advantage over Early_Load (unless running your code a few IL instructions earlier/omitting mod settings check matters to you).
        // Use wisely.
        public Main()
        {

        }

        // This is an equivalent to Unity's Awake() (except it runs only once). It's heavily recommended to apply your Harmony patches (if you have any) here.
        public override void Early_Load()
        {
            patcher = new Harmony("moe.verdix.example"); // The patcher's ID should be unique, formatted in a way similar to this.
            patcher.PatchAll();
        }

        // This is an equivalent to Unity's Start(). Put your mod's main code here.
        public override void Load()
        {
            void OnWorld()
            {
                Debug.Log("Hello world!");
            }

            SceneHelper.OnWorldSceneLoaded += OnWorld;
        }
    }
}
```

# Basic Harmony patching

Harmony is a library that allows you to change the game's behavior without directly interacting with its files or causing conflicts with other mods.
Harmony, when you run `Harmony.PatchAll()` will by default scan your mod for patches and automatically apply them.

[Here are the official docs for Harmony.](https://harmony.pardeike.net/)

## Barebones Harmony patch template

```cs
using HarmonyLib;
using UnityEngine;

namespace YourModName
{
    [HarmonyPatch(typeof(PatchedClass))]
    public static class MyPatch
    {
        [HarmonyPatch("MethodName")]
        [HarmonyPrefix] // Prefix will execute **before** the original method.
        public static bool YourPrefix (
            ref Method_Return_Type __result, 
            PatchedClass __instance,
            ref AnyTypeHere __state, // Use this if you want to pass some variable to Postfix
            (put the original method's arguments here))
        {
            __result = Traverse.Create(__instance).Field<Method_Return_Type>("Field_Name").Value; // this allows for accessing private variables
            __state = (your variable);

            return false; // "false" here means that the original code will not execute.

            // NOTE: Using prefixes to completely overwrite a method is generally a bad idea if you're only changing a few values in it.
            // For that, Transpiler patches are a much better choice (even if they require you to interact with the low-level IL code). 
            // Refer to the official Harmony docs for more information on those.
        }
        
        [HarmonyPatch("MethodName")]
        [HarmonyPostfix] // Prefix will execute **after** the original method.
        public static void YourPostfix (
            Method_Return_Type __result, // the value that your patch (or the original method) returned.
            PatchedClass __instance,
            ref AnyTypeHere __state, // Use this if Prefix used it.
            (put the original method's arguments here))
        {
            Debug.Log(__state);
        }
    }
}
```



