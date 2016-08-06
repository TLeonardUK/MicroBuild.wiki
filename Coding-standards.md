# Namespaces
* All classes and functions should belong to a namespace, we try to avoid polluting the global namespace. 
* The outer namespace for all code in microbuild should be MicroBuild.
* Avoid nesting namespaces, one level deep under the MicroBuild namespace is fine, do not go further.

# Trailing Scope Comments
* Any scope that is of significant length should have a trailing comment showing what scope the trailing brace belongs to:

NO:
```cpp
namespace MicroBuild {

// Lots of code

}; 
```

YES:
```cpp
namespace MicroBuild {

// Lots of code

}; // namespace MicroBuild
```

# Bracing Style
* We use the Allman style of bracing, the opening brace of a scope always goes on the next line. 

NO:
```cpp
if (something) {
}
```

YES:
```cpp
if (something)
{
}
```

* Braces should always be used, even if the scope block is a single line long, and never do inline scope blocks.

NO:
```cpp
if (something) 
    MyFunction();
```

NO:
```cpp
if (something) MyFunction();
```

YES:
```cpp
if (something)
{
    MyFunction();
}
```

# Copyright Notices
* All files should begin with the standard MicroBuild GPL license notice, as follows:

```cpp
/*
MicroBuild
Copyright (C) 2016 TwinDrills

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <http://www.gnu.org/licenses/>.
*/
```

# Include Guards
* We do not use include guards, we instead use #pragma once, which all modern compilers now support.

```cpp
#pragma once
```

# Global State
* Global state should never be used without a very good reason. This includes static variables nested in other classes.

# Classes As Namespaces
* Do not create classes that contain static functionality only. Use a namespace for this.

NO:
```cpp
class StringHelper
{
public:
    static std::string Trim(const std::string& other);
};
```

YES:
```cpp
namespace StringHelper
{
    std::string Trim(const std::string& other);
}; // namespace StringHelper;
```

# Line Formatting
* We use tabs for indenting, our tabs are always 4 spaces wide.
* Lines should be no longer than 80 characters, if you line is longer, consider how you can break it up.
* This is a flexible rule, there are exceptions to it, where shorting code would make it less readable, but try to keep to it as much as you can.
* Always intent one line for each scope you are within.

YES:
```cpp
class MyClass
{
    void MyFunction();
};
```

NO:
```cpp
class MyClass
{
void MyFunction();
}
```

* There are 3 exceptions to this rule;
 * The root namespace does not cause indentation.
 * Case statements in switches are inline with their scope.
 * Access modifiers in classes are inline with their scope.

YES:
```cpp
namespace X {

MyFunction();

};
```

YES:
```cpp
switch (X)
{
case Y:
    {
        MyFunction();
    }
};
```

YES:
```cpp
class MyClass
{
private:
    MyFunction();
};
```

# Comments
* Always comments on the line above what you are describing.

YES:
```cpp
// This function call does X.
MyFunctionCall();
```

NO:
```cpp
MyFunctionCall();
// That function did X.
```

* Do not make inline comments.

NO:
```cpp
MyFunctionCall(); // That function did X.
```
NO:
```cpp
MyFunctionCall(int MyVar /* Does Something */);
```

* Multiline comments should use multiple single line comments //. The exception to this is exceptionally large blocks of text such as the license text at the start of each file.

# Enums
* We use strongly typed enums.

YES:
```cpp
enum class MyEnum
{
    MyKey1,
    MyKey2
};
```

NO:
```cpp
class MyEnum
{
    enum Type 
    {
        MyKey1,
        MyKey2
    };
};
```

NO:
```cpp
enum MyEnum
{
    MyKey1,
    MyKey2
};
```

# Pointers & References
* Always use nullptr over NULL.
* Always pass references rather than pointers if the code its being passed to do not consider null a valid option.

# Const
* Const should be used everywhere, if something is not expected to be modified it should be const.
* The exception to this is primitive types, eg. "const int" parameters generally help no-one.

# Functions
* If splitting arguments onto multiple lines, only declare one argument per line, do not mix and match splitting.

YES:
```cpp
void MyFunction(
    int Var1,
    int Var2
);   
```

NO:
```cpp
void MyFunction(
    int Var1, int Var2,
    int Var3
);   
```

* If functions are floating, they should be contained in their own namespace.

NO:
```cpp
namespace MicroBuild {

std::string Trim(const std::string& Var);
   
};
```


YES:
```cpp
namespace MicroBuild {
namespace Strings {

std::string Trim(const std::string& Var);
   
};
};
```


* Prefer function overloads rather than default values where possible.
* If passing types that are copy-constructor heavy, consider passing them as a const reference instead.
* Functions and their parameters should be named using pascal case.

YES:
```cpp
void MyFunction(int MyVar);
```

NO
```cpp
void myFunction(int MyVar);
```

NO
```cpp
void MyFunction(int myVar);
```

# Variables
* Local variables should be named with camel case.

YES:
```cpp
int myVar;
```

NO
```cpp
int MyVar;
```

* Constant variables anywhere should be named with camel case.

YES:
```cpp
const int MyVar = 1;
```

NO
```cpp
const int myVar = 1;
```

# Structs
* If structs are used, they should be used for simple POD types, access modifiers should not be used within them, everything should be public.
* Structsshould be named in pascal case.

YES:
```cpp
struct Container
```

NO
```cpp
struct container
```

# Classes
* Classes should be named in pascal case.

YES:
```cpp
class BuildCommand
```

NO
```cpp
class buildCommand
```

* Classes should be named using a Noun (eg. Command) where possible, and a verb noun pair if required (eg. BuildCommand).
* Classes should only have one of each access modifier, do not try to create semantic grouping using access modifiers.
* Classes should be organised in the order:
  * Public Methods
  * Public Variables
  * Protected Methods
  * Protected Variables
  * Private Methods
  * Private Variables
* Class methods should be named with camel case and prefixed with m_:

YES:
```cpp
int m_myVariable;
```

NO
```cpp
int myVariable;
```  

NO
```cpp
int m_MyVariable;
```  

# Primitive Types
* If code relies on word size, use the std types uint32_t, etc.

# Casting
* Avoid unnecessary casting.
* Always prefer C++ casts over C casts.

YES:
```cpp
static_cast<int>(x);
```

YES:
```cpp
reinterpret_cast<int*>(x);
```

YES:
```cpp
static_cast<MyClass*>(x);
```

NO:
```cpp
(int)x;
```

# Exceptions
* We do not use exceptions. 
* Its acceptable to handle exceptions from third party code, but internal code should never be throw or catching exceptions.

# RTTI
* We do not use RTTI, heavy use of RTTI tends to meant there is a design flaw somewhere. Do not rely on it. This includes the use of dynamic_cast.

# Preprocessor
* Use preprocessor statements sparingly.
* All preprocessor defines should be declared in block capitals with underscores separating the words.

YES:
```cpp
#define MY_MACRO(x)
```

NO:
```cpp
#define MyMacro(x)
```

NO:
```cpp
#define MYMACRO(x)
```