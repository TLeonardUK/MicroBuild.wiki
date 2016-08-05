```ini
; MicroBuild
; Copyright (C) 2016 TwinDrills

[MicroBuild]
; This property defines what the minimum version of MicroBuild is required
; to process this file.
RequiredVersion=0.1

[Workspace]
; This is the name of this workspace, which will affect the output file names of
; generated files.
Name=MyWorkspaceName

; This is the location where project files for this workspace will be generated in.
Location=$(Workspace.Directory)/ProjectFiles

; This is the name of the project contained in this workspace that is started by default 
; when running the workspace in the IDE.
StartProject=MyProjectName

[Projects]
; This is the location of the project this workspace includes, you can have many projects in 
; a single workspace, and you can use wildcards in the paths to include in bulk.
Project=$(Workspace.Directory)/MyProjectName.ini

[Configurations]
; These are the different configurations the project can be built in, you can customise
; the build settings for each of these using if statements.
Configuration=Debug
Configuration=Release
Configuration=Shipping

[Platforms]
; These are the platforms the workspace can be built for.
Platform=x86
Platform=x64

[Defines]
; Here we define different defines depending on what target configuration the
; workspace is in.
if (Target.Configuration==Debug)
{
	Define=DEBUG_BUILD
}
else if (Target.Configuration==Release)
{
	Define=RELEASE_BUILD
}
else if (Target.Configuration==Shipping)
{
	Define=SHIPPING_BUILD
}
```