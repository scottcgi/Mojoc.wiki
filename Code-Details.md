
<img src="https://github.com/scottcgi/Mojoc/raw/master/Docs/Pic/Architecture.png" width="790" height="560" alt="Mojoc Engine Architecture" title="Mojoc Engine Architecture" />

Mojoc modules have dependency hierarchy, the upper layer can reference the lower layer, but the lower layer cannot reference the upper layer, and parallel modules cannot be referenced to each other. This ensures minimal dependency compilation of modules.

* [Toolkit Module](#toolkit-module)
* [ThirdParty Module](#thirdparty-module)
* [Graphics Module](#graphics-module)
* [Physics Module](#mojoc-physics-module)
* [Audio Module](#mojoc-audio-module)
* [Extension Module](#mojoc-extension-module)
* [Application Module](#mojoc-application-module)


## Toolkit Module

The [Toolkit](https://github.com/scottcgi/Mojoc/tree/master/Engine/Toolkit) module is development kit of C language. It provide basic data structure and algorithm support.

* [Math](https://github.com/scottcgi/Mojoc/tree/master/Engine/Toolkit/Math) provide mathematical related algorithm implementation.
* [Utils](https://github.com/scottcgi/Mojoc/tree/master/Engine/Toolkit/Utils) provide basic data storage tools and algorithm structure.
* [HeaderUtils](https://github.com/scottcgi/Mojoc/tree/master/Engine/Toolkit/HeaderUtils) provide independent structure definitions or functions (no `.c` file implementation).
* [Platform](https://github.com/scottcgi/Mojoc/tree/master/Engine/Toolkit/Platform) provide platform related tools implementation.


## ThirdParty Module

The [ThirdParty](https://github.com/scottcgi/Mojoc/tree/master/Engine/ThirdParty) module is prebuild third party libraries, that can direct called by Mojoc engine. So the third party need to provide different prebuild lib files for native platforms of Mojoc support.

* Currently only contains [PNG](https://github.com/scottcgi/Mojoc/tree/master/Engine/ThirdParty/PNG) library.
* [ThirdPartyBuild](https://github.com/scottcgi/Mojoc/tree/master/ThirdPartyBuild) is multi-platform build project of ThirdParty.

## Graphics Module

[Graphics](https://github.com/scottcgi/Mojoc/tree/master/Engine/Graphics) module is draw layer implemented by OpenGLES3, and provide drawing tools and implementations.

* [Draw](https://github.com/scottcgi/Mojoc/tree/master/Engine/Graphics/Draw) provide basic abstract drawing layer.
* [OpenGL](https://github.com/scottcgi/Mojoc/tree/master/Engine/Graphics/OpenGL) provide OpenGLES rendering functions.
* [Tween](https://github.com/scottcgi/Mojoc/tree/master/Engine/Graphics/Tween) provide tween animation implementation.
* [Utils](https://github.com/scottcgi/Mojoc/tree/master/Engine/Graphics/Utils) provide drawing support tools.

## Mojoc Physics Module

[Physics](https://github.com/scottcgi/Mojoc/tree/master/Engine/Physics) module provide simple physical simulation.

## Mojoc Audio Module

This module provide cross-platform audio implementation.

* [Audio.h](https://github.com/scottcgi/Mojoc/blob/master/Engine/Audio/Platform/Audio.h), interface of auido API.

## Mojoc Extension Module

[Extension](https://github.com/scottcgi/Mojoc/tree/master/Engine/Extension) module is editor tools and related implementation.

## Mojoc Application Module

[Application](https://github.com/scottcgi/Mojoc/tree/master/Engine/Application) module is platform glue layer. Provide app lifecycle, input event, native glue, component architecture and so on.