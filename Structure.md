# FVS Repository Structure

## First-Level Subdirectories

Within the directory organization are a number of subdirectories, which, in turn, contain files and/or additional subdirectories. The subdirectories at the highest level within the codebase will be referred to as first-level subdirectories. The subdirectories within the first-level subdirectories will be referred to as second-level, and so on.

There are many first-level subdirectories. Most were set up to contain source code for a particular part of the FVS model. In this way, related code files are located in the same subdirectory. The subdirectory name is an abbreviated indicator of the part of the model to which its code pertains. For example, the subdirectory named `dbs` contains source code for the database model. It’s not always practical to keep related source code files in the same subdirectory, but you should make every attempt to maintain this type of logical order when modifying code in your branch.

Several of the first-level subdirectories are discussed below. Some have been grouped for discussion purposes.

**common** - The first-level subdirectory `common` contains declarations of variables and arrays used throughout the FVS code as globals. All files in `common` have filenames in all caps, and filename extensions of .F77. This is in contrast to the Fortran source code files in other subdirectories, which have filenames in all lowercase and extensions of .f. The files in the first-level `common` subdirectory are universal in that they can be included in the build for any geographic variant executable. There are other `common` subdirectories within some of the other first-level subdirectories. Those contain declarations of global variables and arrays used in particular variants or model components. Source code files in `common` subdirectories should be reserved **only** for global declarations.

**base** - The `base` subdirectory contains source code used to build the base model of FVS. The files in `base` are universal in that there is nothing in their source code that limits their use to a subset of geographic variants. The files could potentially be used to build any variant. If you modify source code in `base` you should make every attempt to keep it applicable to all variants. If you have to modify a source code file so that it is specific only to a subset of variants, you should move that source code file out of `base` and into the appropriate variant-specific directory. You should also move the original, unedited file to an appropriate variant-specific directory. Contact an Administrator if you are unsure of the appropriate locations for files. You will need to edit the affected source list files to reflect the new file locations.

