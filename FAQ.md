# Frequently Asked Questions

1. [How do I obtain the source code?](https://github.com/USDAForestService/ForestVegetationSimulator/wiki/FAQ#question-1-how-do-i-obtain-the-source-code)
2. [How do I build one of the FVS variants?](https://github.com/USDAForestService/ForestVegetationSimulator/wiki/FAQ#question-2-how-do-i-build-one-of-the-fvs-variants)
3. [The build didn't work.  Now what?](https://github.com/USDAForestService/ForestVegetationSimulator/wiki/FAQ#question-3-the-build-didnt-work-now-what)
4. [How do I get help if I encounter problems?](https://github.com/USDAForestService/ForestVegetationSimulator/wiki/FAQ#question-4-how-do-i-get-help-if-i-encounter-problems)
5. [Where can I get production release versions of the executables?](https://github.com/USDAForestService/ForestVegetationSimulator/wiki/FAQ#question-5-where-can-i-get-production-release-versions-of-the-executables)
6. [Where can I get documentation on the models used in the FVS code?](https://github.com/USDAForestService/ForestVegetationSimulator/wiki/FAQ#question-6-where-can-i-get-documentation-on-the-models-used-in-the-fvs-code)
7. [How do I make a new variant?](https://github.com/USDAForestService/ForestVegetationSimulator/wiki/FAQ#question-7-how-do-i-make-a-new-variant)

## Question 1. How do I obtain the source code?

You can checkout the source code anonymously using [Git](https://git-scm.com/),

    git clone https://github.com/USDAForestService/ForestVegetationSimulator.git

For more information, see the [Downloading Source Code](Downloading-Source-Code) page.

## Question 2. How do I build one of the FVS variants?

We currently have wiki documents describing the build process on [Unix-alike](Build-Process-in-Unix-Cmake) systems, and on Windows systems using [Visual Studio](Build-Process-in-Windows-using-Visual-Studio), [Windows with Cmake](Build-Process-in-Windows-using-Cmake), or [Windows with Make](Build-Process-in-Windows-Using-make).

Builds may be possible on other operating systems or with other compiler packages, but the processes are not documented here.

## Question 3. The build didn't work. Now what?

If your build doesn't work, that is to say, you don't get an executable on your machine, attempt to build again and redirect the make output to a debugging file:

    make FVS[variant] > FVS[variant]-make-output.txt 2>&1

You will also need to provide the operating system, which can be obtained using the output from the "uname -a" command for non-Windows platforms:

    uname -a
    Darwin macbook.local 10.8.0 Darwin Kernel Version 10.8.0: Tue Jun  7 16:32:41 PDT 2011; root:xnu-1504.15.3~1/RELEASE_X86_64 x86_64

and the `ver` command if you're using Windows:

    C:\open-fvs\trunk\bin>ver
    
    Microsoft Windows XP [Version 5.1.2600]
    
    C:\open-fvs\trunk\bin>

Once you have those two outputs, submit your problem as a new [issue](https://github.com/USDAForestService/ForestVegetationSimulator/issues).

## Question 4. How do I get help if I encounter problems?

The [Issues](https://github.com/USDAForestService/ForestVegetationSimulator/issues) page in the open-fvs site has a utility for submitting tickets describing issues. When submitting a issue, please include as much detail as possible, including the specific operating system (including the version) you are using. Refer to Question 3 for directions on getting operating system information. The FVS development team will attempt to resolve your issue.

FVS Staff also maintain a help desk email box at SM.FS.fvs-support@usda.gov which you may also use and is generally quick to answer questions.

## Question 5. Where can I get production release versions of the executables?

All of the FVS executables for Windows are available from the [FVS website](https://www.fs.usda.gov/fvs/). They are distributed in an installation package that contains all of the FVS variant executables. Executables for operating systems other than Windows are not currently distributed.

## Question 6. Where can I get documentation on the models used in the FVS code?

The FVS Variant Overviews, which are available from the [FVS website](https://www.fs.usda.gov/fvs/documents/guides.shtml), contain information and references related to the underlying models. The [Essential FVS](https://www.fs.usda.gov/fmsc/ftp/fvs/docs/gtr/EssentialFVS.pdf) document contains a great deal of more general model documentation.

## Question 7. How do I make a new variant?

The instructions for creating a new variant based on the code from an existing variant are found in the [Creating Custom Variants](Creating-Custom-Variants) wiki.
