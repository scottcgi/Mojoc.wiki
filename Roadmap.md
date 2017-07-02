_The roadmap gives the direction of the Mojoc development._

* #### Graphics
  * Support **`Primitive Restart`** and **`DrawInstance`**.
  * Support **`Sampler Objects`** and **`Immutable Textures`**.
  * Support dynamic **`Multi-Texture Unit`** rendering.
  * Use **`material`** system control **`shaders`**.
  * Use **`PointSprite`** for particle system.
  * Maybe **`graphics layer`** compatible with **`Vulkan`**, **`Metal`** and **`D3D`**.:scream:
   
* #### Extension
  * Update **`spine editor runtime`** to new version. _(Mojoc implements own spine editor runtime)_
  * Support **`bitmap fonts`**.
  * Support simple **`UI`** component such as **`ListScrollView`**.
  
* #### Physics
  * Support **`motion simulation`** after rigid body collision.
  * Support **`mutual restriction`** and **`linkage`** between rigid bodies.
  * Support more **`physical motion`** simulations.
  
* #### Toolkit  
  * Generic **`iteration`** interface, it's a **`step-by-step calculation`** that can be driven by **`coroutine`**.
  * Memory **`management strategy`** for many to one.
  * More **`algorithm`** implementation.
  
* #### Others
  * Add **`third party`** lib build project.
  * Simple **`test unit`** for Mojoc features.
  * Complete **`cross-platform UI`** module.
  * Complete **`network`** module.
  * **`Plug-in`** function extensions.
  * **`Game editor`** implement by Mojoc self.
  * **`Independent`** Mojoc inside modules or functions, such as **`Toolkit`**, **`Json parser`**.
  * Game script language **`‘MojoScript’`**, and implement by **`C language`** with **`Toolkit`**.