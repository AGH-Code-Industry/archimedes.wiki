# Installation
This guide was created based on Windows 11 with Visual Studio 17.6.5.

## Build tools

First, install latest versions of (check '**add to PATH**' options):
* Python: https://www.python.org/downloads/
* Conan:  https://conan.io/downloads/
* CMake:  https://cmake.org/download/

## Visual Studio settings

Second, install `C++ CMake tools for Windows` in Visual Studio Installer.

`IMAGE HERE`

Thrid, in Visual Studio `Tools -> Options -> CMake -> General` set `CMake configuration file` to `Never use CMake Presets`

`IMAGE HERE`

## Setting Archimedes
### Cloning Archimedes

Clone Archimedes into your repo using `git submodule`:

```powershell
git submodule add 'https://github.com/AGH-Code-Industry/archimedes' <dependencies>/archimedes
```

### Conan setup

Next, go to archimedes folder and create folder 'conan_files':
```powershell
New-Item conan_files -ItemType Directory
```

#### Conan profile setup

Now, create default conan profile with:
```powershell
conan profile detect --force
```
Most likely this profile is incorrect.

Open profiles directory in Explorer:
```powershell
explorer "$env:UserProfile\.conan2\profiles"
```

Copy and paste 2 copies of default profile and change their names to `archimedes` and `archimedes_debug`:

`IMAGES HERE`

Edit `archimedes` by changing option `compiler.cppstd` to `20`.

`IMAGE HERE`

Edit `archimedes_debug` likewise and change option `build_type` to `Debug` and add option `compiler.runtime_type=Debug`

`IMAGE HERE`

#### Installing packages

You can now install required packages with conan (it might take some time):
```powershell
conan install . --output-folder=conan_files --build=missing --profile=archimedes
conan install . --output-folder=conan_files --build=missing --profile=archimedes_debug
```

Next, open your repo folder in Visual Studio.

`IMAGE HERE`

Create configurations `x64-Debug` and `x64-Release`.

`IMAGE HERE`

For both configurations set setting `CMake generator` to `Visual Studio 17 2022 Win64`

`IMAGE HERE`

Now include it in your CMake file:

```cmake
...

add_subdirectory(extern/archimedes)
target_link_libraries(${PROJECT_NAME} archimedes)

...
```

You can now select configuration and build/debug your project.