# Windows Installation

## Requried Tools

### pkg-config installation

1. Download the **pkg-config** binary from [this SourceForge link](https://sourceforge.net/projects/pkgconfiglite/).
2. Extract the **pkg-config** into the directory of your choosing (ex. `C:/pkg-config`).
3. Add directory with **pkg-config** to **PATH**:
	1. Open the `Edit the system environment variables` window. <br>
		<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/path/0.png">

	2. Open the `Environment Variables` subwindow. <br>
		<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/path/1.png">

	3. Add directory with the executable. <br>
		<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/path/2.png"> <br>
		<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/path/3.png">

	4. Confirm that the executable is reachable. <br>
		<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/path/4.png">

### CMake installation

1. Download **CMake** 3.31.8 installer from [the official site](https://cmake.org/files/v3.31/). <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/cmake/0.png">

2. Install **CMake**. Make sure to check the `Add CMake to the PATH environment variable` box. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/cmake/1.png">

3. Confirm that the executable is reachable. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/cmake/2.png">

### Python installation

1. Download **Python3** installer from [the official site](https://www.python.org/downloads/).

2. Install **Python3**. Make sure to check the `Add python.exe to PATH` box. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/python/0.png">

3. Confirm that the executable is reachable. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/python/1.png">

### Conan installation

1. Install **Conan** package manager using Python's **pip**:
	```bash
	pip install conan
	```
2. Confirm that the executable is reachable. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/conan/0.png">

3. Add new **Conan** remote:
	```bash
	conan remote add agh_coin https://artifactory.coin.agh.edu.pl/artifactory/api/conan/conan-local
	```

4. Confirm that **Conan** can connect to the new remote: <br>
	```bash
	conan list "archimedes/*" -r agh_coin
	```
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/conan/1.png">

## IDEs

### CLion installation

1. Download [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/). <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/clion/0.png">

2. Open the installer. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/clion/1.png">

3. Select `Desktop development with C++`. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/clion/2.png">

4. Download [**CLion** installer](https://www.jetbrains.com/clion/download/?section=windows). <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/clion/3.png">

5. Install **CLion**. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/clion/4.png">

6. Open **CLion** and select `Options Menu`. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/clion/5.png">

7. Inside options select `Settings`. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/clion/6.png">

8. Inside settings, select `Build, Execution, Deployment` -> `Toolchains`. Next, make sure that `Visual Studio` is the default option. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/clion/7.png">

9. Confirm that **CLion** select the correct Visual Studio toolset. Next, browse for the CMake with version `3.31.8`. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/clion/8.png">

10. Select CMake executable. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/clion/9.png">

11. Confirm that selected CMake executable has the correct version. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/clion/10.png">

12. Inside settings, select `Build, Execution, Deployment` -> `CMake`. Next, remove the `Debug` profile and check the `Reload CMake project on editing...` box. Then press `Apply` and `OK`. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/clion/11.png">

13. ***(OPTIONAL)*** Clone **archimedes** and open its directory in **CLion**. Next, enable all profiles that are flagged as `preset`. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/clion/12.png">

14. The IDE should automatically run CMake generation for each profile. Once CMake finishes generating, the directories presented on screenshot below should appear in **archimedes**' directory. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/clion/13.png">

15. ***(OPTIONAL)*** Confirm that targets: `archimedes_tests` and all examples are created. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/clion/14.png">

16. ***(OPTIONAL)*** Confirm that all targets have all the profiles available. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/clion/15.png">

17. ***(OPTIONAL)*** Build **archimedes** and run one of the examples. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/clion/16.png">

### Visual Studio installation

1. Download [Visual Studio installer](https://visualstudio.microsoft.com/vs/community/). <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/visual_studio/0.png">

2. Open the installer. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/visual_studio/1.png">

3. Inside the installer, select the `Desktop development with C++` and `Game Development with C++`. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/visual_studio/2.png">

4. Open **Visual Studio** and select `Continue without code`. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/visual_studio/3.png">

5. Select `Tools` -> `Options`. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/visual_studio/4.png">

6. Search the settings for `CMake` -> `General`, then select the `Always use CMake Presets` or `Use CMake Presets if available...`. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/visual_studio/5.png">

7. Select the `Enable custom CMake executable` and `Browse`. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/visual_studio/6.png">

8. Find the directory with CMake executable. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/visual_studio/7.png">

9. ***(OPTIONAL)*** Clone **archimedes** and open its directory in **Visual Studio** (`Open a local folder` in **Visual Studio** or `Open with Visual Studio` in Windows Explorer). Confirm that these configurations are available. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/visual_studio/8.png">

10. ***(OPTIONAL)*** Build **archimedes** and run one of the examples. <br>
	<img src="https://raw.githubusercontent.com/wiki/AGH-Code-Industry/archimedes/installation/windows/images/visual_studio/9.png">
