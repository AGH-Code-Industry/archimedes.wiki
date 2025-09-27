# Windows Installation

## Requried Tools

### pkg-config installation

1. Download the **pkg-config** binary from [this SourceForge link](https://sourceforge.net/projects/pkgconfiglite/)
2. Extract the **pkg-config** into the directory of your choosing (ex. `C:/pkg-config`)
3. Add directory with **pkg-config** to **PATH**:
	1. Open the `Edit the system environment variables` window. <br>
	<img src="images/path/0.png">
	2. Open the `Environment Variables` subwindow. <br>
	<img src="images/path/1.png">
	3. Add directory with the executable. <br>
	<img src="images/path/2.png"> <br>
	<img src="images/path/3.png">
	4. Confirm that the executable is reachable. <br>
	<img src="images/path/4.png">

### CMake installation

1. Download **CMake** 3.31.8 installer from [the official site](https://cmake.org/files/v3.31/) <br>
<img src="images/cmake/0.png">
1. Install **CMake**. Make sure to check the `Add CMake to the PATH environment variable` box. <br>
<img src="images/cmake/1.png">
1. Confirm that the executable is reachable.
<img src="images/cmake/2.png">

### Python installation

1. Download **Python3** installer from [the official site](https://www.python.org/downloads/)
2. Install **Python3**. Make sure to check the `Add python.exe to PATH` box. <br>
<img src="images/python/0.png">
1. Confirm that the executable is reachable.
<img src="images/python/1.png">

### Conan installation

1. Install **Conan** package manager using Python's **pip**:
	```bash
	pip install conan
	```
2. Confirm that the executable is reachable <br>
<img src="images/conan/0.png">
1. Add new **Conan** remote:
	```bash
	conan remote add agh_coin https://artifactory.coin.agh.edu.pl/artifactory/api/conan/conan-local
	```
2. Confirm that **Conan** can connect to the new remote: <br>
	```bash
	conan list "archimedes/*" -r agh_coin
	```
	<img src="images/conan/1.png">

## IDEs

- CLion - [turorial link](./CLion.md)
- Visual Studio - [turorial link](./Visual_Studio.md)
