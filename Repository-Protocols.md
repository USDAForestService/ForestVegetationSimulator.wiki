## INTRODUCTION

The Forest Vegetation Simulator (FVS) source code is comprised of thousands of source files in dozens of directories. This document outlines the protocols for use of the open-fvs repository, which houses all of those files and directories. All users are expected to follow these protocols.

Please note that all FVS code is in the public domain, which means it is available to everyone. The open-fvs repository was set up so that anyone who visits can view and download code from anywhere within the repository.

If you are new to GitHub, [GitHub Docs](https://docs.github.com/en) has several articles and tutorials for getting started.  For working internally and externally as a collaborator, please pay special attention to the sections on:

* [Forking a Repository](https://docs.github.com/en/get-started/quickstart/fork-a-repo)
* [Syncing a fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork)
* [Contributing to projects](https://docs.github.com/en/get-started/quickstart/contributing-to-projects)

## REPOSITORY AND CODE OVERVIEW

### Repository Type

The open-fvs repository is a Git repository. The best way to obtain the source code is through Git client software. References to several Git packages, along with instructions for obtaining the source code, can be found in the [Downloading Source Code](Downloading-Source-Code) wiki document.

### Repository Permissions

The open-fvs repository is administered by a group of **Administrators**. The Administrators are the only ones who can assign permissions to users.

Anyone can access and download source code from any part of the repository. However, only those who have been designated by an Administrator as at least having **Write** permissions are able to commit (or upload) code changes to the repository. Everyone designated with **write** permissions are expected to know and follow the protocols outlined in this document. If you need the ability to commit code changes, submit an issue through this site and explain why you need this capability. The **Administrators** will decide whether or not to grant your request. The Administrators reserve the right to deny permissions and to revoke permissions at any time for any reason.

The term **Custodian** is used throughout this document to refer to a developer who oversees a particular part of the repository. There may be more than one Custodian for a particular part of the repository. A Custodian is designated with at least **write** permissions. A Custodian for an area doesn’t have any more permissions in that area than any other developer.

Users without repository permissions can still contribute to the open-fvs project by creating a fork of this repository in their personal GitHub space.  Users would then add this repository as an upstream remote to keep their local repository updated with the official code base.  Edits made to users local forks can be included in the official repository by making 'Pull Requests' to the `open-dev` branch.  These pull requests will be reviewed by the open-fvs team, and a decision made on it inclusion in the official repository.  More information regarding this process can be obtained by reviewing the [GitHub Quickstart Guide](https://docs.github.com/en/get-started/quickstart), particularly the sections on [forking a repository](https://docs.github.com/en/get-started/quickstart/fork-a-repo), and [Contributing to projects](https://docs.github.com/en/get-started/quickstart/contributing-to-projects).

### Multiple-Use Source Code Files

FVS is comprised of a more than twenty geographic variants. A variant is a set of source code designed to represent a particular geographic area. All of the variants operate in a similar fashion, but each contains elements that are specific to its particular geographic range. For example, a particular variant recognizes only those tree species within its geographic range, and has geographically appropriate algorithms for things like tree growth and mortality.

The source code in the open-fvs repository can be compiled to build any of the FVS variant executables or shared libraries. Some of the source code files in the repository are used to build only one specific variant. Other source code files are used in the builds for multiple variants, or even all variants. Still others may be optionally included to add a particular extension to the base model.

Because some source code files are used in the builds of multiple variants, it is extremely important to note that any modifications you make to one source code file could potentially affect many, or even all, of the variants. You need to know the extent to which each source code file is used in the builds in order to minimize the risk of unintended consequences. The best way to find out which source code files are used in which builds is to look at the source list files included in the repository.

### Source List Files

The build processes discussed in the Build Process wiki documents rely on source list files. These are simple text files that contain filenames and relative pathnames for all of the source code files used to build a particular FVS variant executable. Each potential executable has its own source list file. If you were to change the name or location of a source code file, you would also need to edit all of the source list files accordingly.  Similarly, if you added a source code file, or deleted one, you would need to edit the source list files accordingly. So you can see that any sort of change to the repository files can have effects on many things.

### Programming Languages

The FVS source code is written in ANSI standard Fortran and C. This means FVS executables can be built for any operating system for which a suitable compiler exists. It is ***extremely*** important that this capability be maintained. If there is a chance that your code modifications will eventually be incorporated into the production FVS code base, you ***must*** stick to these languages, and you ***must*** adhere to the protocols used in the existing FVS code.

This does not, however, mean that there can be no interaction with other languages. Code has been written, and will likely continue to be written, to allow FVS to interface with products written in other languages. This code is typically **not** incorporated into the production FVS code base, but it may reside in the repository in an area designated for it by an Administrator. The custodian of this type of code remains responsible for keeping it compatible with the current FVS code.

## DIRECTORY STRUCTURE

The open-fvs repository is set up as the primary source code repository for FVS. It is meant to allow for collaborative application development. Repository terminology is (appropriately) based on a tree. The repository itself is the tree, and it has a trunk and branches.

You need to be careful to work only in your designated part of the repository. Each developer or group of developers is typically given a specific repository directory, known as a branch, to store the source code they modify or develop. A Developer or group of Developers for whom the branch was created becomes the Custodian of that branch. You should typically work **only** within branches created specifically for you.  New branches are typically created to work on a new feature or issue and should be named in a manner that easily identifies the central purpose of that particular branch.

Teams member will then merge their branches into `ESSAdev`, or `FMSCdev`.  These branches will then be merged into the 'open-dev' branch.  Once the `open-dev` branch is stable, updates will then be merged into the `staging` branch.  Once the `staging` branch is ready for the next release, it will be merged into `main` and finally into `FMSCrelease`.  Therefore, the `main` and `FMSCrelease` branches should only ever contain viable, tested code meant for release.  

The overall structure of the open-fvs repository is described below. Different levels within the repository structure are discussed in separate sections.

### Tree-Level Branching, Tags, Releases, and Packages

The tree level is the top level in the repository. There are several different branches at this level.

**main** - The `main` branch contains the main set of source code from which all subordinate sets of code originated. It contains the most recent stable source code, makefiles, tests, and test outputs. There may be source code contained in `main` that is not yet available in the executables distributed through the FVS website (<http://www.fs.usda.gov/fvs>). Administrators are typically the **only** ones who commit code to `main`, and only after it has passed a series of tests. You should **not** commit code directly to `main` unless an Administrator has given you prior explicit approval to do so.

**FMSCrelease** - The `FMSCrelease` branch contains the source code from which the executables are created.  It is updated from the `main` branch on a quarterly basis and should be the source for `Release Tags`.  

**branches** -  `branches` are subdirectories created for a particular developer to store edited source code. The developer for whom a branch was created will be referred to as its custodian. Each branch was originally created as an copy of `main`. You should commit code only to branches for which you are the custodian, or branches for which you have been given the explicit permission of their custodian to commit code. You should **not** commit code to other branches, other directories, or to `main`. Custodians are responsible for all maintenance of their branches, including keeping them updated with edits made to `main`.

The workflow for branches for team developers will be as follows:
`feature-issue-name` ==> `ESSAdev` or `FMSCdev`

External collaborators should make pull requests of from their fork of the official repository to the `open-dev` branch.

The **Administrators** or assigned custodian will then merge these updates into `open-dev`.  The `open-dev` branch will frequently be merged into `staging` once testing how show the source code in `open-dev` is suitable.

External contributors and collaborators should only make pull requests for their work to be merged into the `open-dev` branch unless other agreements have been made.

**tags** - The `tags` directory contains several copies of `FMSCrelease` as well as other branches as they existed on a particular date or point in development. The `tag` name reflects the date or version number when the tag was created. For example, the `tags` directory named 2012-04-22 is a copy of `main` as it existed on April 22, 2012. The `tags` are created **only** by an **Administrator**, and once created they should **not** be edited in any way.

**Other** - There may be other branches at the tree level in the repository. These were created for special auxiliary projects, and may not be derived from `main`. You should **not** modify any auxiliary directory unless you are its custodian or you have been granted explicit permission from the custodian to do so. If you need to modify the files in one of the auxiliary directories for which you are not the custodian, contact an Administrator to be put in contact with the directory custodian.

### First-Level Subdirectories

Within the tree-level branches are a number of subdirectories, which, in turn, contain files and/or additional subdirectories. The subdirectories immediately within the tree-level branches will be referred to as first-level subdirectories. The subdirectories within the first-level subdirectories will be referred to as second-level, and so on.

As stated earlier, the `main` branch contains the official set of code, and the `branches` were originally created as copies of `main`, so the subdirectory structure in each branch was originally identical to that in `main`. The subdirectory structure described below is for `main`, but it should be fairly universal for branches and tags.

There are many first-level subdirectories. Most were set up to contain source code for a particular part of the FVS model. In this way, related code files are located in the same subdirectory. The subdirectory name is an abbreviated indicator of the part of the model to which its code pertains. For example, the subdirectory named `dbs` contains source code for the database model. It’s not always practical to keep related source code files in the same subdirectory, but you should make every attempt to maintain this type of logical order when modifying code in your branch.

Several of the first-level subdirectories are discussed below. Some have been grouped for discussion purposes.

**common** - The first-level subdirectory `common` contains declarations of variables and arrays used throughout the FVS code as globals. All files in `common` have filenames in all caps, and filename extensions of .F77. This is in contrast to the Fortran source code files in other subdirectories, which have filenames in all lowercase and extensions of .f. The files in the first-level `common` subdirectory are universal in that they can be included in the build for any geographic variant executable. There are other `common` subdirectories within some of the other first-level subdirectories. Those contain declarations of global variables and arrays used in particular variants or model components. Source code files in `common` subdirectories should be reserved **only** for global declarations.

**base** - The `base` subdirectory contains source code used to build the base model of FVS. The files in `base` are universal in that there is nothing in their source code that limits their use to a subset of geographic variants. The files could potentially be used to build any variant. If you modify source code in `base` you should make every attempt to keep it applicable to all variants. If you have to modify a source code file so that it is specific only to a subset of variants, you should move that source code file out of `base` and into the appropriate variant-specific directory. You should also move the original, unedited file to an appropriate variant-specific directory. Contact an Administrator if you are unsure of the appropriate locations for files. You will need to edit the affected source list files to reflect the new file locations.

**Variant-specific subdirectories** - Many of the subdirectories have names with the two-letter designation for a geographic variant of FVS. For example, the subdirectory named `ie` refers to the Inland Empire variant of FVS. Source code contained in the variant-specific subdirectories is used only to build that specific variant or a group of related variants. For information on the FVS variants and their two-letter designations, refer to the FVS website (<https://www.fs.usda.gov/fvs/whatis>).

**Extension subdirectories** - A number of the subdirectories contain source code for an FVS extension. Extensions are model segments that are typically optional to include in an executable. For example, many of the variants can be built with extensions that simulate the effects of insects or disease. The Essential FVS document, available from the FVS website (<https://www.fs.usda.gov/fvs/documents/guides.shtml>), describes the various extensions. For information about the various insect and disease extensions and the variants to which they apply, refer to the Forest Health Protection website (<https://www.fs.usda.gov/foresthealth/applied-sciences/fvs-models>).

There are a few special subdirectories that do not contain source code, and they are described below.

**bin** - The `bin` subdirectory does not contain source code. It contains files used to build executables. The procedure used to build executables is described in the Build Process wiki documents. Developers may need to modify the FVSxx_sourceList.txt files in their branch (where xx is the variant designation), but the files in `main` should **not** be updated. When builds are completed, your local `bin` directory may contain additional subdirectories and files related to the builds, including the executable files. These subdirectories and the files they contain should not be uploaded to the open-fvs repository.

**changeNotes** - The changeNotes subdirectory does not contain source code. It contains text files describing changes made to the source code. These files may be valuable to developers when trying to determine when particular features were changed in the code. You should **not** modify the changeNotes subdirectory in `main` unless an Administrator has given you explicit permission to do so.

**tests** - The `tests` subdirectory does not contain source code. It contains subdirectories and files needed to run tests on executables built with modified code. The required testing process is described in the [Testing](Testing) wiki document.

## PROTOCOLS FOR DOWNLOADING AND UPLOADING FILES

Git client software should always be used when downloading or uploading repository files. Git software has a versioning system, so it knows when files have been modified. Using Git software allows for reverting to previous versions of files if something goes wrong. Refer to the [Downloading Source Code](Downloading-Source-Code) wiki document for instructions for downloading and uploading files.

You will most likely download a local copy of just a part of the repository. For example, you may want a local copy of `main` or your branch. This is accomplished through the Git client software using the `checkout` feature (or equivalent). If you will be working in a branch, you can check out just that branch, creating a local copy of it on your computer. For example if `main` is your current working branch and you wish to create a new branch to work in you would issue the following command.  

     git checkout -b NEW-BRANCH-NAME

To checkout a existing branch you would use the same command, without the `-b flag`.

     git checkout EXISTING-BRANCH-NAME

There is usually no need to check out the every branch withing a repository, which contains tens of thousands of files.

Once you have the local copy of part of the repository, you can automatically download only the files newer than the ones you already have. This is accomplished through the Git client software using the `fetch` and `merge` feature (or equivalent). This will update your local files with any newer files contained in the repository. Protocols related to the update process are provided in the next section of this document.

Uploading files from your local copy to the repository is accomplished through the Git client software using the Commit feature (or equivalent). This will update your local repository with any newer files contained in your local working tree copy. You should always include a “commit note” whenever you commit source code files. Commit notes describe what has been edited, and they make it easier to track down the source of problems encountered later. Once all commits to your local repository have been made, you will need to push the changes up to GitHub.  Protocols related to the commit process are provided in the next section of this document.

## PROTOCOLS FOR WORKING IN A BRANCH

Unless you have been given explicit permission from an Administrator, you should **never** commit code changes directly to `main`. You should only commit to your own branch or to a branch for which you have explicit permission from the custodian to commit code.

If you are a custodian for a branch or if you have explicit permission from a custodian, you are free to modify the files in that branch and commit your edited source code to it. If you don’t have this type of access to a branch, work with an Administrator to obtain access or to create a branch for your project.

All code committed to the repository should be free from known errors and should be capable of building the related executables on at least one operating system prior to being committed. In other words, we don’t want code in the repository that results in known errors or fails to compile or build correctly functioning executables. This protocol allows developers to assume that any failure in the compile or build process or any error in execution was introduced with new edits and did not already exist prior to those edits.

If you are working with other developers on a project, you should all use a common branch to reduce the risk of conflicts that can arise when attempting to merge source code developed separately.

The custodian of a branch should routinely merge `main` into a local copy of the branch to obtain any edits that have been committed to `main`, and then commit the newly updated local copy of the branch to the repository so the branch on the repository contains the updated code as well. This will help to ensure that all updates obtained from that branch are up to date with the latest `main` code.

Before you begin a project that will edit or use source code, it is best to update your local copy of the repository to obtain an exact copy of your branch as it exists in the repository. The easiest way to ensure that your code exactly matches the repository is to simply checkout a new copy of the branch. If you had been working on a prior project with the branch code, it may contain unversioned files that you wish to retain for your project records. In this case, you may prefer to change the name your working copy folder and save it with its associated project. There are also temporary/intermediary folders and files used during the executable build process that contain copies of source files and object files that are unnecessary to retain. These are the `…_buildDir` folders in the bin folder and can be deleted directly or by using the makefile in bin. To use the makefile to clean the repository, while at the command prompt in the bin folder enter command:

     make clean

 Temporary folder and object files will be removed and any other extraneous files will remain. For additional information regarding makefile use, please refer to one of the Build Process wiki documents. If you wish to just start fresh and continue to use your existing working copy folder, just delete all of the files in your local copy of the branch and then use Git client software to perform an update, which will copy all repository files to your local copy.

If more than one person is working in a branch, all of you should frequently update your local copy of that branch. This will ensure that everyone is incorporating edits others have made. Git client software should be used for this operation because it will ensure that you have the newest versions of all source code files, and will allow you to access previous versions if needed. When updating your local copy of the branch, if your local copy of a file is an edited version of that same file in the repository, the local copy will be retained. If someone committed an edited version of a file that you have not edited, the edited version will be downloaded. If you have edited a file and someone has committed an edited version of the same file, merging of code is attempted automatically, but you will encounter conflicts if multiple users changed common lines of code. You may need to examine both versions to determine how to resolve the conflict and commit the resolved version to the repository.

You are encouraged to commit code modifications frequently, particularly if others are working in the same branch, but you should **always update** your local copy of the branch **before** committing anything. This will ensure that you are incorporating any edits that others have committed recently. When you have completed edits to source code files and have verified that the code will compile and build correctly functioning executables, use your Git client to update your code.  If any files are downloaded you will need to re-compile, re-build, and re-assess to assure everything still functions correctly. If things don’t build or don’t function correctly, you will need to correct any issues. When you have ensured that correctly functioning executables are built, then do another update to make sure there have been no commits since you have been testing. If none of your local files are updated, then immediately commit and push your edits to the repository. Following this procedure will minimize the possibility of conflicts during the commit process. A brief description of the changes and/or purpose of modification should always be included as a part of the commit process.

If all users of a branch perform frequent updates and commits, any potential conflicts should be easier to resolve.  Your edited code will also be updated in other people’s local copies more frequently, so as long as all branch users update their code regularly you will all be working with the most recent verified code.

Please note that all FVS code is in the public domain, which means it is available to everyone. Anyone who visits the open-fvs repository can view and download code from anywhere within the repository. This means that everyone has access to all of the code that you commit to your branch. It is very possible that someone will take your source code and modify it for their own purposes. There is no way to protect your files from others, and there are no plans to ever offer such a feature. **If you don’t want your code downloaded or viewed by others, don’t put it in this repository**.

Please note that there is no guarantee of any kind that files in the open-fvs repository are safe from deletion, corruption, unauthorized editing, malware, or any other sort of harmful content. You are strongly encouraged to keep local copies of all files you commit to the repository. Attempts are made to ensure that the files stored in the open-fvs repository are correct, complete, and up to date, but there is no guarantee of any level of correctness, completeness, or relevance of the files in the repository or of any product built or derived from these files. In other words, use files from the open-fvs repository at your own risk.

## PROTOCOLS FOR MERGING YOUR BRANCH INTO TRUNK

**Administrators** are the only ones who should ever merge branches into `main`.

Merging your branch into `main` is only required if your edited code needs to become part of the official FVS source code base and is first vetted in the `open-dev` and `staging` branches. If your code edits were made for something with a more limited scope than that, it is best to simply maintain your branch and not merge it into one of the development branches.

If you think your new or edited code might someday be merged into the official FVS source code base in `main`, it is in your best interest to contact an Administrator very early to discuss your ideas and try to ensure that your code edits will be appropriate for incorporation. As development proceeds, make sure to follow all of the coding protocols used by FVS developers.  

There is no guarantee that your code will be incorporated into FVS. The FVS staff determines what will actually be incorporated. When an developer submits a pull request to a development branch, your logic and source code will be evaluated and rigorously tested. If the FVS staff determines that logic is deemed appropriate, your code passes evaluation, and the executables built with your code pass the tests, your code might be merged into `main` by an Administrator. If your branch is merged you will most likely need to include a new text file in the `changeNotes` directory to describe the changes or additions you made. This document should follow the format in the `template.txt` file in that directory, and the file name should follow the naming convention of the other files present. Edits to your code could occur with or without your knowledge, before or after merging into `main`. The Administrators reserve the right to reject code for any reason, and to remove previously included code for any reason. Be aware that merging code into `main` means it will be included in other people’s branches as they update their code. It also means that your code may be edited by others without any notification to you.

Once a branch has been merged into `main`, the standard practice is to delete the branch. If you still have a need for your branch after merging you should let the Administrator know, and your branch can be re-created after being deleted.

## WORKFLOW PROTOCOLS

This section provides a brief list of the procedures typically followed during a project to edit the FVS source code. Many of the procedures are performed recursively, so this should not be viewed as a step-by-step set of instructions.

When you begin planning a code revision project, you need to decide whether you can use an existing branch for which you have appropriate permission. If you don’t have a branch, or if an existing branch won’t work well, you should create a new branch with a descriptive name for the major purpose of that branch.

Outside of the original creation of your branch and the potential merge of your branch back into `main` through first going through a development branch, Administrators will not perform any maintenance on your branch. To do so could have negative impacts on your project. Your branch of code is yours to manage.

Check out your repository branch to your local computer using the Git client software. If you don’t already have an Git client software package installed on your computer, install one. Refer to the [Downloading Source Code](Downloading-Source-Code) wiki for references to several Git client tools.

Work in your local copy of your branch. Unless you have been given explicit permission from an Administrator, you should **never** commit code changes directly to `main`. You should only commit to your own branch or approved development branch.

When you are preparing to make code revisions, the first step should always be to make sure you are starting with the most recent code. If `main` has been updated since your branch was created, merge `main` into the local copy of your branch of the repository. Then commit your newly updated local copy of your branch to the repository so your branch in the repository contains the updated code as well. If you need assistance with any of these steps, contact an Administrator.

Create test files and other information as needed and commit changes frequently. It is important to understand that just because a new file has been added to your local working copy, that file is not automatically added to the repository. It will only exist locally. Use Git client options to ensure that files are added or deleted from the repository. If you need assistance, contact an Administrator or review the [GItHub Quickstart Guide](https://docs.github.com/en/get-started/quickstart).

Routinely, as needed, merge `main` into your branch so that changes that have been made are included in the code in your branch. If you don’t routinely merge `main` into your branch it may be difficult to resolve conflicts that arise later when trying to merge. If you need assistance, contact an Administrator.

## CODE TESTING

All code changes should be tested to ensure they have had the intended effect without having unintended effects. One way to do this is to identify values displayed in FVS output files that should change based on the edits, and others that should not change. Build a simulation that will generate outputs that can be used to test whether the appropriate changes have occurred, making sure to include the keywords needed to generate the necessary output files. Run the simulation using an executable built with code that did not include the edits, and then run the exact same simulation using an executable built with the edited code.  Compare the outputs and make sure values have either changed appropriately (if they should have changed) or have remained the same (if that should not have changed).

The each branch should contain a `tests` directory, which contains the standard tests conducted by the FVS staff when edits have been made to the source code. Subdirectories have been set up primarily for different FVS variants. Each of these subfolders contains the files necessary to conduct the testing. Refer to the [Testing](Testing) wiki for more information.
