# Installation
This guide was created based on `Windows 11` with `Visual Studio 17.6.5` and `PowerShell`.

## Build tools

First, install latest versions of (check '**add to PATH**' options):
* Python: https://www.python.org/downloads/
* Conan:  https://conan.io/downloads/
* CMake:  https://cmake.org/download/

## Visual Studio settings

Second, install `C++ CMake tools for Windows` in Visual Studio Installer:

![cmake4windows](https://github.com/AGH-Code-Industry/archimedes/assets/72704303/4f3c6dd7-778f-4b64-ae1a-d8bec31617ec)

Thrid, in Visual Studio `Tools -> Options -> CMake -> General` set `CMake configuration file` to `Never use CMake Presets`:

![cmake_presets](https://github.com/AGH-Code-Industry/archimedes/assets/72704303/ea0d5def-d0df-4faa-950e-8d690d9436a0)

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

Copy and paste 2 copies of `default` profile and change their names to `archimedes` and `archimedes_debug`:

![conan_profiles](https://github.com/AGH-Code-Industry/archimedes/assets/72704303/7b88847e-ca54-4cca-9f94-3bae6a59a712)

Edit `archimedes` by changing option `compiler.cppstd` to `20`:

![profile_normal](https://github.com/AGH-Code-Industry/archimedes/assets/72704303/2666b98e-d607-46a2-a689-ad4b291e29e2)

Edit `archimedes_debug` likewise and change option `build_type` to `Debug` and add option `compiler.runtime_type=Debug`:

![profile_debug](https://github.com/AGH-Code-Industry/archimedes/assets/72704303/f76ca1ac-f71f-4b63-949a-b10e368f2b0c)

#### Installing packages

You can now install required packages with conan (it might take some time):
```powershell
conan install . --output-folder=conan_files --build=missing --profile=archimedes
conan install . --output-folder=conan_files --build=missing --profile=archimedes_debug
```

Next, open your repo folder in Visual Studio:

![open_repo](https://github.com/AGH-Code-Industry/archimedes/assets/72704303/fef43e18-ac30-42fa-9b8a-9a10776d8aaa)

Create configurations `x64-Debug` and `x64-Release`:

![create_conf1](https://github.com/AGH-Code-Industry/archimedes/assets/72704303/3c7b58ab-2ebf-4be5-95d8-671cc63fbf53)
![create_conf2](https://github.com/AGH-Code-Industry/archimedes/assets/72704303/8576904f-4619-4e4c-939c-80515b8efbfa)

For both configurations set setting `CMake generator` to `Visual Studio 17 2022 Win64`:

![create_conf3](https://github.com/AGH-Code-Industry/archimedes/assets/72704303/bd5ad8d8-a8f6-4b93-9e4f-7309abcc7184)
![create_conf4](https://github.com/AGH-Code-Industry/archimedes/assets/72704303/b39b91ae-29d5-41c2-abe8-f73c83ea35f2)

Now include it in your CMake file:

```cmake
...

add_subdirectory(extern/archimedes)
target_link_libraries(${PROJECT_NAME} archimedes)

...
```
Save(`CTRL-S`) CMake file to reload it in Visual Studio.

You can now select configuration and build/debug your project.