## Configuration Overview
When setting up a workspace to be generated in MicroBuild you always have a single workspace configuration file, and one or more project configuration files for each project contained in the workspace.

## File Format
The configuration files are defined using a simple INI-style format, this is documented here: [[Configuration file format]]. Please read it before attempting to create configuration files, its essential knowledge!

## Inheritance
Project files inherit the properties of the workspace file that includes them, this allows defining workspace-wide project configuration for this that never change in each project (for example supported configurations and platforms).

## Common Schema
Project and workspace files share a common schema, which defines generic keys that can be defined for either. It also contains a number of keys that are automatically defined for convenience (such as the current configuration, the file locations and directories, the host platform and so forth).

That common schema is explained here:

[[Common Schema]].

## Project/Workspace Schema
Project and workspace files also contain their own schemas that contain keys specific to what they need, they are explained here:

[[Project Schema]]

[[Workspace Schema]]


