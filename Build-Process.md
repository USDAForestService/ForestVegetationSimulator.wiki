# Build Processes
Under Construction
The Wiki Page provide a compendium on four build process for FVS.  Use the links immediately below to jump to the build process of interest.
* MinGW
* RTools
* Unix
* Visual Studios

# The Build Process in Windows using MinGW

_Don Robinson, [ESSA](http://www.essa.com) Technologies, July 2019_

This wiki documents the process of setting things up on a Windows PC so you can build FVS executables from the source files in the open-fvs repository. Builds of _32-bit_ versions have been tested on a clean WinXP SP3 VM; _64-bit_ builds have been tested on a clean Win7 SP1 VM. For more information on the build process, including information for builds on other platforms please refer to [BuildProcess_UnixAlike](BuildProcess_UnixAlike), [BuildProcess_VisualStudio](BuildProcess_VisualStudio), or the [FAQ](FAQ). 

# Contents

  * The Build Process in Windows using MinGW
  * Contents
    * Getting the Necessary Tools
    * Getting the Source Files
    * Building the MinGW Makefile with Cmake
    * Building the Executable for Development &amp; Debugging
    * Building the Executable in Batch
    * Redistributables
    * Switching Between CMake Build Systems
    * Working with Databases

## Getting the Necessary Tools

You will need Administrator privileges to install the necessary tools, so ensure you have that before proceeding. 

You will need to install the **MinGW (Minimalist GNU for Windows)** system. Information about MinGW can be found at [www.mingw.org](http://www.mingw.org/)

If you are planning on running FVS tests, refer to the Tests wiki page to see additional MingGW components that you may wish to install. After selecting the components you need, they can be downloaded and installed by choosing "Installation &gt; Update Catalogue" from the Installation Manager menu. This will download and install the additional utilities to the MinGW installation directory. 

Once the install has begun you will be asked to select 5 options: 

  1. Version: most recent (e.g. 4.9.0) 
  2. Architecture: x86_64 
  3. Threads: posix 
  4. Exception: seh 
  5. Build revision: most recent (e.g. 1) 

These 5 options have been tested but others may also work. 

You will also need to modify the PATH environment variable. For _32-bit_ builds, add the MinGW directory, which by default is: 
    
    C:\MinGW\bin

For _64-bit_ builds, add the MinGW directory to the PATH, which by default (using the 5 selections above) is: 
    
    C:\Program Files\mingw-w64\x86_64-4.9.0-posix-seh-rt_v3-rev1\mingw64\bin

One way to do this is to right-click the _My Computer_ icon on the Windows desktop and select Properties. Click the Advanced tab, then the Environment Variables button. Locate **PATH** or **Path** from either the User variables or System variables, then click Edit. At the end of the current set of PATH directories add "; C:\MinGW\bin" (in the 32-bit case). Then click OK buttons until you get back to the desktop. 

You will also need to install the **Cmake** software, which can be found at [http://cmake.org](http://cmake.org/cmake/resources/software.html). Download and install the latest version. The Cmake build steps described below have been tested with CMake _Version 2.8_, using _Version 4.8.1_ language compilers installed by MinGW. 

Your development work will likely mean that you will eventually merge your work into the trunk code. Please see the [Testing](Testing) wiki to learn about the requirements for testing model behavior prior to integrating code. Note that creating and running FVS tests requires the following (Unix) utilities: `make, echo, grep, diff` and `rm`. 

## Getting the Source Files

Please visit [Downloading-Source-Code](Downloading-Source-Code) to find out about Git clients and the FVS code base. 

## Building the MinGW Makefile with Cmake

Open a DOS Command Window and navigate to the directory which contains the FVS code base. If you aren't familiar with the command prompt, click Start &gt; (All) Programs &gt; Accessories &gt; Command Prompt and the Command Window should open to your personal directory. Assuming you have the FVS code base installed as described under [Downloading-Source-Code](Downloading-Source-Code), use the `cd` command to navigate to the `trunk\bin` directory inside the directory into which you checked out the open-fvs files. If you had placed the files into a directory called `MyFvsFiles` you would type the command as shown below. 
    
    cd \MyFvsFiles\trunk\bin

Once you have navigated to the correct directory you are ready to use Cmake to create the MinGW Makefile. If MinGW is installed, Cmake should automatically detect it and build the Makefile for each FVS variant. (If this does not happen automatically, please post the problem so that it can be resolved.) 

At the command line type (don't forget the '.' at the end!) 
    
    cmake -G"MinGW Makefiles" .

This will begin the creation of MinGW makefiles for _all_ FVS variants. Each variant's Makefile will be placed in a sub-directory like this 
    
    \MyFvsFiles\trunk\bin\FVSie_CmakeDir

FVS variant subdirectories are named with the pattern `FVS**_CmakeDir`, where `**` is a 2-letter abbreviation for the variant (e.g., 2-letters `ie` for Inland Empire or `ls` for Lake States) . 

Cmake utilizes two kinds of files to create each variant makefile. First, it uses a master script file called **CMakeLists.txt** to control the creation of the makefile. (You are welcome to inspect this file, but editing it is not recommended for beginners.) This master script file utilizes a set of about 20 files in turn - one for each variant - with names like 'FVSie_sourceList.txt'. These files need to exist in the `trunk\bin` directory in order to build the variants. 

As Cmake creates each variant makefile you will see something like this: 
    
    -- Building FVS variant with MinGW
    -- tobuild = <...>/trunk/bin/FVSie_sourceList.txt
    -- The C compiler identification is GNU 4.8.1
    -- The CXX compiler identification is GNU 4.8.1
    -- The Fortran compiler identification is GNU
    -- Check for working C compiler: C:/MinGW/bin/gcc.exe
    -- Check for working C compiler: C:/MinGW/bin/gcc.exe -- works
    -- Detecting C compiler ABI info
    -- Detecting C compiler ABI info - done
    -- Check for working CXX compiler: C:/MinGW/bin/g++.exe
    -- Check for working CXX compiler: C:/MinGW/bin/g++.exe -- works
    -- Detecting CXX compiler ABI info
    -- Detecting CXX compiler ABI info - done
    -- Check for working Fortran compiler: C:/MinGW/bin/gfortran.exe
    -- Check for working Fortran compiler: C:/MinGW/bin/gfortran.exe  -- works
    -- Detecting Fortran compiler ABI info
    -- Detecting Fortran compiler ABI info - done
    -- Checking whether C:/MinGW/bin/gfortran.exe supports Fortran 90
    -- Checking whether C:/MinGW/bin/gfortran.exe supports Fortran 90 -- yes
    -- slfn = FVSiec_sourceList.txt prgName= FVSie
    -- FVSvariant = FVSie
    -- Configuring done
    -- Generating done
    -- Build files have been written to: <...>/trunk/bin/FVSie_CmakeDir
    -- Configuring done
    -- Generating done
    -- Build files have been written to: <...>/trunk/bin

When that is complete, you can proceed to build FVS with the variant sub-directory. You only need to repeat the step of creating a makefile if the underlying set of FVS source files change. Afterward, you can just rebuild the variants you need, based on periodic updates to the source code. 

## Building the Executable for Development &amp; Debugging

At the command-line, `cd` to the directory containing the variant you wish to work with. In the example that follows the Inland Empire variant (ie) is used, and the makefile will be located here: 
    
    \MyFvsFiles\trunk\bin\FVSie_CmakeDir\Makefile

At the command-line, type this to begin building the executable: 
    
    mingw32-make

The make utility filename is the same for both 32- and 64-bit builds. When complete, you will find these 4 key components in the variant sub-directory: 

**Component Name**    | **Language**
----------------------|--------------
**_FVSie.exe_**      | FORTRAN 
**_libFVSfofem.dll_** | C 
**_libFVS_ie.dll_**  | FORTRAN 
**_libFVSsql.dll_**   | C 

## Building the Executable in Batch

Assuming you have a command-prompt in this directory: 
    
    \MyFvsFiles\trunk\bin

you can run the DOS batch file shown below to compile all variants in \bin sub-directory. If you wish to modify this batch file for a subset of variants, please make a copy and use your copy. 
    
    BuildAll_MinGW.bat

## Redistributables

FVS executables created with MinGW - the EXE and 3 DLLs - can be freely distributed to others. If these are provided to users who do not have the MinGW system installed (or whose components cannot be found by the PATH variable), the following files will need to be provided. When provided, they can be copied into the directory containing the FVS executable. 

**_32-bit_ Component** | **_64-bit_ Component**
-----------------------|------------------------
libgcc_s_dw2-1.dll     | libgcc_s_dw2-1.dll 
libgfortran-3.dll      | libgfortran-3.dll 
libquadmath-0.dll      | libquadmath-0.dll 
libgcc_s_seh-1.dll     | libwinpthread-1.dll 

Note that although the 32- and 64-bit build component DLLs may have the same filename, they are different binary files. 32- and 64-bit DLLs cannot be mixed. On a default _32-bit_ installation, the redistributables can be found here: 
    
    C:\MinGW\bin

On a default _64-bit_ installation the redistributables can be found here (assuming the 5 installation options described above): 
    
    C:\Program Files\mingw-w64\x86_64-4.9.0-posix-seh-rt_v3-rev1\mingw64\bin

The 32- or 64-bit DLL redistributables must match the 32- or 64-bit version of FVS. 

## Switching Between CMake Build Systems

Most of the time you will probably only want to build MinGW makefiles. However, developers may may need to test their code on a non-MinGW system like Visual Studio 2010 (see [BuildProcess_VisualStudio](BuildProcess_VisualStudio)) or switch between 32- and 64-bit builds. If you need to do this, you should remove these files and directories before attempting to build with Visual Studio: 
    
    directory: CMakeFiles
    file: cmake_install.cmake
    file: CMakeCache.txt

These files and directories contain information that is stored by CMake the first time it is run, and will "lock" CMake into always creating MinGW makefiles. Removing them allows CMake to create other kinds of build systems. 

## Working with Databases

FVS can interact with many common database formats: SQL, MS Access, MS Excel and probably others. Each of these target database formats requires special ODBC software drivers to enable input and output, and there are some limitations based on combinations of operating system, FVS tool chain and 32/64 bit versions of drivers. In all cases, there is a greater chance of first-time success if there is consistency in the use of 32- or 64-bit components, as these are the configurations that have been tested. 

If you wish to interact with a SQL database file using a 32- or 64-bit MinGW build of FVS, 32- and 64-bit versions of the **SQLite3** database software for can be found [here](http://www.ch-werner.de/sqliteodbc). Installation of this software creates a System DSN ODBC driver that can interact with SQLite3 databases having a default `.db` filename suffix. 

If 32- or 64-bit Microsoft Office software is installed on your computer, it is also possible to interact directly with Excel and Access files, as described in the FVS Database Extension [documentation](http://www.fs.fed.us/fmsc/ftp/fvs/docs/gtr/DBSUserGuide.pdf). This documentation also describes how to customize database connection parameters. It may be possible to mix 32- and 64-bit versions of FVS and Microsoft Office drivers, but this has not been tested. The Windows OS does not permit simultaneous installation of both 32- and 64-bit ODBC drivers for Excel or Access. 

# The Build Process Using Rtools

[TOC]

Rtools provides a single set of tools that includes everything you need to build FVS on Windows. This document describes the process of setting things up so you can use the Rtools toolkit to build FVS executables from the source files in the open-fvs repository. Furthermore this set of tools is used to develop and test the rFVS interface. For more information on the build process, including information for other compiler tools please refer to the other [build process wikis](https://sourceforge.net/p/open-fvs/wiki/browse_pages/) or the [FAQ](FAQ) wiki. 

## Getting The Necessary Tools

You will need the appropriate permissions (e.g., Administrator privileges in Windows) to install the necessary tools, so ensure you have that before proceeding. 

There are several different compiler packages that can be used to build the executables. The **Rtools** toolkit package will be discussed here. Refer to the appropriate wiki document for discussion of the others. Download the Rtools toolkit from <http://cran.r-project.org/bin/windows/Rtools/>. You will want to download the _latest_ Rtools package, or if you are an R user, get the version that corresponds to your version of R. 

Once you get the installer downloaded, run it. Include all Components and any Additional Tasks (check boxes to Edit system Path and Save version info to registry). Then just click through the rest of the installation. Unfortunately, when the installation is complete you may not see a program icon like those typically added with an installation. 

**NOTE**: starting with Rtools version 4.0 (and later, as of this writing) users will need to manually specify the PATH location of the directory where the  C-language and Fortran compilers are located. This no longer automatically happens during installation. As an example of how to do this in Windows 10:

1. Pull up the Control Panel using the Windows search field
2. At the upper right, find "View by:" and select 'Category' 
3. Click on "System and Security"
4. Click on "System"
5. On the right panel, click on "Advanced system settings" 
6.  Select the "Advanced" tab at the top, then click on "Environmental Variables"
7. Find the  "System Variables" window, highlight the row with the "Path" variable and click "Edit..."
8. Click "New" in the "Edit environmental variables window" that should have popped up
9. Add the directory string corresponding to the bit type of FVS you are building.  ("C:\rtools40\mingw32\bin" for 32 bit, or "C:\rtools40\mingw64\bin" for 64 bit versions of FVS)
10. Add the "C:\rtools40\usr\bin" directory string
11. Click "OK"
12. In the same "System Variables" window, confirm there is a Variable named RTOOLS40_HOME  with a Value of "C:\rtools40". This ensures the "make" command (discussed below) will work.
13. Click all "OK" buttons until you get back to the desktop.

To test for successful installation of RTools you will need to open a Command Window. For example, on Windows this is done by clicking **Start &gt; (All) Programs &gt; Accessories &gt; Command Prompt**. 

FVS requires C-language and Fortran compilers. If you have correctly installed Rtools, everything you need will be ready for you to use. To test that you have the compilers installed, you can enter these commands from the command prompt. 

At the prompt, enter the command 
    
    gcc --version

The report resulting from this command should be similar to that shown below. 

gcc (Built by Jeroen for the R-project) 8.3.0
Copyright (C) 2018 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

Make sure the version shown on the first line of the report is at least 8.3.0 

At the prompt, enter the command 
    
    gfortran --version

The report resulting from this command should be similar to that shown below. 
    
GNU Fortran (Built by Jeroen for the R-project) 8.3.0
Copyright (C) 2018 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

Make sure the version shown on the first line of the report is at least 8.3.0 

That's it. You’ve successfully installed Rtools and can now build open-fvs programs. Now that you have verified you have successfully installed RTools, the next step is to check out the source code from the Subversion repository located on sourceforge servers. 

## Getting the Source Files

The open-fvs files are stored in a Subversion (SVN) repository. You will need SVN client software to download the files. Refer to the [DownloadingSourceCode](DownloadingSourceCode) wiki document for detailed downloading instructions. 

## Building the Executables and Shared Libraries

Open a Command Window. If you don't know how to do this, refer to the "Getting the Necessary Tools" section above. 

Use the `cd` command to navigate to the `trunk/bin` directory inside the directory into which you checked out the open-fvs files. If you had placed the files into a directory called `MyFvsFiles` you would type the command as shown below. Please note that the Windows operating system requires a backslash (\\) instead of a forward slash (/) to separate directory names. Use whatever is appropriate for your operating system. 

On Windows:
    
    cd \MyFvsFiles\trunk\bin

On other operating systems:
    
    cd /MyFvsFiles/trunk/bin
    
###FVS Sqlite-Direct Programs   
 
 The FVS programs are designed to directly read input database tables of the SQlite3 type. They are built in the 64-bit architecture. 

Once you have navigated to the correct directory you are ready to make an executable. The FVS variant executables are named `FVS__`, where the `__` is the 2-letter abbreviation for the variant (e.g., `ie` for Inland Empire or `ls` for Lake States) . Executables on Windows have the filename extension `.exe` added to the base name. To make an executable, type the command `make FVS__` (or `make FVS__.exe`) with `__` replaced by the variant designation. For example, to build the Inland Empire variant you would use the appropriate command shown below. 

On Windows:
    
    make FVSie.exe

On other operating systems:
    
    make FVSie

To build the Lake States variant you would use the same command with "ie" replaced with "ls", as shown below. 

On Windows:
    
    make FVSls.exe

On other operating systems:
    
    make FVSls

The variant executable file and the shared library with the same name (e.g., FVSls.dll on Windows) are both created created in the `trunk/bin` directory in which you are currently working. 

A sourcelist file needs to exist in the `trunk/bin` directory in order to build the variants in this way. For example, the file `FVSls_sourceList.txt` allows you to use the `make` command to build the variant executable `FVSls` (`FVSls.exe` on Windows). Look in the `trunk/bin` directory to see which variants are currently available. 

To build all of the variants for which a sourcelist file exists just type `make` and do not specify a variant. This could take a long time (up to half an hour or more) to complete. 
    
    make

To remove all the programs, object files, and build directories, use the "clean" option. 
    
    make clean

If the make command does not work, you may have an issue with automatic recognition of the path to the "make" executable. That path may need to be appropriately registered (see step #10 in the above NOTE). An alternative is to supply the full path to the "make" executable in the command above.
~~~
~~~

