## Command Line Syntax
MicroBuild is a command line driven tool, it has no GUI. The following are the commands it accepts and the expected syntax. You can get MicroBuild to print help information for these tools at runtime by running it with no arguments.

See [[Configuration file overview]] for information on the configuration file that defines how project and workspace files are generated.


## Generate
`microbuild generate <Target> <WorkspaceFile>`

| Argument           | Description                                                               |
| ------------------ | ------------------------------------------------------------------------- |
| Target             | Target IDE to generate project files for, described below.                |
| WorkspaceFile      | Path to workspace file that defines how project files should be built.    |

Generates project files for the given target ide using the configuration information supplied in the WorkspaceFile (See [[Configuration file overview]] for a description of the configuration file syntax).

The following targets are currently supported:

| Target             | Generates Files For      |
| ------------------ | ------------------------ |
| vs2015             | Visual Studio 2015       |
| make               | GNU Makefile             |
| xcode              | XCode                    |


## Build
`microbuild build <WorkspaceFile> [-r] [-c=Configuration] [-p=Platform]`

| Argument           | Description                                                                            |
| ------------------ | -------------------------------------------------------------------------------------- |
| WorkspaceFile      | Path to workspace file that defines how project files should be built.                 |
| -r                 | Performs a full rebuild if supplied.                                                   |
| -c                 | Determines what configuration (debug, release, etc) the worksppace should be built in. |
| -p                 | Determines what platform (x86, x64, arm, etc) the workspace should be built in.        |

Builds project files previously generated using the workspace configuration file using the generate command above. If files have not been previously generated this command will fail. 

Some target ide's are not buildable on all platforms and will fail when using this command. For example you cannot build xcode projects on windows and so forth.


## Clean
`microbuild clean <WorkspaceFile>`

| Argument           | Description                                                                            |
| ------------------ | -------------------------------------------------------------------------------------- |
| WorkspaceFile      | Path to workspace file that the files to clean were built from.                        |

Cleans up all intermediate files previously generated using the given workspace configuration file. Note that this will remove all files, including the project files, you will have to regenerate project files again if you wish to build the workspace. If you just wish to do a full rebuild on a project pass -r to the Build command and described above.


## Package
`microbuild package <WorkspaceFile> <PackageDirectory> [-r] [-c=Configuration] [-p=Platform]`

| Argument           | Description                                                                            |
| ------------------ | -------------------------------------------------------------------------------------- |
| WorkspaceFile      | Path to workspace file that the files to clean were built from.                        |
| PackageDirectory   | Path to the directory the packaged files should be stored in.                          |
| -r                 | Performs a full rebuild if supplied.                                                   |
| -c                 | Determines what configuration (debug, release, etc) the worksppace should be built in. |
| -p                 | Determines what platform (x86, x64, arm, etc) the workspace should be built in.        |

Packages the project for release based on the packaging commands provided in the configuration file. Before packaging the project this command will also build it.

Packaging is done by running each package command in each project file followed by each package command in the workspace file. Information on the package command is available on the [[Common Schema]] page.

## Help
`microbuild help`

Prints a simplified version of this page to the TTY.


## Version
`microbuild version`

Prints out the version number and time of build.


## Global flags

These are flags that can be passed for any of the above commands and are usually used for the purpose of debugging.

| Argument           | Description                                                               |
| ------------------ | ------------------------------------------------------------------------- |
| -v                 | Writes out verbose logging information to stdout.                         |
