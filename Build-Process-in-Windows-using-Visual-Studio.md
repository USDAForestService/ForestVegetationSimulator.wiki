_Don Robinson, [ESSA Technologies](http://www.essa.com), February 2026_

### UPDATE: This page is being updated to reflect the development of modern tools to build, develop and debug FVS variants. The early versions of Visual Studio 2010 and Intel 2011 compiler available (and expensive) in 2010 are now virtually impossible to find, and the forthcoming update will document the use of tools that are now free: Visual Studio 2022 (Version 17), Intel OneAPI (Version 2025.3) and Cmake (Version 4.2.1). The content on this page is currently in **DRAFT** format. We expect to have a finalized update available by the end of March, 2026, at which point this note will be removed.

This wiki documents the process of setting things up on a Windows PC so you can build, develop, test and debug FVS executables from the source files in the FVS repository. This page describes the use of the Microsoft Visual Studio environment and related tools described below, and has been tested to create 64-bit programs under Windows 11. Other configurations may be possible, but only the 64-bit builds made with Visual Studio 2022 under Windows 11 have been tested. For more information on the build process, including information for builds on other platforms please refer to [building FVS in a Unix environment](Build-Process-in-Unix-Cmake), [building in Windows with Cmake](Build-Process-in-Windows-using-Cmake) or the [FAQ](FAQ).

## Contents

* Getting the Necessary Tools
* Getting the Source Files
* Building the Visual Studio Solution (SLN) with Cmake
* Building the Executable for Development &amp; Debugging
* Building the Executable in Batch
* Redistributables
* Switching Between CMake Build Systems

## Getting the Necessary Tools

You will need Administrator privileges to install the necessary tools, so ensure you have that before proceeding.

You will need Administrator privileges to install the necessary tools, so ensure you have that before proceeding. Three free software tools are all required:  **Microsoft Visual Studio 2022** (abbreviated here as “VS22”), **Intel OneAPI** and **Cmake**. Because these 3 software tools interact with one another and because each is under continuous and quasi-independent development, there is no guarantee that arbitrary combinations of all releases of all tools - past present and future - will work together. Moreover, the developers of these tools may make earlier versions unavailable or hard to find once they release a new version. For all these reasons we strongly recommend using the versions noted on this page. The executable files referred to in the hyperlinks have all been downloaded from the official download page and reposted to our private location, and have been tested and shown to work together. It is sometimes possible to have different versions of each tool installed (e.g. Visual Studio 2017 and 2022), but we caution that this adds complexity to the configuration of your computer, and this page does not describe those situations or problems that may occur. To ensure the integration of Visual Studio, Intel OneAPI and Cmake, you should follow the installation sequence shown below. Installing Visual Studio  before the Intel toolkit is critical because the Intel installer detects existing Visual Studio versions as it installs the necessary IDE plug-ins and compiler integrations. Installation of Cmake does not depend on either Visual Studio or Intel products.

**Visual Studio 2022 (Version 17)  ([Download](https://drive.google.com/file/d/1b7FPzjbwSCqv84JGsb5oXTT97_JlmSGZ/view?usp=sharing))**
Click on the filename to begin installation. During the installation of Visual Studio you will be presented with options to include a variety of components. You should select the option “Desktop Development with C++”, which insures that the underlying C/C++ compiler tools and other components are installed. This option is required for the subsequent installation of Intel OneAPI to work with Windows. 

**Intel OneAPI  (Version 2025.3.0) ([Download](https://drive.google.com/file/d/1DGBBZ9SLXScAZBi03FT4p08qOpDY3-v2/view?usp=sharing))**
Click on the filename to begin installation. During the installation of OneAPI you will need to check the box verifying that you have VS22 installed. This will ensure that the IDE linkages are provided by Intel to Visual Studio. Next ensure that you are installing both the Base Toolkit and the HPC Toolkit. The Base Toolkit is a prerequisite for most other Intel components and includes the necessary core libraries. The HPC Toolkit is needed to include the Fortran and C++ compilers.

**Cmake (Version 4.2.1) ([Download](https://drive.google.com/file/d/138z8K3YfcU1AnqpeF8IHF7A3aw8iYpjY/view?usp=sharing))**
Click on the filename to begin installation. This Cmake release supports the most recent versions of VS22 and Intel OneAPI. During installation, use the option to “C++ Cmake tools for Windows” to integrate with the Visual Studio. If requested, select the option the “Add Cmake to the system PATH”.

Your development work will likely mean that you will eventually merge your work into the trunk code. Please see the [Testing](Testing) wiki to learn about the requirements for testing model behavior prior to integrating code. Note that creating and running FVS tests requires the following (Unix) utilities: `make, echo, grep, diff` and `rm`.

## Getting the Source Files

Please visit [Downloading Source Code](Downloading-Source-Code) to find out about Git clients and the FVS code base.

In the case of the two Canadian FVS variants (FVS-BC and FVS-ON) the source code is not currently synchronized with the GitHub code base and cannot be forked or cloned from the official repository. If you want to build either of these variants the relevant FVS code base is found at this [link](https://drive.google.com/drive/folders/14pqzy46Iys2z7xw7pugH_bBSHBY6VrOS?usp=sharing).

Using either GitHub or the stand-alone Canadian variant repository as your source, the FVS code can be downloaded to your local computer as described on the [Downloading Source Code](Downloading-Source-Code) page. For consistency the examples on this page assume that you place the base of the source code in this directory.

C:/code-repositories/ForestVegetationSimulator

## Building the Visual Studio Solution (SLN) with Cmake

With Windows Explorer navigate to the directory holding the FVS code base and open a command prompt terminal window  (commonly Windows PowerShell). Assuming you have the FVS code base installed as shown above, navigate to the `/bin` directory.
 
C:/code-repositories/ForestVegetationSimulator/bin

Once you have navigated to this directory you are ready to use Cmake to create a VS22 solution file. Unlike the other FVS build-systems the Cmake build-chain does not currently build the entire suite of FVS variants. Only one variant is built at a time. To build the 64-bit version of an FVS variant there are two steps to follow. First, if you want to build a solution for a specific FVS variant and not the default FVS-BC variant, edit Line 22 of the file CMakeLists.txt, substituting the variant you wish to build (e.g., changing FVSbc_sourceList.txt to FVSpn_sourceList.txt to build the FVS-PN variant:

20   # --- 2. VARIANT PROCESSING LOGIC ---<br />
21   # Define which variant to build (e.g., FVSpn, FVSbc)<br />
22   file(GLOB tobuild FVSbc_sourceList.txt)<br />

Next, type the following at the command line (including the '.' at the end):

Cmake -G"Visual Studio 17 2022" .

Cmake will then begin to build the environment and tools for VS22 for the chosen variant. If this does not happen automatically, please post the problem so that it can be resolved. As the VS22 solution is created, the command-line environment will echo a number of actions and internal checks.

-- CMake version: 4.2.1<br />
-- Building FVS for Windows (Visual Studio/Intel)<br />
-- Selecting Windows SDK version 10.0.26100.0 to target Windows 10.0.26200.<br />
-- The C compiler identification is MSVC 19.44.35222.0<br />
-- The CXX compiler identification is MSVC 19.44.35222.0<br />
-- The Fortran compiler identification is IntelLLVM 2025.3.0 with MSVC-like command-line<br />
-- Detecting C compiler ABI info<br />
-- Detecting C compiler ABI info - done<br />
-- Check for working C compiler: C:/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.44.35207/bin/Hostx64/x64/cl.exe - skipped<br />
-- Detecting C compile features<br />
-- Detecting C compile features - done<br />
-- Detecting CXX compiler ABI info<br />
-- Detecting CXX compiler ABI info - done<br />
-- Check for working CXX compiler: C:/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.44.35207/bin/Hostx64/x64/cl.exe - skipped<br />
-- Detecting CXX compile features<br />
-- Detecting CXX compile features - done<br />
-- Detecting Fortran compiler ABI info<br />
-- Detecting Fortran compiler ABI info - done<br />
-- Determine Intel Fortran Compiler Implicit Link Path<br />
-- Determine Intel Fortran Compiler Implicit Link Path - done<br />
-- Check for working Fortran compiler: C:/Program Files (x86)/Intel/oneAPI/compiler/2025.3/bin/ifx.exe - skipped<br />
-- Configuring done (84.7s)<br />
-- Generating done (1.5s)<br />
-- Build files have been written to: C:/code-repositories/ForestVegetationSimulator/bin/FVSbc_CmakeDir<br />
-- Configuring done (86.9s)<br />
-- Generating done (0.4s)<br />
-- Build files have been written to: C:/code-repositories/ForestVegetationSimulator/bin<br />

Either of these Cmake commands will begin the creation of VS2010 solution files (suffix: SLN) for _all_ FVS variants, depending on how the GLOB tobuild command is set up in CMakeLists.txt. In Visual Studio parlance, a "solution" creates one or more software systems based on projects that are the components of the solution. In this case of FVS, an executable file is the principal software system that is created, but 3 component DLLs are also created. Each variant's SLN will be placed in a sub-directory whose name is based on the variant name. The example below shows the q-flavor (SQLite version 3) for the FVS-BC variant:

    \MyFvsFiles\trunk\bin\qFVSbc_CmakeDir

FVS variant subdirectories are named with the pattern `FVS**_CmakeDir`, where  `**` is a 2-letter abbreviation for the variant (e.g., 2-letters `ie` for Inland Empire or `ls` for Lake States).

Cmake utilizes two kinds of files to create to create each SLN file. First, it uses a master script file called **CMakeLists.txt** to control the creation of each variant SLN. (You are welcome to inspect this file, but editing it is not recommended for beginners.) This master script file utilizes a set of about 20 files in turn - one for each variant - with names like 'FVSbc_sourceList.txt'. These files need to exist in the `trunk\bin` directory in order to build the variants.

As Cmake creates each variant SLN you will see something like this:

    -- Building for: Visual Studio 10
    -- tobuild = <...>/trunk/bin/FVSbc_sourceList.txt
    -- Building FVS variant with VS10/Intel
    -- The C compiler identification is MSVC 16.0.40219.1
    -- Check for working C compiler using: Visual Studio 10
    -- Check for working C compiler using: Visual Studio 10 -- works
    -- Detecting C compiler ABI info
    -- Detecting C compiler ABI info - done
    -- Check for working Fortran compiler using: Visual Studio 10
    -- Check for working Fortran compiler using: Visual Studio 10  -- works
    -- Detecting Fortran compiler ABI info
    -- Detecting Fortran compiler ABI info - done
    -- Determine Intel Fortran Compiler Implicit Link Path
    -- Determine Intel Fortran Compiler Implicit Link Path -- done
    -- Checking whether ifort supports Fortran 90
    -- Checking whether ifort supports Fortran 90 -- yes
    -- slfn = FVSbc_sourceList.txt prgName= FVSbc
    -- FVSvariant = FVSbc
    -- Configuring done
    -- Generating done
    -- Build files have been written to: <...>/trunk/bin/FVSbc_CmakeDir
    -- Configuring done
    -- Generating done
    -- Build files have been written to: <...>/trunk/bin

When that is complete, you can proceed to customize each variant SLN file to build FVS. You only need to repeat the step of creating an SLN file if the underlying set of FVS source files change. Afterward, you can just rebuild the variants you need, based on periodic updates to the source code.

## Building the Executable for Development &amp; Debugging

Using Windows Explorer, navigate to the directory containing the variant SLN file you wish to work with. In the example that follows the BC variant (`bc`) is used throughout, and the SLN file will be located here:

    \MyFvsFiles\trunk\bin\FVSbc_CmakeDir\FVS.sln

Double-click on FVS.sln to start Visual Studio. After it starts you will see that the Solution contains the sub-projects shown below:

**Project Name** | **Exclude After 1st Build** | **Language** | **Output**
---------------- | --------------------------- | ------------ | ----------
All_BUILD        | Yes (optional)              | \-           | \-
FVS_bc          | No                          | FORTRAN      | **_FVS_bc.dll_**
FVSbc           | No                          | FORTRAN      | **_FVSbc.exe_**
FVSfofem         | No                          | C/C++            | **_FVSfofem.dll_**
FVSsql           | No                          | C            | _**FVSsql.dll**_
ZERO_CHECK       | Yes (optional)              | \-           | \-

The Visual Studio Solution Explorer tree control will let you see each project component. You can navigate around this tree control to locate source code of various kinds. The bulk of the FVS code will be in the FVS_bc project.

Before trying to compile the FVSbc variant you should right-click the **FVSbc** project and select **Set as StartUp Project**. It will then appear in bold font (as shown above). Note that the FVSbc project is different from the FVS_bc project. The first of these builds the final executable; the second builds the DLL which contains most of the model code (and is linked to the executable, along with other DLL components).

**This feature of Cmake could use some improvement** The Cmake program does not automatically place the F77 include files in the proper sequence needed to compile correctly. To correct this, you will probably need to edit the order in which these files are accessed. To do this for the BC variant, right click on the FVS_bc component and select Properties > Fortran > General > Additional Include Directories. The select the Edit... option from the drop-down list and re-order the include files as shown below. The moved block of line is shown in bold face:

    C:\open-fvs\trunk\bin\FVSbc_CmakeDir
    C:\open-fvs\trunk\bin\FVSbc_CmakeDir\$(ConfigurationName)
    C:\open-fvs\trunk\bin\FVSbc_CmakeDir\..\..\canada\bc
    C:\open-fvs\trunk\bin\FVSbc_CmakeDir\..\..\canada\bc\$(ConfigurationName)
    C:\open-fvs\trunk\bin\FVSbc_CmakeDir\..\..\common
    C:\open-fvs\trunk\bin\FVSbc_CmakeDir\..\..\common\$(ConfigurationName)**

When you start Visual Studio, the first build of the variant should include all projects, but subsequent builds do not need to repeatedly perform the same internal checks. An example of a component that can be excluded after the first build is ZERO_CHECK. This  component only needs to be created once. In Visual Studio such non-essential projects can be unloaded by right-clicking the project and selecting **Unload Project** after the first successful build.  The image shown above shows these to run-once sub-projects as unloaded. After unloading, you can also remove the unloaded projects if you wish.

It is often helpful to further automate the coding and debugging process by providing a response file that reproduces the file names entered by typing at the command line, making it unnecessary to repeatedly type input and output file names. This is easy to do by creating a response file using any valid file name (e.g. 'qbc01.rsp'). Then right-click the FVSbc project in the Solution Explorer tree and select **Properties**. From the tree-control highlight **Debugging** and modify the Command Arguments to provide input redirection.

## Building the Executable in Batch

Assuming you have a command-prompt in this directory:

    \MyFvsFiles\trunk\bin

you can run the command-line batch file shown below to compile Release versions of all variants in the \bin sub-directory. If you wish to modify this batch file for a subset of variants or Debug versions, please make a copy and use your copy.

    BuildAll_VS10.bat

## Redistributables

FVS executables created with VS2010/Intel - the EXE and 3 DLLs - can be freely distributed to others. If these are provided to users who do not have the Intel Fortran compiler installed (or whose components cannot be found by the PATH variable), the following files will need to be provided. When provided, they can be copied into the directory containing the FVS executable. Please note the restriction on distributing certain _Debug_ DLLs.

**Component**    | **Debug** | **Release** | **Redistributable**
-----------------|-----------|-------------| -------------------
libifcoremd.dll  | X         | X   | Yes
libifcoremdd.dll | X         |             | No
libifportmd.dll  | X         | X           | Yes
libmmdd.dll      | X         |             | No
libmmd.dll       | X         | X           | Yes
svml_dispmd.dll  | X         | X           | Yes

On a default Intel installation building a _32-bit_ version of FVS, the release-mode redistributables can be found in one of these locations:

    C:\Program Files\Common Files\Intel\Shared Libraries\redist\ia32\compiler
    C:\Program Files\Common Files\Intel\ComposerXE-2011\redist\ia32\compiler

On a default Intel installation building a _64-bit_ version of FVS, the release-mode redistributables can be found here:

    C:\Program Files (x86)\Intel\Composer XE\redist\intel64\compiler

The 32- or 64-bit DLL redistributables must match the 32- or 64-bit version of FVS.

## Switching Between CMake Build Systems

Most of the time you will probably only want to build Visual Studio Solution (SLN) files. However, developers will  sometimes need to test their code on a non-VS2010 system like [MinGW](Build-Process-in-Windows-using-MinGW) or switch between 32- and 64-bit builds. If you need to do this, you should remove these files and directories before attempting to build with an alternative toolchain:

    directory: CMakeFiles
    file: cmake_install.cmake
    file: CMakeCache.txt

These files and directories contain information that is stored by CMake the first time it is run, and will "lock" CMake into always creating VS2010 solutions. Removing them allows CMake to create other kinds of build systems.

## Working with Databases

FVS has recently been updated to adopt the [SQLite](https://www.sqlite.org) open-source database format. SQLite is the standard database used by all the q-flavor variants  (the name of the master file that contains all the variant's source code filenames begins with the letter 'q').  If you wish to interact with a SQLite database, no special drivers are needed; only the q-flavor compiled model. You may need to work with 3rd party  tools to work with SQLite databases.

Earlier non-q versions  can interact with many common database formats: SQL, MS Access, MS Excel and probably others using the ODBC protocols. These non-q flavors require special ODBC software drivers to enable input and output, and there are some limitations based on combinations of operating system, FVS tool chain and 32/64 bit versions of drivers. In all cases, there is a greater chance of first-time success if there is consistency in the use of 32- or 64-bit components, as these are the configurations that have been tested. That said, FVS support for  legacy non-q database I/O is receiving less emphasis than the q-flavor variants using SQLite. If you wish to interact with a SQL database file using a 32- or 64-bit VS2010/Intel build of FVS, 32- and 64-bit versions of the **SQLite3** database software for can be found [here](http://www.ch-werner.de/sqliteodbc). Installation of this software creates a System DSN ODBC driver that can interact with SQLite3 databases having a default `.db` filename suffix.  If 32- or 64-bit Microsoft Office software is installed on your computer, it is also possible to interact directly with Excel and Access files, as described in the FVS Database Extension [documentation](https://www.fs.usda.gov/fmsc/ftp/fvs/docs/gtr/DBSUserGuide.pdf). This documentation also describes how to customize database connection parameters. It may be possible to mix 32- and 64-bit versions of FVS and Microsoft Office drivers, but this has not been tested. The Windows OS does not permit simultaneous installation of both 32- and 64-bit ODBC drivers for Excel or Access.
