# Development information

## Writing Code

See the following documents for guidelines/settings to use:

* [Qt Creator Editor Settings](#Qt-Creator-Editor-Settings)
* [Coding-Guidelines](Coding-Guidelines)


## Building via command line

Building the solver is automated via command line scripts:

On Linux/Mac:

```bash
    cd build/cmake
    # build with 4 CPUs in release mode
    ./build.sh 4 release
```

On Windows:

```batch
    cd build/cmake
    # build with 4 CPUs in release mode
    build.bat 4 release
```

## Deployment

OpenHAM is just a single command line executable, statically built against dependend libraries. All you need to do is copy the executable.

On Windows you may need to copy the following DLLs alongside the executable, unless already installed on the target machine (via VC redistributable or similar).

**When building with VC 2015**:

* `msvcp140.dll`
* `vcruntime140.dll`

**When building with GCC**:

* `libgcc_s_dw2-1.dll`
* `libstdc++-6.dll`
* `libwinpthread-1.dll`


## QtCreator Configuration

Using Qt Creator for development is recommended. To ensure consistency in source code, please use the following settings to configure your editor.

### General Editor Settings

Open the configuration pages (`Extras->Einstellungen.../ Extras->Settings...`):
 * Text editor -> Behavior:

        Use Spaces instead of Tabs = off
        Tab width = 4
        Clean whitespaces = Entire Document

* Text editor -> Display (try to keep lines within this limit):

        Show right margin = 100 chars

### Default Naming Conventions for new Files

1. Open the menu and go to Options/Preferences.
2. Open and select the C++ conventions. 
3. Remove the lower case option for filenames and save your configuration by clicking Apply/OK. 

