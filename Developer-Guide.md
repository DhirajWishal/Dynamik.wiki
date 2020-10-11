# Developer Guide
Developers who are developing the Dynamik Engine must follow a strict set of rules to keep the code base clean and readable for new and current members of the Dynamik Engine community. 
**These conditions only apply to the engine developers. Client applications are not bounded by the majority of the rules stated here.**

##### Note: Most of the standards here are applied in the new architecture and might not be present in the current release.

### Table of content.
- [Setting up Visual Studio.](doc:developer-guide#section-setting-up-visual-studio)
  - [Generating project files.](doc:developer-guide#section-generating-project-files)
  - [Project system.](doc:developer-guide#section-project-system)
- [Commenting.](doc:developer-guide#section-commenting)
  - [Function, Class or Variable definition.](doc:developer-guide#section-function-class-or-variable-definition)
  - [Comment explaining a step or a function in a definition.](doc:developer-guide#section-comment-explaining-a-step-or-a-function-in-a-definition)
- [Functions/ Methods.](doc:developer-guide#section-function--methods)
- [Class/ Structs](doc:developer-guide#section-class-structs)
- [Variables](doc:developer-guide#section-variables)
   - [Global Variables.](doc:developer-guide#section-global-variables)
   - [Local Variables.](doc:developer-guide#section-local-variables)
   - [Function/ Method parameters](doc:developer-guide#section-function-method-parameters)
- [Namespace.](doc:developer-guide#section-namespace)

## Setting up Visual Studio.
We highly recommend using Visual Studio 2019 to build and develop Dynamik Engine and also to build application upon. 
*This section contains instructions only to set up the engine repository to build, edit and/ or update the engine code base.*

#### Before going any further, make sure that the C++ development packages are downloaded!

### Generating project files.
The very first step is to clone the engine to a local directory. To do so you can use the following commands.
```
git clone https://github.com/DhirajWishal/DynamikEngine DynamikEngine
cd DynamikEngine
```
Since all the libraries are stored locally in the repository, we don't need to recursively clone the repository. Some library files are required by the engine to be downloaded externally which will be stated in the `\Dependencies\ThirdParty\README.md` file.

After successfully cloning the engine, run the `GenerateProjects.bat` file. This will generate all the necessary `.sln` and `.vcxproj` files. Then open the `Dynamik.sln` file in Visual Studio.

*As of now, Dynamik uses [Premake 5](https://premake.github.io/) as the build system. But as an issue it does not set the precompiled headers to create. So all the modules in the `Modules` virtual folder must set the precompiled headers to create.*

If an error has occurred, make sure that the above steps are done correctly. If the error still arises, ask for help in the official [Discord Server](https://discord.gg/Tw5pQns). 

### Project system.
The engine is made up of a 4 main project types.
1. Modules (Runtime).
2. Studio.
3. Tests.
4. Tools.

#### Modules.
The modules are the core components of the engine and are used also by the studio. These are the main core components responsible for carrying out individual or collective and complex tasks. Usually modules are independent and only depend on the core module of the category. But some modules require multiple modules to handle tasks. All these are available under the `Modules` virtual folder. Almost all of the modules are static library files (*.lib).

#### Studio.
The studio is the main level editor of the engine. The concept of Dynamik is to provide a easy, powerful and robust systems to build game applications (which isn't strictly limited to games). This means that the studio will not support any tools to edit actual assets. What it does it manage AI, Edit the world state, Tools to debug the engine, and provide tools to analyze the game application. For this the studio uses different modules. The main module is the `Application` and it is a console application and contains the entry point to the studio. Almost all the modules are static library files.

#### Tests.
Tests are mostly console applications and is designed to test one or more modules at once. The project `Benchmark` is the recommended to test out the engine capabilities and as a tutorial for new members of the community (additional tutorials will be added). We highly recommend building and running the `Benchmark` project as the first application.
##### Note: The resources to these test modules are required to be downloaded separately. 

#### Tools.
Tools are the modules which al the three, Runtime, Studio and Tests use to utility tasks. Some of them are benchmarking, profiling, error logging and file management. These tools help the engine be platform independent. 

## Commenting
The engine uses 2 different styles of commenting in 3 different situations.
### Function, Class or Variable definition.
When commenting on a Function/ Method, Class/ Struct or Variables, if the definition or declaration is in the header file the following comment style is used.
```c++
/**
 * A test function.
 * 
 * @param a: An integer argument.
 * @param b: An iteger argument.
 */
void Function(int a, int b) {}

/**
 * An empty open class.
 */
class OpenClass {};

/**
 * A global integer variable.
 */
int Global = 0;
```

### Comment explaining a step or a function in a definition.
In the definition of a function, comments are used to explain or give an idea on what the step bellow is doing. For this the following comment style is used.
```c++
{
	// Integer variables.
	int x = 0;
	int y = 0;
	
	// Calculate the addition of the two integers.
	// This uses the Addition(,) function/ method.
	auto addition = Addition(x, y);
}
```

## Function/  Methods.
The engine uses *Pascal Case* for all the functions and methods in the engine. Private or Protected methods are allowed to use *Camel Case*. But if a class is using camel case for private or protected member methods, all the private or member methods must follow camel case.
```c++
class Object {
public:
	/**
	 * Default constructor.
	 */
	Object() {}

	/**
	 * Default destructor.
	 */
	~Object() {}

	/**
	 * A random function. 
	 */
	void Function1() {}

protected:
	/**
	 * Another random function.
	 */
	void function2() {}

	/**
	 * Same as before but with 3 except 2.
	 */
	void function3() {}
};
```

## Class/ Structs.
For classes or structs, all of them use *Pascal Case* and it is mandatory. 
```c++
/**
 * A simple structure. 
 */
struct Structure {};

/**
 * A simple object.
 */
class Object {};
```

In the engine, structs are usually used as PODs (Plain Old Data). These can be initialized but usually does not contain any functionalities. Typically structs are used to store data or used as initializers or descriptors.
Classes are used for objects which contains methods and are inheritable. 

Usually objects and structs contain the first character of the module to keep them organized. For modules starting with the same character, the following style may be applied.
```c++
// Graphics Core module.
class GObject {};

// Graphics Engine module.
class GEUtility {};
```

## Variables.
Variables can be categorized into to 3 main types,
- Global variables.
- Local variables.
- Function/ Method parameters.

### Global Variables.
Global variables are globally available typically defined or declared in a header file. Variables can be used internally by the engine or is exposed to the users. 
```c++
/**
 * A global variable which is exposed to the users.
 */
int FullyGlobal = 0;

/**
 * A partially global variable which is not exposed to the users 
 * but is used by the engine.
 */
int _PartiallyGlobal = 0;
```

Global variables will use *Pascal Case*. If the variable stores a pointer, *Hungarian notation* is used. This is not bound for other variable types but is loosely bound for boolean variables.
```c++
/**
 * A void pointer. 
 */
void* pDataStore = nullptr;

/**
 * A boolean variable.
 */
bool bIsTrue = false;

/**
 * An integer value.
 */
int Value = 0;
```

### Local Variables.
For these too the *Hungarian notation* is used just as in global variables but it is mandatory to use *Camel Case*. This is the only noticeable difference between global and local variables.
```c++
/**
 * A simple object.
 */
class Object {
public:
	/**
	 * Default constructor.
	 */
	Object() {}

	/**
	 * Default destructor.
	 */
	~Object() {}

	/**
	 * A simple function.
	 */
	void Function()
	{
		// Local integer.
		int x = 10;
	}

private:
	void* pPointer = nullptr;
};
```

### Function/ Method parameters. 
For function parameters, the same principal as local variables are used.
```c++
/**
 * A normal function.
 * 
 * @param x: Integer argument.
 * @param bIsTrue: Boolean argument.
 */
void Function(int x, bool bIstrue) {}
```

## Namespace.
The engine uses one main namespace to contain all of its objects, functions and structures. 
```c++
namespace DMK
{
	/**
	 * Global integer variable.
	 */
	int GlobalVar = 10;
	
	/**
	 * A random object.
	 */
	class Object {};
}
```

The engine may use internal or unnamed namespaces to keep internal and objects and functions which are not exposed to the users clean and readable.
```c++
// Root namespace.
namespace DMK
{
	// Unnamed namespace
	namespace
	{
		int HelloThere = 1;
	}

	// Internal namespace.
	namespace _Helper
	{
		int ItsDynamik = 2;
	}
}
```