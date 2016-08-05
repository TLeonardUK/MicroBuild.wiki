## Workspace Schema
This page defines all the values that MicroBuild accesses that are specific to workspace files. This page is divided into groups, the name of each of these groups is the INI group the key is expected to be contained in.

## Workspace

<table>
<tr><td colspan="2"><i>
Name
</i></td></tr>
<tr><td><b>Type</b></td><td>
String
</td></tr>
<tr><td><b>Default</b></td><td>
Unset
</td></tr>
<tr><td><b>Required</b></td><td>
True
</td></tr>
<tr><td><b>Description</b></td><td>
Name of workspace, used for output file and workspace descriptions.
</td></tr>
</table>

<table>
<tr><td colspan="2"><i>
Location
</i></td></tr>
<tr><td><b>Type</b></td><td>
Path
</td></tr>
<tr><td><b>Default</b></td><td>
Unset
</td></tr>
<tr><td><b>Required</b></td><td>
True
</td></tr>
<tr><td><b>Description</b></td><td>
Output folder that workspace files are generated in.
</td></tr>
</table>

<table>
<tr><td colspan="2"><i>
StartProject
</i></td></tr>
<tr><td><b>Type</b></td><td>
String
</td></tr>
<tr><td><b>Default</b></td><td>
Unset
</td></tr>
<tr><td><b>Description</b></td><td>
The name of the project that should be built on startup.
</td></tr>
</table>

<table>
<tr><td colspan="2"><i>
Directory
</i></td></tr>
<tr><td><b>Type</b></td><td>
Path
</td></tr>
<tr><td><b>Default</b></td><td>

</td></tr>
<tr><td><b>Description</b></td><td>
Automatically defined to the directory the workspace file is contained in.
</td></tr>
</table>

<table>
<tr><td colspan="2"><i>
File
</i></td></tr>
<tr><td><b>Type</b></td><td>
Path
</td></tr>
<tr><td><b>Default</b></td><td>

</td></tr>
<tr><td><b>Description</b></td><td>
Automatically defined to the path to the workspace file.
</td></tr>
</table>


## Configurations

<table>
<tr><td colspan="2"><i>
Configuration
</i></td></tr>
<tr><td><b>Type</b></td><td>
Array of String
</td></tr>
<tr><td><b>Default</b></td><td>
Unset
</td></tr>
<tr><td><b>Required</b></td><td>
True
</td></tr>
<tr><td><b>Description</b></td><td>
Configurations that should be generated for this workspace.
</td></tr>
</table>


## Platforms

<table>
<tr><td colspan="2"><i>
Platform
</i></td></tr>
<tr><td><b>Type</b></td><td>
Array of EPlatform
</td></tr>
<tr><td><b>Default</b></td><td>
Unset
</td></tr>
<tr><td><b>Required</b></td><td>
True
</td></tr>
<tr><td><b>Description</b></td><td>
Platforms that should be generated for this workspace.
</td></tr>
</table>


## Projects

<table>
<tr><td colspan="2"><i>
Project
</i></td></tr>
<tr><td><b>Type</b></td><td>
Array of Path
</td></tr>
<tr><td><b>Default</b></td><td>
Unset
</td></tr>
<tr><td><b>Required</b></td><td>
True
</td></tr>
<tr><td><b>Description</b></td><td>
Location of projects to include in workspace. Can contain wildcards (*) and recursive wildcards (**).
</td></tr>
</table>


## WorkspaceFiles

<table>
<tr><td colspan="2"><i>
File
</i></td></tr>
<tr><td><b>Type</b></td><td>
Array of Path
</td></tr>
<tr><td><b>Default</b></td><td>
Unset
</td></tr>
<tr><td><b>Description</b></td><td>
Location of files to include in workspace. Can contain wildcards (*) and recursive wildcards (**).
</td></tr>
</table>


## WorkspaceVirtualPaths

<table>
<tr><td colspan="2"><i>
*
</i></td></tr>
<tr><td><b>Type</b></td><td>
Array of Key-Value Pairs
</td></tr>
<tr><td><b>Default</b></td><td>

</td></tr>
<tr><td><b>Description</b></td><td>
Defines a key-value pair, with the value being a path pattern to match workspace files against, and the key being a virtual path that the file will be placed under in the output workspace file. In the virtual path * will be expanded to the matched workspace path, explicitly provided path segments in the path pattern will be exluded from the expansion.
</td></tr>
</table>

