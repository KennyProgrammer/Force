# Force

![image](.github/ForceHome.png)

## Overview

[**Force**](https://danil-dukhovenko.gitbook.io/force) is a game engine for making **any 2D and 3D (in future) graphics applications, games**. It is written in C/C++ with C# as scripting language. Force support [OpenGL](https://www.khronos.org/opengl/), [DirectX](https://en.wikipedia.org/wiki/DirectX) and 
[Vulkan](https://www.khronos.org/vulkan/) rendering API's. Its supports Windows for now as main platform, other desktop platforms (Mac, Linux) and mobile platforms (IOS, Android) will be also support in a far future. 

| 🛠️ **Build** | 📑 **Type** | 3,475 commits / +150 local detached HEAD|
|------|------|------|
| 🟢[0.4.0](https://danil-dukhovenko.gitbook.io/force/other/updates/force-0.4.0)| Pre-release | 100% |
🔴[2025.b1](https://danil-dukhovenko.gitbook.io/force/other/updates/force-2025.b1.dbg-preview-1)| Preview 3 |   60% |
🟠[2026.XX](https://github.com/KennyProgrammer/ForceDevVK)| Vulkan API | Editor Test Left |
|| DirectX 12 | Editor Test Left |

Looking for other builds? Go to updates [page](https://danil-dukhovenko.gitbook.io/force/other/updates). 

## Introduction

**Force** was developing by one person [Danil Dukhovenko](https://github.com/KennyProgrammer) from [January 2020](https://danil-dukhovenko.gitbook.io/force/other/insider) and still by present day. Force still on very early stage, because working on it by myself. So it needs get a lot more features for now to left this early stage. In future where engine steps some **stability point**, i will attach other developers, and create open source-community driven technology. Im currently already started to write Vulkan backed, so be sure that by recent RHI abstraction is fits real Vulkan requirements.

If you interesed you can check Force global [Roadmap](.github/Force-RoadMap.md) to see completed and not yet completed features.

![image](.github/323007544-605798bb-cf59-4a6a-a973-ab5bd87c71e0.png) 

### Install

To use Force, you can download official Editor binaries on [**Releases**](https://github.com/KennyProgrammer/Force/releases) page, or through [**Force Nave**](https://github.com/KennyProgrammer/Force-Nave). 

**If some binary is missing that popup the error message let me know.**

### Documentation
The [official documentation](https://danil-dukhovenko.gitbook.io/force/) about how install and work with **Force**, how write scripts and make games, great place to catch latest news its now on **Force official home**.

The [script reference](https://danil-dukhovenko.gitbook.io/force/force-scripting-api) of every class that you can use in scripting is also available and growing every release. Scripting API can be changed over some releases so follow to API changes. 

The [other documented](https://danil-dukhovenko.gitbook.io/force/other) stuff such as global engine **bug-fix** list, **log** list, **crash report** forum, and history of developing and updates of this engine witch also on Force home page. 

## Additional Information

### Desktop Upgrade
PC upgrade is finished, now whats lefts just its to move last 200 commits (2 mouths of work) survived that currently not pushed to main repo from old HDD to new SSD.  And finally this upgrade opens a path to Vulkan and DirectX 12, last APIs that was not added because my old GPU was not supported them.  Right now im already started to write Vulkan and DirectX 12 backend to see that my recent RHI abstraction fits modern requirements. And thats lost commits already recovered they will be pushed right on top new renderer!

### Contributors

If you can help me and want to contribute to the project with your experience or do you want to get part of the project for some other
reasons, feel free to contact me directly, sending a email here on kennytuts@gmail.com and get a chance to get access to **Force Private Development Repository** before it's became open source and develop **Force** with me.

### Open Source Technologies

The main language on witch was **Force** writing is **C++** as Core and Editor APIs. On other side **Lua** using as build manager with **Premake**, **Python** as misc-script utilities and **C#** as backend for user in-engine scripts. 

Other kind a software list witch used in engine, you can find in [SOFTWARE.md](https://github.com/KennyProgrammer/Force/blob/main/SOFTWARE.md). 

## License

Code, documentation, demos, and logos in this repository are released under MIT licence. See [LICENCE.md](https://github.com/KennyProgrammer/Force/blob/main/LICENSE) for more details. 

