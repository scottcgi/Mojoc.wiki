_Mojoc strictly follow this OOC programing model. This model supports C language to build large and complex projects. Because tailored for C unique features, so this model still keep simple to use and easy to understand._

## Singleton
The Singleton pattern is very important to Mojoc. In C language the data and behavior are separated and there is no namespace. The singleton can abstract a group of behavior and give it namespace. This model build a parallel data struct and behavior struct that correspond to the **`class`** of OOP model.

* In **`.h`** file
  ```c
  struct ADrawable
  {
  };


  extern struct ADrawable ADrawable[1];
  ```
  
  * The **`ADrawable`** is singleton, global unique.
  * The **`struct ADrawable`** is type name, **`ADrawable[1]`** is object name.
  * The **`ADrawable`** object defined as a array, can let it used like a pointer.

* In **`.c`** file
  ```c
  struct ADrawable ADrawable[1] =
  {
  };
  ```
 
  * Just initialize the singleton **`ADrawable`** object.


## Encapsulation
* In **`.h`** file
  ```c
  typedef struct Drawable Drawable;  
  struct  Drawable  
  {  
      float positionX;  
      float positionY;  
  };


  typedef struct 
  {  
      Drawable* (*Create)();  
      void      (*Init)  (Drawable* outDrawable);  
  }  
  ADrawable;  
  

  extern ADrawable ADrawable[1]; 
  ```
  
  * The **`Drawable`** object hold the data.
  * The **`ADrawable`** object hold the behavior.
  * The **`Create`** function **`malloc`** the **`Drawable`** memory like **`new`** keyword.
  * The **`Init`** function initialize **`Drawable`** which memory already exists often in **`stack`**.

## Inheritance
The inheritance is **`superclass`** struct all datas embedded in **`subclass`** struct. Then one **`malloc`** can get all memory in inheritance chain, and one **`free`** on subclass object can release all memory in  inheritance chain.

```c
typedef struct Drawable Drawable;  
struct  Drawable  
{  
    int a;
};


typedef struct
{
    Drawable drawable[1];
}
Sprite;


struct ASprite
{
    Sprite* (*Create)();  
    void    (*Init)  (Sprite* outSprite);  
};
```

* The **`Drawable`** is **`superclass`**.
* The **`Sprite`**   is **`subclass`**.
* In **`ASprite`** function **`Create`** and **`Init`**, indirect call **`ADrawable->Init`** for initialize **`superclass`** memory.
