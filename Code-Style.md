_Mojoc strictly follow this code style to ensure the C code readability and uniformity. This code style is important to understand how Mojoc works._

## Naming
The basic use CamelCased, this is **`BigCamelCased`**, this is **`smallCamelCased`**.

## Variable Naming

* The common variable use **`smallCamelCased`**.
    ```c
    int               **keyLength**;
    int               valueTypeSize**;
    SkeletonBone*     bone;
    SkeletonBoneData* boneData;
    Drawable*         drawable;
    ```

* The const use **`smallCamelCased`**.
  ```c
  static const char*  ids[AudioId_Length];
  static const char*  saveDataFileName = "MojocSaveDataFile";
  static const int    bezierSize       = (BEZIER_SEGMENTS + 1) * 2 - 1;
  static const float  subDivPre        = subDivStep3           / pre5;
  ```

* The bool variable (including member variables) begin with prefix **`'is'`**, then the whole is **`smallCamelCased`**.
  ```c
  SLboolean isLoopEnabled;
  bool      isFound;
  bool      isRemoved;
  particle->isActive
  ```

* The singleton variable begin with prefix **`'A'`**, then the whole is **`BigCamelCased`**.
  ```c
  extern struct AComponent   AComponent  [1];
  extern struct ADrawable    ADrawable   [1];
  extern struct AParticle    AParticle   [1];
  extern struct AApplication AApplication[1];
  ```

* The variable of function get out argument begin with prefix **`'out'`**, then the whole is **`smallCamelCased`**.
  ```c
  void (*OnSaveData)(void**   outSaveData,   int*         outLength);
  void (*Inverse)   (Matrix4* matrix4,       Matrix4*     outInverse);
  void Init         (int      valueTypeSize, ArrayIntMap* outArrayIntMap);
  ```

* The variable of function pointer use **`BigCamelCased`**.
  ```c
  typedef struct
  {
      void (*OnPause)  ();
      void (*OnResume) ();
      void (*OnDestroy)();
  }
  ApplicationCallbacks;

  typedef struct
  {
      TweenActionValueOnGet OnGet;
      TweenActionValueOnSet OnSet;
  }
  TweenActionValueGetSet;
  ```


## Goto Label Naming

* The goto label tag use **`BigCamelCased`**. But goto label address use common variable rule.
  ```c
  goto ParseArrayEnd;
  goto ParseObjectEnd;
  goto UseVBO;
  goto UseVAO;
  goto *coroutine->step;
  ```

## Enum Naming
* The enum use **`BigCamelCased`**, and must has prefix separated by '_'.
  ```c
  enum
  {
      HeroState_Stand,
      HeroState_DieOver,
  };

  enum
  {
      CollisionGroup_HeroBody   = 1,
      CollisionGroup_HeroAttack = 1 << 1,
  };

  typedef enum
  {
      FontTextAlignment_HorizontalLeft,
      FontTextAlignment_HorizontalRight,
      FontTextAlignment_VerticalTop,
      FontTextAlignment_VerticalBottom,
  }
  FontTextAlignment;

  typedef enum
  {
      InputTouchType_Up     = 1,
      InputTouchType_Down   = 2,
      InputTouchType_Move   = 3,
      InputTouchType_Cancel = 4,
  }
  InputTouchType;
  ```

* The typedef enum use **`BigCamelCased`**.

## Function Naming

* The global function and global inline function use **`BigCamelCased`**, and must has prefix separated by '_'.
  ```c
  extern void         Application_Main        ();
  static inline void  AApplication_AppendChild(Component* child);
  static inline float AGLTool_ToGLWidth       (float      screenWidth);
  static inline float AMath_Random            ();
  ```

* The local function and local inline function use **`BigCamelCased`**;
  ```c
  static void         LoadingRun    (Coroutine* coroutine);
  static inline float GetWorldScaleY(Drawable*  drawable);
  ```

* The typedef function use **`BigCamelCased`**, and must has prefix.
  ```c
  typedef float (*TweenActionValueOnGet)(void*      target);
  typedef void  (*TweenActionValueOnSet)(void*      target, float value);
  typedef void  (*CoroutineRun)         (Coroutine* coroutine);
  ```

* The function operation may not succeed and return the flag result, begin with prefix **`'Try'`**, then the whole is **`BigCamelCased`**.
  ```c
  void* (*TryPut)   (ArrayIntMap* arrayIntMap, intptr_t key, void* valuePtr);
  bool  (*TryRemove)(ArrayIntMap* arrayIntMap, intptr_t key);
  ```

* The function return boolean which is operation purpose, begin with prefix **`'Is'`**, then the whole is **`BigCamelCased`**.
  ```c
  bool (*IsContains)(ArrayIntSet* arrayIntSet, intptr_t element);
  ```

## 