**Variant-specific subdirectories** - Many of the subdirectories have names with the two-letter designation for a geographic variant of FVS. For example, the subdirectory named `ie` refers to the Inland Empire variant of FVS. Source code contained in the variant-specific subdirectories is used only to build that specific variant or a group of related variants. For information on the FVS variants and their two-letter designations, refer to the FVS website (<https://www.fs.usda.gov/fvs/whatis>).

**Extension subdirectories** - A number of the subdirectories contain source code for an FVS extension. Extensions are model segments that are typically optional to include in an executable. For example, many of the variants can be built with extensions that simulate the effects of insects or disease. The Essential FVS document, available from the FVS website (<https://www.fs.usda.gov/managing-land/forest-management/fvs/documents/guides>), describes the various extensions. For information about the various insect and disease extensions and the variants to which they apply, refer to the Forest Health Protection website (<https://www.fs.usda.gov/science-technology/data-tools-products/forest-vegetation-simulator-models>).

There are a few special subdirectories that do not contain source code, and they are described below.

**bin** - The `bin` subdirectory does not contain source code. It contains files used to build executables. The procedure used to build executables is described in the Build Process wiki documents. Developers may need to modify the FVSxx_sourceList.txt files in their branch (where xx is the variant designation). When builds are completed, your local `bin` directory may contain additional subdirectories and files related to the builds, including the executable files. These subdirectories and the files they contain should not be uploaded to the open-fvs repository.

**changeNotes** - The changeNotes subdirectory does not contain source code. It contains text files describing changes made to the source code. These files may be valuable to developers when trying to determine when particular features were changed in the code.

**tests** - The `tests` subdirectory does not contain source code. It contains subdirectories and files needed to run tests on executables built with modified code. The required testing process is described in the [Testing](Testing) wiki document.

## APPENDIX A: Subroutine Overview

The typical FVS convention requires that file names be the same as subroutine names, and that only one subroutine is contained in a file. See **Appendix B** for a description of the organization of the FVS directory structure. The purpose of some of the primary FVS growth and mortality subroutines is described below. The bolded subroutines common throughout FVS and are not variant specific. All other subroutines are used in specific variants or in an FVS extension.

1. Run Initialization, and File Management
    * Primary:    **MAIN, FILOPN, MYOPEN**, GROHED, BLKDAT, GRINIT, SITSET
2. Process Keywords
    * Primary:    **INITRE**
    * Secondary:  **KEYRDR, KEYWDS, ERRGRO**, HABTYP, **HBDECD**, FORKOD, **SPDECD**
3. Read Input Stand and Tree Data
    * Primary:    **INTREE**
    * Secondary:  DAMCDS SPCTRN
4. Compute Initial Stand Statistics
    * Primary:    **NOTRE, DENSE, STATS**, VOLS
    * Secondary:  **SETUP**
5. Backdate densities / Dub missing data / Compute calibration statistics
    * Primary:    CRATET
    * Secondary:  DGDRIV, REGENT, CROWN, DUBSCR
6. Control Looping Over Cycles
    * Primary:    **TREGRO, GRINCR, GRADD**
7. Control of event monitor
    * Primary:    **EVMON**
8. Thinnings
    * Primary:    **CUTS**
    * Secondary:  CUTSTK
9. Grow Large Trees
    * Primary:    DGDRIV, DGF, HTGF, CROWN
    * Secondary:  HTCALC CWCALC
10. Grow Small trees
    * Primary:    REGENT
    * Secondary:  SMHTGF (Some variants)
11. Mortality
    * Primary:    MORTS
    * Secondary:  **SDICAL**, VARMRT
12. Regeneration
    * Primary:    ESTAB
    * Secondary:  REGENT
13. Volume Computation
    * Primary:    VOLS
    * Secondary:  CFVOL, BFVOL, BEHPRM, CFTOPK, BFTOPK, VARVOL, FORMCL
14. Model Output
    * Primary:   **SUMOUT, DISPLY, PRTRLS, EXTREE**

## Appendix B: Organization of the FVS Source Code

`COMMON` indicates a directory of include files that contain labeled `COMMON` blocks. This file directory immediately under the FVS file directory contains base model `COMMON` blocks used in all variants and `COMMON` blocks for some of the extensions. The `COMMON` directory under a variant specific directory (e.g. `FVS/AK/COMMON`) contains `COMMON` blocks which are specific to that variant.

All files used in an FVS executable are listed in the `fvs\bin\FVS??_sourceList.txt` files, where `??` refers to the 2-character abbreviation for the FVS variant.  E.g. the source list file for the Inland Empire variant (IE) is named `fvs\bin\FVSie_sourceList.txt`. Refer to these file lists to make sure that a subroutine is used in the variant of interest.

### Directory - Description

~~~
fvs\
├───acd			Acadian variant 
│   └───common
├───ak			Southeast Alaska / Coastal British Columbia variant 
│   └───common
├───archive
│   ├───ak          Alaska
│   ├───bgc         BioGeoChemical Extension
|   |   └───src
│   ├───fire
|   |   └───ni
|   |       └───src
│   ├───ni
|   |   └───src
│   └───PPEcommons
├───base			Base model, routines used in all variants
│   └───baseDocument
├───bin			
├───bm			Blue Mountains variant
│   └───common
├───ca			Inland California / Southern Cascades variant
│   └───common
├───canada		Canadian Variants
│   ├───bc
│   ├───bin
│   ├───fire
|   │   ├───bc
|   │   └───on
│   ├───newmist
│   └───on
├───changeNotes
├───ci			Central Idaho variant
│   └───common
├───clim		Climate Effects extension
│   ├───base
│   └───bc
├───common
├───covr		Cover (Canopy and Shrubs) extension
├───cr			Central Rockies extension
│   └───common
├───cs			Central States variant
│   └───common
├───dbs			Database extension
├───dbsqlite	Database extension converted to sqlite
├───dfb			Douglas-fir Beetle Impact extension
│   └───common
├───dftm		Douglas-fir Tussock Moth Outbreak extension
├───ec			East Cascades variant
│   └───common
├───econ		Economics extension
├───em			Eastern Montana extension
│   └───common
├───estb		Full Regeneration Establishment Model extension
├───fire		Fire and Fuels extension
│   ├───ak			Fire-related AK variant specific
│   ├───base		Fire Base
│   │   └───common
│   ├───bm			Fire-related BM variant specific 
│   ├───ca			Fire-related CA variant specific 
│   ├───cfim
│   ├───ci			Fire-related CI variant specific 
│   ├───cr			Fire-related CR variant specific 
│   ├───cs			Fire-related CS variant specific 
│   ├───ec			Fire-related EC variant specific 
│   ├───em			Fire-related EM variant specific 
│   ├───fireDocument
│   ├───fofem		First-Order Fire Effects Model
│   ├───ie			Fire-related IE variant specific 
│   ├───kt			Fire-related KT variant specific 
│   ├───ls			Fire-related LS variant specific 
│   ├───nc			Fire-related NC variant specific 
│   ├───ne			Fire-related NE variant specific 
│   ├───oc			Fire-related OC variant specific 
│   ├───op			Fire-related OP variant specific 
│   ├───pn			Fire-related PN variant specific 
│   ├───sn			Fire-related SN variant specific 
│   ├───so			Fire-related SO variant specific 
│   ├───tt			Fire-related TT variant specific 
│   ├───ut			Fire-related UT variant specific 
│   ├───vbase
│   ├───vop
|   ├───vpn
│   ├───vut
│   ├───wc			Fire-related WC variant specific 
│   └───ws			Fire-related WS variant specific 
├───ie			Inland Empire variant
│   └───common
├───kt			Kootenai/Kaniksu/Tally Lake variant
│   └───common
├───lpmpb		Lodgepole Pine Mountain Pine Beetle Impact Ext.
├───ls			Lake States variant
│   └───common
├───metric		Metric Input/Output
│   ├───ak			Metric-related AK variant specific
│   ├───base		Metric-related Base 
│   ├───clim 		Metric-related Climate extension specific 
│   ├───cr			Metric-related CR variant specific 
│   ├───dbs			Metric-related Database extension specific 
│   ├───dbsqlite	Metric-related Database extension for SQLite
│   ├───dfb			Metric-related Douglas-fir Beetle Imp. Ext.specific 
│   ├───estb		Metric-related Full Regen. Estab Model specific 
│   ├───fire		Metric-related Fire and Fuels extension specific 
│   │   ├───base
│   │   └───vbase
│   ├───ls			Metric-related LS variant specific 
│   ├───mistoe		Metric-related Dwarf Mistletoe Impact Ext. specific
│   ├───ne			Metric-related NE variant specific 
│   ├───newmist		Metric-related New Dwarf Mistletoe Ext.specific
│   ├───ni			Metric-related NI variant specific 
│   ├───ppbase		Metric-related Parallel Processing Ext. Specific 
│   ├───rd			Metric-related Wstern Root Disease Ext. specific 
│   ├───so			Metric-related SO variant specific 
│   ├───strp		Metric-related Partial Regen. Estb. Ext. specific 
│   ├───ut			Metric-related UT variant specific 
│   ├───vbase
│   ├───vdbs
│   ├───vdbsqlite
│   ├───wc			Metric-related WC variant specific 
│   └───wwpb		Metric-related West-wide Pine Beetle Ext. specific 
├───mistoe			Dwarf Mistletoe Impact extension 
├───nc			Northern California (Klamath Mountains) variant
│   └───common
├───ne			Northeast variant
│   └───common
├───oc			ORGANON Southwest variant
│   └───common
├───op			ORGANON Pacific Northwest variant
│   └───common
├───organon
├───pg			Mass storage routines
├───pn			Pacific Northwest Coast variant
│   └───common
├───rd			Western Root Disease Impact extension
│   └───src
├───sn			Southern variant
│   └───common
├───so			South Central Oregon / Northeast California variant
│   └───common
├───strp		Partial Regeneration Establishment Model extension
├───tests		Model verification testing
│   ├───APIviaR
│   ├───FVSak
│   ├───FVSbc
│   ├───FVSbm
│   ├───FVSca
│   ├───FVSci
│   ├───FVScr
│   ├───FVScs
│   ├───FVSec
│   ├───FVSem
│   ├───FVSie
│   │   └───econ
│   ├───FVSkt
│   ├───FVSls
│   ├───FVSnc
│   ├───FVSne
│   ├───FVSoc
│   ├───FVSon
│   ├───FVSop
│   ├───FVSpn
│   ├───FVSsn
│   ├───FVSso
│   ├───FVStt
│   ├───FVSut
│   ├───FVSwc
│   ├───FVSws
│   └───testSetFromFMSC
├───tt			Tetons variant
│   └───common
├───ut			Utah variant
│   └───common
├───vbase
├───vcovr
├───vdbs
├───vdbsqlite
├───vest
├───vie
├───vls
├───volume		National Cruise System 
├───vorganon
├───vso
├───vstp
├───vvolume
├───vwc
├───vws
├───wc			West Cascades variant
│   └───common
├───wpbr		White Pine Blister Rust extension
├───ws			Westside Sierra Nevada variant
│   └───common
├───wsbwe		Western Spruce Budworm extension
└───wwpb		West-wide Pine Beetle extension
~~~
