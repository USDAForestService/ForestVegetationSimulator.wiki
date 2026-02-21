_Don Robinson, [ESSA Technologies](http://www.essa.com), February 2026_

**UPDATE**<br/> 
_This page is being updated to reflect the development of modern Visual Studio tools to build, develop and debug FVS variants. Early versions of Visual Studio 2010 and the companion Intel 2011 Fortran compiler originally developed to work with FVS are now virtually impossible to find, and this update will document the use of current free tools: Visual Studio 2022 (Version 17), Intel OneAPI (Version 2025.3) and Cmake (Version 4.2.1). The content on this page is currently in **DRAFT** format. We expect to have a finalized update available by the end of March, 2026, at which point this note will be removed._

This wiki documents the process of using Microsoft Visual Studio 2022 on a Windows PC so you can build, develop, test and debug FVS executables from the source files. The installation and configuration of the Visual Studio environment and related tools are described below, and create 64-bit FVS variants under Windows 10/11. Other software configurations may be possible, but only the 64-bit builds made with Visual Studio 2022 under Windows 10/11 have been tested. For more information on the build process, including information for builds on other platforms please refer to [building FVS in a Unix environment](Build-Process-in-Unix-Cmake), [building in Windows with Cmake](Build-Process-in-Windows-using-Cmake) or the [FAQ](FAQ).

## Contents

* Getting the Necessary Tools
* Getting the Source Files
* Building the Visual Studio Solution (SLN) with Cmake
* Building the Executable for Development &amp; Debugging
* Building the Executable in Batch
* Redistributables
* Switching Between CMake Build Systems

## Getting the Necessary Tools

You will need Administrator privileges to install the necessary tools, so ensure you have that before proceeding. You will also need about 5gb of storage for the install packs and installed software. Finally, the install packs listed below are stored on a Google drive and you may see virus-related warnings before downloading. 

Visual Studio provides a modern, intuitive and powerful environment for developing and debugging FVS. Three free software tools are required:  **Microsoft Visual Studio 2022** (abbreviated here as “VS22”), **Intel OneAPI** and **Cmake**. Because these tools depend on one another and because each is under continuous and quasi-independent development, there is no guarantee that arbitrary combinations of all releases of all tools - past present and future - will work together. Moreover, the developers of these tools may make earlier versions unavailable or hard to find once they release a new version. For all these reasons we strongly recommend using the versions noted on this page. The executable files referred to in the hyperlinks below have all been downloaded from the official download page and reposted to our private location, and have been tested and shown to work together. It is sometimes possible to have different versions of a tool installed (e.g. Visual Studio 2017 and 2022), but we caution that this adds complexity to the configuration of your computer, and this page does not describe those situations or problems that may occur.

To ensure the smooth integration of Visual Studio, Intel OneAPI and Cmake, you should follow the installation sequence shown below. Installing Visual Studio _**before**_ the Intel toolkit is critical because the Intel installer detects existing Visual Studio versions as it installs the necessary IDE plug-ins and compiler integrations. Installation of Cmake does not depend on either Visual Studio or Intel products being installed beforehand.

**Visual Studio 2022 (Version 17)  ([Download](https://drive.google.com/file/d/1b7FPzjbwSCqv84JGsb5oXTT97_JlmSGZ/view?usp=sharing))**
Click on the filename to begin installation. During the installation of Visual Studio you will be presented with options to include a variety of components. You should select the option “Desktop Development with C++”, which insures that the underlying C/C++ compiler tools and other components are installed. This option is required for the subsequent installation of Intel OneAPI to work with Windows. 

**Intel OneAPI  (Version 2025.3.0) ([Download](https://drive.google.com/file/d/1DGBBZ9SLXScAZBi03FT4p08qOpDY3-v2/view?usp=sharing))**
Click on the filename to begin installation. During the installation of OneAPI you will need to check the box verifying that you have VS22 installed. This will ensure that the IDE linkages are provided by Intel to Visual Studio. Next ensure that you are installing both the Base Toolkit and the HPC Toolkit. The Base Toolkit is a prerequisite for most other Intel components and includes the necessary core libraries. The HPC Toolkit is needed to include the Fortran and C++ compilers.

**Cmake (Version 4.2.1) ([Download](https://drive.google.com/file/d/138z8K3YfcU1AnqpeF8IHF7A3aw8iYpjY/view?usp=sharing))**
Click on the filename to begin installation. This Cmake release supports the most recent versions of VS22 and Intel OneAPI. During installation, select the option “C++ Cmake tools for Windows” to enable integration with Visual Studio. If requested, select the option the “Add Cmake to the system PATH”.

Your development work will likely mean that you will eventually merge your work into the trunk code. Please see the [Testing](Testing) wiki to learn about the requirements for testing model behavior prior to integrating code. Note that creating and running FVS tests requires the following (Unix) utilities: `make, echo, grep, diff` and `rm`.

Also note that FVS builds made with `make` remain the gold standard for FVS users and integration with FVSonline. Builds made with Visual Studio must therefore provide the same responses to the test cases.

## Getting the Source Files

Please visit [Downloading Source Code](Downloading-Source-Code) to find out about Git clients and the FVS code base.

In the case of the two Canadian FVS variants (FVS-BC and FVS-ON) the source code is not currently synchronized with the GitHub code base and cannot be forked or cloned from the official repository. If you want to build either of these variants the relevant FVS code base is found at this [link](https://drive.google.com/drive/folders/14pqzy46Iys2z7xw7pugH_bBSHBY6VrOS?usp=sharing).

Using either GitHub or the stand-alone Canadian variant repository as your source, the FVS code can be downloaded to your local computer as described on the [Downloading Source Code](Downloading-Source-Code) page. For consistency the examples on this page assume that you place the base of the source code in this directory.

C:/code-repositories/ForestVegetationSimulator

## Building the Visual Studio Solution (SLN) with Cmake

With Windows Explorer navigate to the directory holding the FVS code base and open a command prompt terminal window  (commonly Windows PowerShell). Assuming you have the FVS code base installed as shown above, navigate to the `/bin` directory.
 
C:/code-repositories/ForestVegetationSimulator/bin

Once you have navigated to this directory you are ready to use Cmake to create a VS22 solution file. Unlike the other FVS build-systems the Cmake build-chain does not currently build the entire suite of FVS variants. Only one variant is built at a time. To build the 64-bit version of an FVS variant there are two steps to follow. First, if you want to build a solution for a specific FVS variant and not the default FVS-BC variant, edit Line 22 of the file **CMakeLists.txt**, substituting the line to create variant you wish to build (e.g., changing FVSbc_sourceList.txt to FVSpn_sourceList.txt to build the FVS-PN variant):

20   # --- 2. VARIANT PROCESSING LOGIC ---<br />
21   # Define which variant to build (e.g., FVSpn, FVSbc)<br />
22   file(GLOB tobuild **FVSbc_sourceList.txt**)<br />

Next, type the following at the command line (including the '.' at the end):

    cmake -G"Visual Studio 17 2022" .

Cmake will then begin to build the environment and tools for VS22 for the chosen variant. If this does not happen automatically, please post the problem so that it can be resolved. As the VS22 solution is created, the command-line environment will echo a number of actions and internal checks. (Long lines below have been truncated.)

-- CMake version: 4.2.1<br />
-- Building FVS for Windows (Visual Studio/Intel)<br />
-- Selecting Windows SDK version 10.0.26100.0 to target Windows 10.0.26200.<br />
-- The C compiler identification is MSVC 19.44.35222.0<br />
-- The CXX compiler identification is MSVC 19.44.35222.0<br />
-- The Fortran compiler identification is IntelLLVM 2025.3.0 with MSVC-like command-line<br />
-- Detecting C compiler ABI info<br />
-- Detecting C compiler ABI info - done<br />
-- Check for working C compiler: C:/Program Files/Microsoft Visual Studio/2022/... <br />
-- Detecting C compile features<br />
-- Detecting C compile features - done<br />
-- Detecting CXX compiler ABI info<br />
-- Detecting CXX compiler ABI info - done<br />
-- Check for working CXX compiler: C:/Program Files/Microsoft Visual Studio/2022/... <br />
-- Detecting CXX compile features<br />
-- Detecting CXX compile features - done<br />
-- Detecting Fortran compiler ABI info<br />
-- Detecting Fortran compiler ABI info - done<br />
-- Determine Intel Fortran Compiler Implicit Link Path<br />
-- Determine Intel Fortran Compiler Implicit Link Path - done<br />
-- Check for working Fortran compiler: C:/Program Files (x86)/Intel/oneAPI/compiler/... <br />
-- Configuring done (84.7s)<br />
-- Generating done (1.5s)<br />
-- Build files have been written to: C:/code-repositories/ForestVegetationSimulator... <br />
-- Configuring done (86.9s)<br />
-- Generating done (0.4s)<br />
-- Build files have been written to: C:/code-repositories/ForestVegetationSimulator/bin<br />

In Visual Studio parlance a "solution" (file suffix: SLN) is a master file that orchestrates the compiling of the FVS source files into component DLLs, ultimately creating an executable program. Cmake creates FVS variant subdirectories named with the pattern `FVS**_CmakeDir`, where  `**` is a 2-letter abbreviation for the variant (e.g., `bc` for BC or `pn` for Pacific Northwest). In this example the variant SLN is created and placed here:
 
C:/code-repositories/ForestVegetationSimulator/bin/FVSbc_CmakeDir
 
Cmake utilizes two kinds of input files to create each SLN file. First, it uses a master script file called **CMakeLists.txt** (already described) to control the creation of variant SLNs. Second it uses a file that lists all the source code files needed by the variant. In this example the source code listing file is **FVSbc_sourceList.txt**. These two files should not be edited without having a backup!

## Building the Executable for Development &amp; Debugging

Once the SLN has been created you can proceed to customizing the environment for development and debugging. Using Windows Explorer, navigate to the directory containing the variant SLN file you wish to work with. In the example that follows the BC variant (`bc`) is used throughout, and the SLN file will be located here:

C:/code-repositories/ForestVegetationSimulator/bin/FVSbc_CmakeDir/FVS.sln

Double-click on FVS.sln to start Visual Studio. After it starts you will see that the Solution contains the sub-projects shown below:

**Project Name**        | **Language** | **Output**
----------------------- | ------------ | ----------
CMakePredefinedTargets  | \-           | \-
FVS_bc                  | FORTRAN      | FVS_bc.dll
FVSbc                   | FORTRAN      | FVSbc.exe
FVSfofem                | C/C++        | FVSfofem.dll
FVSsql                  | C            | FVSsql.dll

The first listed project is CMakePredefinedTargets. It is used by Visual Studio and Cmake to perform internal checks and should be left as-is. The four 4 later projects beginning with ‘FVS’ contain the source code for the variant. The Visual Studio Solution Explorer tree control will let you see and interact with the source code in each project component. The bulk of the FVS code is in the _FVS\_bc_ project, with _FVSfofem_ holding many parts of the FFE and _FVSsql_ holding code that controls low-level connections for SQLite database connectivity. Note that the _FVSbc_ project is different from the _FVS\_bc_ project. The first builds the final executable; the second builds the DLL which contains most of the model code and is linked to the executable, along with other DLL components.
 
After building the variant with Visual Studio (from the menu: Build > Build Solution) it is easy to speed up the coding and debugging process by providing a response file that incorporates the file names and responses usually entered by typing at the command line. This is easy to do by creating a response file using any valid file name (e.g., 'qbc01.rsp') or alternatively by providing [command-line arguments](https://github.com/USDAForestService/ForestVegetationSimulator/wiki/FVS-Command-Line). To set this up, right-click the _FVSbc_ project in the Solution Explorer tree and select **Properties**. From the tree-control highlight **Debugging** and modify the Command Arguments to provide input redirection. 
## Redistributables
 
FVS executables created with Visual Studio can be distributed to others, but the complexity of the environment and under-the-hood Intel libraries make it challenging. A better approach is to work with common source code and testing files.
 
## Switching Between CMake Build Systems
 
Most of the time you will probably only want to build Visual Studio Solution (SLN) files. However, developers may sometimes need to test their code on a non Visual Studio environment like [MinGW](Build-Process-in-Windows-using-MinGW). If you need to do this, you should remove these files and directories before attempting to use CMake to build with an alternative toolchain:
 
    directory: CMakeFiles
    file: cmake_install.cmake
    file: CMakeCache.txt
 
These files and directories contain information that is stored by CMake the first time it is run, and will "lock" CMake into always creating VS22 solutions. Removing them allows CMake to create other kinds of build systems.
 
