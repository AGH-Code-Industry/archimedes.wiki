# CLion installation

1. Download [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) <br>
<img src="images/clion/0.png">

1. Open the installer <br>
<img src="images/clion/1.png">

1. Select `Desktop development with C++` <br>
<img src="images/clion/2.png">

1. Download [**CLion** installer](https://www.jetbrains.com/clion/download/?section=windows). <br>
<img src="images/clion/3.png">

1. Install **CLion**. <br>
<img src="images/clion/4.png">

1. Open **CLion** and select `Options Menu`. <br>
<img src="images/clion/5.png">

1. Inside options select `Settings`. <br>
<img src="images/clion/6.png">

1. Inside settings, select `Build, Execution, Deployment` -> `Toolchains`. Next, make sure that `Visual Studio` is the default option. <br>
<img src="images/clion/7.png">

1. Confirm that **CLion** select the correct Visual Studio toolset. Next, browse for the CMake with version `3.31.8`. <br>
<img src="images/clion/8.png">

1. Select CMake executable. <br>
<img src="images/clion/9.png">

1. Confirm that selected CMake executable has the correct version. <br>
<img src="images/clion/10.png">

1. Inside settings, select `Build, Execution, Deployment` -> `CMake`. Next, remove the `Debug` profile and check the `Reload CMake project on editing...` box. Then press `Apply` and `OK`. <br>
<img src="images/clion/11.png">

1. ***(OPTIONAL)*** Clone **archimedes** and open its directory in **CLion**. Next, enable all profiles that are flagged as `preset`. <br>
<img src="images/clion/12.png">

1. The IDE should automatically run CMake generation for each profile. Once CMake finishes generating, the directories presented on screenshot below should appear in **archimedes**' directory. <br>
<img src="images/clion/13.png">

1. ***(OPTIONAL)*** Confirm that targets: `archimedes_tests` and all examples are created. <br>
<img src="images/clion/14.png">

1. ***(OPTIONAL)*** Confirm that all targets have all the profiles available. <br>
<img src="images/clion/15.png">

1. ***(OPTIONAL)*** Build **archimedes** and run one of the examples. <br>
<img src="images/clion/16.png">
