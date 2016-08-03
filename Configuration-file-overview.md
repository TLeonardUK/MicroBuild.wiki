## Configuration Overview
When setting up a workspace to be generated in MicroBuild you always have a single workspace configuration file, and one or more project configuration files for each project contained in the workspace.

To structure these configuration files MicroBuild uses its own file format, which is essentially the standard INI format with a couple of additional features.

## Key-Value Pairs
The basic element of these files is the key-value pair, which associates a value with a specific name. These are defined using the following syntax.

```ini
Key=Value
```

The value is defined as whatever follows the equals sign until the end of the line. (Inline comments are not supported!).

Multiple values can be grouped together by using a group tag, all values that follow until the next tag are grouped using this tag. eg:

```ini
[GroupName]
Key1=Value1
Key2=Value2
```

Groups do not have to be declared singularly, you can define them multiple times if required, though its usually cleaner to just have one declaration. 

```ini
[Group1]
Key1=Value1
Key2=Value2

[Group2]
Key3=Value3

[Group1]
Key4=Value4
```

Comments can be inserted using the ; character. Everything on the line following the character is considered a comment. Be aware that you cannot follow a key-value pair with an inline character (otherwise values with ;'s in them would not function).

```ini
; This is a comment.
[Group1]
Key1=Value1
Key2=Value2
```

Keys in key-value pairs can also be defined multiple times, the important thing to note about this is that it doesn't overwrite the previous key, instead it turns the key into an array which can hold multiple values. This allows us to do things like this:

```ini
[Platforms]
Platform=x86
Platform=x64
Platform=ARM
```

## File Includes
You can include other files into the file using the include command, this is primarily useful if you want to extract and keep separate any duplicate or generic code you commonly use.

```ini
include("OtherFile.ini")
```

## Conditional Defines
TODO

## Token Replacement
TODO

## Project Schema
TODO

## Workspace Schema
TODO