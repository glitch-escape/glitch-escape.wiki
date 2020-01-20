Welcome to the glitch escape team! 

Here's a (admittedly WIP) list of everything you need to get started on this project, from dev tools to documentation references, etc.

# Developer tools

## Unity: Getting Started

Create a unity account and install unity hub: [https://unity3d.com/get-unity/download](https://unity3d.com/get-unity/download)

Use UnityHub to install the "latest" version of Unity. We're currently using Unity 2019.3, which is still in beta, so install that (as of this writing the latest version of that was unity 2019.3.0f3).

If you're new to unity check out:

- Unity learn (ie. a bunch of video tutorials: YMMV, but if you're an absolute beginner go through a few of these if / when you have time): https://learn.unity.com
- The unity scripting reference (use this when you need to figure out how to do XYZ with code in unity): [https://docs.unity3d.com/ScriptReference/](https://docs.unity3d.com/ScriptReference/)
- The unity manual (use this when you need to figure out *how* specific parts of unity work, and why eg. physics collisions aren't reacting the way you expect them to, eg [https://docs.unity3d.com/Manual/PhysicsOverview.html](https://docs.unity3d.com/Manual/PhysicsOverview.html)).

If you know how to use git, clone the repository from [http://github.com/glitch-escape/glitch-escape](http://github.com/glitch-escape/glitch-escape). 

## Jetbrains Rider (and other IDEs)

You can get free licenses to all Jetbrains IDEs while you're a student: [https://www.jetbrains.com/community/education/](https://www.jetbrains.com/community/education/)

Do it, and get Jetbrains Rider (it's a really nice C# IDE).

Personally I use it with sublime text keybindings: [https://plugins.jetbrains.com/plugin/12551-sublime-text-keymap/](https://plugins.jetbrains.com/plugin/12551-sublime-text-keymap/); jetbrains' default keybindings are bizzare, and sublime's keybindings are a lot better. These keybindings aren't perfect, but they're pretty close :)

## Git / Github: Getting Started

Sign up for github: [https://github.com](https://github.com)

As you're presumably a student you can grab the student developer pack: [https://education.github.com/pack](https://education.github.com/pack). This doesn't have anything that we really need, but it's a good list of all the free software dev stuff you have available as a student (eg. Jetbrains!)

FYI, don't bother registering anything at name.com - they give you a free domain but it's not worth it. Namecheap and Digital Ocean are great though. /tangent

Download and install github desktop: [https://desktop.github.com](https://desktop.github.com) (and/or feel free to use commandline; I use both)

### Intro to Git + Github: 
https://towardsdatascience.com/getting-started-with-git-and-github-6fcd0f2d4ac6

## Intro to the Git feature branch workflow:

If you have no idea what the hell a pull request, or 'feature branch' is, please read this: [https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)

We'll be using this for code sanity (it's a bit of work but makes our lives easier)

# Unity Smart Merge

If you're working on scenes, you'll need to get this set up:

[https://docs.unity3d.com/Manual/SmartMerge.html](https://docs.unity3d.com/Manual/SmartMerge.html)


# Project Structure

- `Assets/`
    - `GlitchEscape/`
        - `Art/` => finished (and WIP) art assets
            - `Characters/`
            - `Environment/`
            - `Items/`
            - `VFX/`
            - `UI/`
            - These `Art/` folders have the following optional subfolder(s):
                - `Models/` => final / WIP 3d models (FBX, Blend, etc. goes here)
                - `Textures/` => texture assets (if these are stored separately, and for 2d stuff)
                - `Animations/` => mostly exists for animations built *in unity*, for VFX, etc
                - `Materials/` => Unity materials
                - `Shaders/` => Custom unity shaders (and shader graph stuff...?)
        - `Scenes/`
            - `Testing/` => use for stuff you're testing (ie. gameplay mechanics, etc)
            - `Levels/` => final (and WIP) game levels
        - `Prefabs/`
            - Stuff we place in a level.
            - Must be reusable.
            - Everything in a scene should be in a prefab (eventually).
            - Note: you can create a prefab by dragging + dropping a game object to the project window.
            - Implemented by...
        - `Scripts/`
            - `Player/` => player controller + player gameplay mechanics
                - `Camera/` => camera controller(s)
                - `Movement/` => player movement, movement mechanics, any code-driven movement animation controller scripts...?
                - `Mechanics/` => any additional gameplay mechanics that act on / are part of the player object
            - `Systems/`
                - Any core gameplay systems that are *not* part of the player object: maze switching, AI...?
            - `Enemies/`
                - Enemy controller scripts + mechanics
            - `Environment/`
                - Environment scripts: puzzle mechanics, etc
            - `Items/`
                - Item implementation + mechanics (if implemented)
            - `UI/`
                - User interface code
            - Notes:
                - These might be somewhat redundant, but are open to change. As is these just exist to give us some structure and to prevent stuff from getting too messy with files in ad-hoc locations.
                - Generally, a **System** refers to eg. an AI system, is generally a singleton (or equivalent, ie. one instance of it that gets stuck on a single empty prefab / game object). And it is something that a level designer does *not* directly interact with. Whereas a **Script** refers to a bit of code, which may use **System(s)** (or not), that a level designer just uses to achieve a specific, design-driven goal.
        - `Config/`
            - `Input/`
                - `Input.inputactions`
                    - input bindings: edit these here
            - Any other misc config / data files should go here
    - `Editor/`
        - `GlitchEscape/`
            - `Scripts/`
                - Unity editor scripts (custom tools + editor extensions, etc)
                - If we need them, this is where to add them
    - `Samples/`
        - By convention, anything not strictly part of our project should go here (eg. examples showing how the new unity input system should work; demo assets and setups from other projects, etc)
        - This is specifically why all of the Glitch Escape files are in `Assets/GlitchEscape`: to make it clear that those files are part of glitch escape, `Samples/` are not, and any uncategorized files are in limbo until they get sorted out / cleaned up.
    - `Plugins/`
        - ignore this


# Important links + documentation

## Collision + Pathing:

The issue: we want to have mazes w/ floating path segments / no walls.

We can either:
 
- Use static meshes + invisible colliders for walls. This is fine, performant, etc. Only issue is making sure there aren't any holes in the walls, etc.
- Generate pathable (walkable) areas using unity's navmesh system: [https://docs.unity3d.com/Manual/nav-BuildingNavMesh.html](https://docs.unity3d.com/Manual/nav-BuildingNavMesh.html)
    - Move the character with [NavMeshAgent.Move()](https://docs.unity3d.com/ScriptReference/AI.NavMeshAgent.Move.html)
    - Here's a quick summary of the general approach and some of the issues: [https://forum.unity.com/threads/need-advice-or-recommendations-with-navmesh-and-agents.130012/](https://forum.unity.com/threads/need-advice-or-recommendations-with-navmesh-and-agents.130012/)
    - Could save us some work, but could cause a bunch of problems. Idk.

## Shader Graph

We should probably use this for artist-friendly shaders, if we need custom shaders / materials. Idk if we need this, but if we do, this is better than writing shaders in HLSL: [https://docs.unity3d.com/Packages/com.unity.shadergraph@6.9/manual/Create-Shader-Graph.html](https://docs.unity3d.com/Packages/com.unity.shadergraph@6.9/manual/Create-Shader-Graph.html)

## New input system

It's great, and it gives us easy cross-platform gamepad / input support (note: the old APIs most definitely did not)

[https://blogs.unity3d.com/2019/10/14/introducing-the-new-input-system/](https://blogs.unity3d.com/2019/10/14/introducing-the-new-input-system/)

This has been setup already, w/ a starting point for the input config in in `Assets/GlitchEscape/Config/Input/Input.inputactions`, and examples in `Assets/Samples/Input System`.

Documentation is a little bit hard to find. These videos a little bit out of date but are a good place to start:

- https://www.youtube.com/watch?v=3O9KHy58Fps
- https://www.youtube.com/watch?v=mvuXOyKz7k4

Here's a more recent keynote that goes over some of the higher level features: https://www.youtube.com/watch?v=hw3Gk5PoZ6A

The important part to note is:

- The new input system is very overengineered, and consists of several levels of APIs:
- The low level API (eg. `Keyboard.current.aKey.isPressed()`, or `Keyboard.current.aKey.ReadValue<double>()`, or `Gamepad.current.leftStick.ReadValue<Vector2>()`), is very straightforward (and fully type checked!), but it's low level and making input bindings manually with it is somewhat tedious
- There's a data driven config system using 'input action assets', which has a pretty nice GUI w/ search + autocomplete to make wiring up controls very simple / straightforward.
- This system actually generates C# code, which you can then use.
- Input can be dispatched either using interfaces (ie. interfaces generated from your input mappings, w/ each input mapping corresponding to a generated C# interface), which you can... actually I'm not sure how you're supposed to wire this up at this point, as the API has changed a bit over the last year... but the other option is to just use Unity Events / dynamic dispatch, ie. it'll just automagically (or not so automagically) fire input callbacks on all attached scripts when you attach a script that routes input for you.

TLDR: there's a high level, GUI-based system that's fairly easy to use. And if you have trouble with that (and/or want to understand how it all works), there's a low level API that's great for prototyping w/ just code. It's a bit complicated but is worth it, if you want to support anything beyond just keyboard / mouse, and in a nice way.

# Other topics

## TBD

(feel free to add to / edit this, and/or ask me about stuff that I forgot to include in this quickstart).
