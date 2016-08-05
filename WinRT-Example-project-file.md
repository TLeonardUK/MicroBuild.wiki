```ini
; MicroBuild
; Copyright (C) 2016 TwinDrills

[MicroBuild]
; This property defines what the minimum version of MicroBuild is required
; to process this file.
RequiredVersion=0.1

[Project]
; This is the name of this workspace, which will affect the output file names of
; generated files.
Name=MyProject

; This is the location where project files for this workspace will be generated in.
Location=$(Workspace.Directory)/ProjectFiles/$(Name)

; This is the location where the built outputs (exe's, dll's, etc) of the project will be stored.
OutputDirectory=$(Workspace.Directory)/ProjectFiles/Bin/$(Name)

; This is the location where intermediate build data is written to.
IntermediateDirectory=$(Workspace.Directory)/ProjectFiles/Obj/$(Name)

; This is the type of output we want the project to create, there are various kinds, check the 
; schema document for details. In this case we are creating a simple command line exe.
OutputType=ConsoleApp

; This is the name given to the output of the project (exe's, dll's, etc).
OutputName=$(Name)

; This is the extension attached to the output name. To define this we are using a special
; token replacement, Host.ExeExtension which will change depending on the appropriate extension
; for each platform.
OutputExtension=$(Host.ExeExtension)

; This defines our project as a C++ project.
Language=Cpp

; This switches the compiler to compile for the WinRT windows subsystem rather than
; the default native subsystem.
Subsystem=WinRT

[Files]
; These patterns below will cause all files they match to be included in the project for building.
; You can use wildcards to match one level deep, and recursive wildcards (**) to match multiple directories
; deep. 
File=$(Project.Directory)/MyProject/**.h
File=$(Project.Directory)/MyProject/**.cpp
File=$(Project.Directory)/MyProject/**.txt

[VirtualPaths]
; This virtual path will cause all files included above to be placed in virtual directories
; in the IDE's project view. You can use this to layout files differently to how they
; exist on disk.
Documents=$(Project.Directory)/MyProject/**.txt

[Build]
; Here we define different optimization levels depending on what configuration
; the project file is being built in.
if (Target.Configuration==Debug)
{
	OptimizationLevel=Debug
}
else
{
	OptimizationLevel=Full
}
WarningLevel=High

[WinRT]
; This defines the default-locale the project is built for.
Locale=en-US

; This defines the platform toolkit to target.
PlaformVersion=10.0.10586.0

; This defines the minimum version of the platform toolkit this app
; will be able to run on.
PlaformMinVersion=10.0.10240.0

; This defines the key that the project will be signed with
; when deployed.
PackageSigningKey=$(Project.Directory)/Project/App.pfx

; This defines which file to use as the AppXManifest for the project.
Manifest=$(Project.Directory)/Project/App.appxmanifest
```