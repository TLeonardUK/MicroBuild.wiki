## Format Overview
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

Comments can be inserted using the ; character. Everything on the line following the character is considered a comment. Be aware that you cannot follow a key-value pair with an inline comment (otherwise values with ;'s in them would not function).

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
The biggest difference from normal INI files is that the format supports conditional key-value pairs, ones that are only defined if certain expressions evaluate to true. This can be used to do things like turn optimization on/off in different configurations, link debug libraries in debug builds, etc.

The syntax used is similar to C if statements:

```ini
[Defines]
if (Target.Configuration==Debug)
{
	Define=MB_DEBUG_BUILD
}
```

This means that the Define key is only ever created in the Debug configuration of the generated project/workspace files.

You can reference any other values defined in the configuration file in these expressions using the syntax:

```ini
GroupName.KeyName
```

You can leave off GroupName if you wish, in this case the current group will be searched for the key.

If the key is an array it will evaluate the expression based on the first value. 

This all means things like this are entirely valid:

```ini
[MySettings]
bShouldDefineDebug=true

[Defines]
if (MySettings.bShouldDefineDebug==true)
{
	Define=MB_DEBUG_BUILD
}
```

Like C the expressions also support else and else-if statements:

```ini
[Defines]
if (Target.Configuration==Debug)
{
	Define=MB_DEBUG_BUILD
}
else if (Target.Configuration==Release)
{
	Define=MB_RELEASE_BUILD
}
else if (Target.Configuration==Shipping)
{
	Define=MB_SHIPPING_BUILD
}
```

The expressions used as the condition support the following operators. All expressions must resolve to a boolean value.

| Precedence    | Operators            |
| ------------- | -------------------- | 
| 0             | && ||                |
| 1             | < <= > >= == != ~=   |
| 2             | !                    |
| 3             | ()                   |
| 4             | Literals             |

This means you can easily do complex expressions such as:

```ini
[Defines]
if (!(Target.Configuration==Debug || Target.Configuration==Release) && Target.Platform != (PS4))
{
	Define=MB_DEBUG_BUILD
}
```

There are various pre-defined keys that you can use to test against the current configuration/platform/etc, these are defined in the various schemas (check [[Configuration file overview]] for details).

## Match Operator (~=)
We also include a special operator for commonly used string matching, it allows you to test a string value against a pattern which contains various wildcards. If the pattern contains no wildcards, this is the same as a straight == comparison.

You can use this to do things such as having per-platform libraries and only building them if we are targeting the correct platform, eg:

```ini
[Build]
if (Project.Name~="*-Windows" && Host.Platform!=Windows)
{
	ShouldBuild=False
}
else if (Project.Name~="*-MacOS" && Host.Platform!=MacOS)
{
	ShouldBuild=False
}
else if (Project.Name~="*-Linux" && Host.Platform!=Linux)
{
	ShouldBuild=False
}
```

## Token Replacement
It is also possible to insert the value of other keys into the value of a key you are defining. This is known as token replacement. This is done using the following syntax:

```ini
$(GroupName.KeyName)
```

You can leave off GroupName if you wish, in this case the current group will be searched for the key.

If the key is an array the value used in the replacement will be the first value in the array.

This allows you to do things like this:

```ini
[Project]
Name=MicroBuild
Location=$(Workspace.Directory)/../ProjectFiles/$(Name)
OutputName=$(Name)_$(Host.Platform)_$(Target.Platform)_$(Target.Configuration)
```

## Paths
Its important to note that any path values defined in MicroBuild files are expected to ALWAYS be absolute paths, relative paths are never used, this reduces ambiguation errors. To allow referencing relative files, there are various paths keys that are pre-defined with the project/workspace directories that you can prefix your own relative paths with using token replacement.