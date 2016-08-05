## Common Schema
This page defines all the values that MicroBuild accesses that are shared between both project and workspace files. This page is divided into groups, the name of each of these groups is the INI group the key is expected to be contained in.

## MicroBuild 

<table>
<tr><td colspan="2"><i>
RequiredVersion
</i></td></tr>
<tr><td><b>Type</b></td><td>
float
</td></tr>
<tr><td><b>Default</b></td><td>
Unset
</td></tr>
<tr><td><b>Description</b></td><td>
Can be set to a specific MicroBuild version (run microbuild with the version command to get the current version). If the version of MicroBuild is lower that this version when it attempts to load a configuration file it will abort with an error.
</td></tr>
</table>

## Host 

<table style="width:100%;">
<tr><td colspan="2"><i>
Platform
</i></td></tr>
<tr><td><b>Type</b></td><td>
EHostPlatform
</td></tr>
<tr><td><b>Default</b></td><td>
-
</td></tr>
<tr><td><b>Description</b></td><td>
Automatically defined to the name of the platform of the host.<br/><br/>
<table>
<tr><td><b>Valid Options</b></td></tr>
<tr><td>Windows</td></tr>
<tr><td>Linux</td></tr>
<tr><td>MacOS</td></tr>
</table>
</td></tr>
</table>

<table>
<tr><td colspan="2"><i>
ExeExtension
</i></td></tr>
<tr><td><b>Type</b></td><td>
String
</td></tr>
<tr><td><b>Default</b></td><td>
Windows=.exe, Linux=Blank, MacOS=Blank
</td></tr>
<tr><td><b>Description</b></td><td>
Automatically defined to the default executable extension of the host.
</td></tr>
</table>

<table>
<tr><td colspan="2"><i>
StaticLibExtension
</i></td></tr>
<tr><td><b>Type</b></td><td>
String
</td></tr>
<tr><td><b>Default</b></td><td>
Windows=.lib, Linux=.a, MacOS=.a
</td></tr>
<tr><td><b>Description</b></td><td>
Automatically defined to the default static library extension of the host.
</td></tr>
</table>

<table>
<tr><td colspan="2"><i>
DynamicLibExtension
</i></td></tr>
<tr><td><b>Type</b></td><td>
String
</td></tr>
<tr><td><b>Default</b></td><td>
Windows=.dll, Linux=.so, MacOS=.dylib
</td></tr>
<tr><td><b>Description</b></td><td>
Automatically defined to the default dynamic library extension of the host.
</td></tr>
</table>

<table>
<tr><td colspan="2"><i>
Architecture
</i></td></tr>
<tr><td><b>Type</b></td><td>
EHostArchitecture
</td></tr>
<tr><td><b>Default</b></td><td>
-
</td></tr>
<tr><td><b>Description</b></td><td>
Automatically defined to the architecture of the host.<br/><br/>
<table>
<tr><td><b>Valid Options</b></td></tr>
<tr><td>x86</td></tr>
<tr><td>x64</td></tr>
</table>
</td></tr>
</table>

## Target 

<table>
<tr><td colspan="2"><i>
Configuration
</i></td></tr>
<tr><td><b>Type</b></td><td>
String
</td></tr>
<tr><td><b>Default</b></td><td>
-
</td></tr>
<tr><td><b>Description</b></td><td>
Automatically defined to the configuration of project file currently being generated.
</td></tr>
</table>

<table>
<tr><td colspan="2"><i>
Platform
</i></td></tr>
<tr><td><b>Type</b></td><td>
EPlatform
</td></tr>
<tr><td><b>Default</b></td><td>
-
</td></tr>
<tr><td><b>Description</b></td><td>
Automatically defined to the platform of project file currently being generated.<br/><br/>
<table>
<tr><td><b>Valid Options</b></td></tr>
<tr><td>x86</td></tr>
<tr><td>x64</td></tr>
<tr><td>ARM</td></tr>
<tr><td>ARM64</td></tr>
<tr><td>AnyCPU</td></tr>
</table>
</td></tr>
</table>

<table>
<tr><td colspan="2"><i>
IDE
</i></td></tr>
<tr><td><b>Type</b></td><td>
String
</td></tr>
<tr><td><b>Default</b></td><td>
-
</td></tr>
<tr><td><b>Description</b></td><td>
Automatically defined to the ide the project file are currently being generated for.<br/><br/>
<table>
<tr><td><b>Valid Options</b></td></tr>
<tr><td>vs2015</td></tr>
<tr><td>make</td></tr>
<tr><td>xcode</td></tr>
</table>
</td></tr>
</table>

<table>
<tr><td colspan="2"><i>
Timestamp
</i></td></tr>
<tr><td><b>Type</b></td><td>
String
</td></tr>
<tr><td><b>Default</b></td><td>
-
</td></tr>
<tr><td><b>Description</b></td><td>
Automatically defined to the current timestamp in DDMMYYYY.
</td></tr>
</table>

<table>
<tr><td colspan="2"><i>
PackageDirectory
</i></td></tr>
<tr><td><b>Type</b></td><td>
Path
</td></tr>
<tr><td><b>Default</b></td><td>
-
</td></tr>
<tr><td><b>Description</b></td><td>
Automatically defined to the directory the package is being built in.
</td></tr>
</table>

## Package 

<table>
<tr><td colspan="2"><i>
Command
</i></td></tr>
<tr><td><b>Type</b></td><td>
Array of String
</td></tr>
<tr><td><b>Default</b></td><td>
-
</td></tr>
<tr><td><b>Description</b></td><td>
Defines an individual command to run while packaging. When packaging all project commands are ran first, then the workspace commands ran after.<br/><br/>
<table>
<tr><td><b>Available Commands:</b></td></tr>
<tr><td>copy Source Destination</td></tr>
<tr><td>delete Destination</td></tr>
<tr><td>archive Source Destination</td></tr>
</table>
</td></tr>
</table>