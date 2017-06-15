_Mojoc strictly follow this code style to ensure the C code readability and uniformity. This code style is important to understand how Mojoc works._

## Variable Naming

* The basic use CamelCased, this is **`BigCamelCased`**, this is **`smallCamelCased`**.

* The common variable use **`smallCamelCased`**.
    ```
    int               keyLength;
    int               valueTypeSize;
    SkeletonBone*     bone;
    SkeletonBoneData* boneData;
    Drawable*         drawable;
    ```

* The const use **`smallCamelCased`**.
  ```
  static const char*  ids[AudioId_Length];
  static const char*  saveDataFileName = "MojocSaveDataFile";
  static const int    bezierSize       = (BEZIER_SEGMENTS + 1) * 2 - 1;
  static const float  subDivPre        = subDivStep3           / pre5;
  ```

* The bool variable (including member variables) begin with prefix **`'is'`**, then the whole is **`smallCamelCased`**.
  ```
  SLboolean isLoopEnabled;
  bool      isFound;
  bool      isRemoved;
  particle->isActive
  ```

* The singleton variable begin with prefix **`'A'`**, then the whole is **`BigCamelCased`**.
  ```
  extern struct AComponent   AComponent  [1];
  extern struct ADrawable    ADrawable   [1];
  extern struct AParticle    AParticle   [1];
  extern struct AApplication AApplication[1];
  ```

* The variable of function get out argument begin with prefix **`'out'`**, then the whole is **`smallCamelCased`**.
  ```
  void (*OnSaveData)(void**   outSaveData,   int*         outLength);
  void (*MultiplyMM)(Matrix4* left,          Matrix4*     right,        Matrix4* outMatrix4);
  void Init         (int      valueTypeSize, ArrayIntMap* outArrayIntMap);
  ```


## Goto Label Naming

* The goto label tag use **`BigCamelCased`**. But goto label address use common variable rule.
  ```
  goto ParseArrayEnd;
  goto ParseObjectEnd;
  goto UseVBO;
  goto UseVAO;
  goto *coroutine->step;
  ```

## Enum Naming
* The enum use **`BigCamelCased`**, and must has prefix separated by '_'.
  ```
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

* 