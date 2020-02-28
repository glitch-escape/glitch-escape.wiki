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
    - `GlitchEscape/` => all glitch escape assets (non glitch-escape assets can go in other subfolders) 
        - `Art/` => Models, materials, and textures, organized by object / category
        - `Scenes/`
            - `TestScenes/` => test scenes (any new feature should have a corresponding test scene + prefab(s))
            - `Levels/` => finished + WIP levels planned for the vertical and/or release, incl main menu + tutorialization
        - `Prefabs/`
            - Stuff we place in a level.
            - Must be reusable.
            - Everything in a scene should be in a prefab (eventually).
            - Note: you can create a prefab by dragging + dropping a game object to the project window.
            - Implemented by...
        - `Scripts/` => scripts; may need to be internally reorganized at some point 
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
        - Unity samples, etc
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

Pretty cool; we're extensively using this for the project (and note: we're using the _universal render pipeline_)[https://docs.unity3d.com/Packages/com.unity.shadergraph@6.9/manual/Create-Shader-Graph.html](https://docs.unity3d.com/Packages/com.unity.shadergraph@6.9/manual/Create-Shader-Graph.html)

## New input system

It's great, and it gives us easy cross-platform gamepad / input support (note: the old APIs most definitely did not)

[https://blogs.unity3d.com/2019/10/14/introducing-the-new-input-system/](https://blogs.unity3d.com/2019/10/14/introducing-the-new-input-system/)

This has been setup already, w/ a starting point for the input config in in `Assets/GlitchEscape/Config/Input/Input.inputactions`, and examples in `Assets/Samples/Input System`.

Documentation is a little bit hard to find. These videos a little bit out of date but are a good place to start:

- https://www.youtube.com/watch?v=3O9KHy58Fps
- https://www.youtube.com/watch?v=mvuXOyKz7k4

Here's a more recent keynote that goes over some of the higher level features: https://www.youtube.com/watch?v=hw3Gk5PoZ6A

# Other topics

## TBD

(feel free to add to / edit this, and/or ask me about stuff that I forgot to include in this quickstart).
