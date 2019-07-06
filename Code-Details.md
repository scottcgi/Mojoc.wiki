* [Mojoc Toolkit Module](#mojoc-toolkit-module)
* [Mojoc ThirdParty Module](#mojoc-thirdparty-module)
* [Mojoc Graphics Module](#mojoc-graphics-module)
* [Mojoc Physics Module](#mojoc-physics-module)
* [Mojoc Audio Module](#mojoc-audio-module)
* [Mojoc Extension Module](#mojoc-extension-module)
* [Mojoc Application Module](#mojoc-application-module)


## Mojoc Toolkit Module

[Toolkit](https://github.com/scottcgi/Mojoc/tree/master/Engine/Toolkit) module is development kit of C language. Provide basic data structure and algorithm support.

* [Utils](https://github.com/scottcgi/Mojoc/tree/master/Engine/Toolkit/Utils) provide basic data storage tools and algorithm structure.

* [Platform](https://github.com/scottcgi/Mojoc/tree/master/Engine/Toolkit/Platform) provide platform related tools implementation.

* [Math](https://github.com/scottcgi/Mojoc/tree/master/Engine/Toolkit/Math) provide mathematical related algorithm implementation.

* [Head](https://github.com/scottcgi/Mojoc/tree/master/Engine/Toolkit/Head) provide simple structure definition and operation.


## Mojoc ThirdParty Module

[ThirdParty](https://github.com/scottcgi/Mojoc/tree/master/Engine/ThirdParty) module is prebuild third party libraries, that can direct called by Mojoc engine. So the third party need to provide different prebuild lib files for native platforms of Mojoc support. Currently only contains PNG library.

## Mojoc Graphics Module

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