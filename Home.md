# Build Setup

First install the dependencies: Qt5 development files (Win64 OpenGL on Windows) and CMake
* http://www.qt.io/download-open-source/ --> Qt online installer for Windows
* On Debian/Ubuntu: Package qttools5-dev should install everything that VTK expects to find.

## Environment Setup
On Windows, you will need to setup some environment variables so that CMake will find Qt and Libzeug when setting up Geohazardvis, and to find their dll's at runtime. It's better to do this beforehand, to make sure that CMake and Visual Studio will use this environment.

* `LIBZEUG_DIR` -- set this to the folder where you want to install Libzeug. It's easier if you can modify it's contents without admin previleges.
* `PATH` -- append your LIBZEUG_DIR/bin
* `PATH` -- append the Qt install subfolder that contains qmake.exe. This is `C:\Qt\5.3\msvc2013_64_opengl\bin` by default.
    
## Compile VTK
* `git clone https://github.com/Kitware/VTK`
* create a CMake build folder for VTK (could be ./build subfolder of the source tree or somewhere else)
* Open a command line inside the VTK build folder
* Now we setup a VTK build exclusivly with modules needed for the project:
    * `cmake -C geohazardvis_sourc_dir/setup_build/VTK_CMake_init.txt -G "cmake_generator" VTK_source_dir`
    * replace geohazardvis_source_dir and VTK_source_dir to match your setup
    * on Windows, replace "cmake_generator" with "Visual Studio 12 Win64"
    * on Linux, you can leave out the "-G cmake_generator" option, which will result in a traditional Makefile build setup.
* Make sure to use the same CMake build type in VTK and Geohazardvis:
    * Available build types are: Debug (default), Release, RelWithDebInfo, MinSizeRel
    * In Visual Studio, you can compile VTK (and Geohazardvis) with all build types in one CMake build setup: In the IDE, select a build type in the toolbar dropdown list and compile the whole solution.
    * For Linux/Makefile project, you have to specify the build type in CMake: start the CMake GUI (`cmake-gui` on the command line); enter your VTK build folder in the second input line; in the configuration list, search for `CMAKE_BUILD_TYPE` and change it's value to the type you want to use.
* Now compile VTK in its build folder: on Windows, open the VTK.sln file for Visual Studio; on Linux, just run make.
* On Linux, you need to run `sudo make install` in order to use VTK in the geohazardvis CMake setup.

#### Compile Libzeug
* `git clone https://github.com/hpicgs/libzeug/`
* checkout the commit referenced in README.md in this repository: `git checkout xxxxxx`
* create a "build" subfolder
* Run `cmake-gui`; put your Libzeug-source and -binary dirs into the respective input lines.
* Click configure; now CMake asks you for a generator:
    * On Linux, use Makefiles
    * On Windows, you should select "Visual Studio 12 Win64" or "Visual Studio 12 2013 Win64", depending on your CMake version.
* Now you should get a long list of red marked configuration options (and no errors in the lower output panel).
* On Windows: Search for `CMAKE_INSTALL_PREFIX` and set it to your `LIBZEUG_DIR`

It makes things easier if you install Libzeug as Debug and Release build. On Linux, you can achieve this by setting CMAKE_BUILD_TYPE in the CMake gui to Debug, compiling and install it and then doing the same for CMAKE_BUILD_TYPE Release. On Windows, you can just switch the build type in Visual Studio and install Libzeug with both.
* So on Linux: set `CMAKE_BUILD_TYPE` (Debug or Release)
* Click "generate", and then compile Libzeug (make or Visual Studio)
* Install Libzeug: on Linux using `sudo make install`. In Visual Studio, right click on the "INSTALL" target and click "Build"

## Geohazardvis Setup
* `git clone https://github.com/kateyy/geohazardvis`
* create build subfolder, run CMake gui, specify source and binary folder, run configure
* Ideally, CMake will now find Qt, Libzeug and VTK automatically. Otherwise, there is probably a problem with your environment variables...
* click generate

* Compiling: on Linux, run make in the build folder; then switch to the source folder and call `./build/GeohazardVis` [or `GeohazardVisd`, for debug builds]
* On Windows: set "GeohazardVis" as the StartUp project. Then open the GeohazardVis property page, section Debugging. For "All Configuration", set "..\\.." as working directory. For each Configuration that you want to use, set "Environment" to `PATH=path_to_VTK_build\bin\CONFIGURATION_NAME;%PATH%`, replacing the CONFIGURATION_NAME respectively. That is necessary, because VTK dll's have the same names for all build types (without a d suffix for debug, as Libzeug). So if your global PATH contained on VTK dll folder, the  Geohazardvis.exe would use these dlls for all build types. And this shouldn't happen because you would then use Qt Debug and Release dlls at the same time, which makes life difficult.

* Thats all :)
