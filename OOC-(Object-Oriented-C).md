_Mojoc strictly follow this OOC programing model. This model supports C language to build large and complex projects. Because tailored for C unique features, so this model still keep simple to use and easy to understand._

## Singleton
The Singleton pattern is very important to Mojoc. In C language the data and logic are separated and there is no namespace. The singleton can abstract a group of logic and give it namespace. This model build a parallel data struct and logical struct that correspond to the 'class' of OOP model.

* In **`'.h'`** file
  ```c
  struct ADrawable
  {
  };


  extern struct ADrawable ADrawable[1];
  ```
  
  * The ADrawable is singleton, global unique.
  * The **`struct ADrawable`** is type name, **`ADrawable[1]`** is object name.
  * The ADrawable object defined as a array, can let it used like a pointer.

* In **`'.c'`** file
  ```c
  struct ADrawable ADrawable[1] =
  {
  };
  ```
 
  * Just initialize the singleton ADrawable object.


## Encapsulation