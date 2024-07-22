# Tutorial
The goal of this tutorial is to describe how to install a setup to reverse-engineer skyrim, and show basic examples of how to do it.

## Setup
### Install Ghidra
Ghidra is an open-source java software reverse-engineering suite of tools. It will work on Windows, Linux, MacOS.
https://ghidra-sre.org/

At the time of this writing, I'm using ghidra_10.2.3_PUBLIC.

### Steamless skyrim.exe
You need to steamless the skyrim executable to be able to reverse-engineer it efficiently.
Here is the software: https://github.com/atom0s/Steamless/releases

Then apply it on your skyrim executable, produce the steamlessed version and save it. We will work on this one.

In this version of the tutorial, we'll focus on using the 1.5.97 version of the skyrim executable.

At the time of this writing, I'm using Steamless v3.0.0.12.

### Create your Ghidra project
File -> New project -> Non-Shared project -> next. For your Project directory, choose as you wish; I have set mine as C:\Games\Ghidra\SE 1.5.97
and my project name as "SE1597".

My steamlessed executable is renamed SkyrimSE1597Steamlessed.exe and put into C:\Games\Ghidra\SE 1.5.97 imports\
That way, if I want to recreate another project based on it, I know exactly where it is and which executable it is.

### Import the required files into your ghidra project
Add to your imports folder the binkw64.dll that you'll find in your skyrim executable folder.
If you have installed an ENB, you might want to add too the d3d11.dll provided with your enb executable, that you should have installed in your skyrim executable folder.

Then import in this order binkw64.dll, d3d11.dll if you wish, and your steamlessed skyrim executable.

To import them:
File -> Import -> select your file.
Choose the default options, then let ghidra import the file.

About the messages:

* "Skipping library which is the wrong architecture:": you can ignore these messages.
* "failed to create WEVTResource at [address]: Failed to resolve data length for WEVTResource": I have no idea what it means. **If you know, please let me know.**

### Set your compiler

Ghidra does not properly detect the compiler type and will mark it as `unknown`. Change it to `visualstudio:unknown`. This can be found in the Code Browser -> Edit -> Options for "Skyrim*.exe" -> Program Information -> Compiler.

After this, the `RecoverClassesFromRTTIScript.java` and related scripts should be able to analyze the exe after [auto analysis.](#rtti-demangling)

### Load the PDB files
These reverse engineered PDB files will help identify addresses, data types and attribute names. This must be done **BEFORE** auto-analysis for best results.

1. Right-click on the exe -> Open with -> CodeBrowser. Select ‘No’ when asked to analyze the program.
2. In CodeBrowser, File -> Load PDB File.
3. There is a warning below on the "Config..." button, click on it and set your symbols folder. I've set mine as "C:\Games\Ghidra\SE 1.5.97 symbols".
4. In PDB location, select your pdb/xml file, then click on Load.

#### Game specific PDBs
This will have function names and some data types.

Skyrim
* https://www.nexusmods.com/skyrimspecialedition/mods/59818?tab=files

Fallout
* https://www.nexusmods.com/fallout4/mods/64880

#### CommonLib pdbs

The latest RE work can be found in various commonlib libraries. Those PDBs may be imported to provide data structures. You will need a fixed version of Ghidra with this [commit](https://github.com/rollingrock/ghidra/pull/1)

1. Build commonlib which outputs a PDB. Most are configured to produce a PDB for everything, but try the Debug preset too.
2. Use the Ghidra script `CreatePdbXmlFilesScript.java` to convert to XML. (needed due to a bug importing PDBs directly).
3. Optionally clean up the name space to avoid Commonlib namespaces like `RE`. See https://github.com/Starfield-Reverse-Engineering/CommonLibSF/pull/221/files for an example.
4. If you've previously imported a PDB, you will need to go to `Edit` -> `Options for "[whatever]EXE"` -> `Program Information` and unclick `PDB Loaded`.
5. [Load with xml file](#load-the-pdb-files).

About the messages:

* There are warnings about ghidra not being able to set things as void, and using undefined instead. Ignore them.
* Ignore the messages like this one:
`Demangler Microsoft> Apply failure (DemangledFunction: IllegalArgumentException: Defined data at address: 141509510) ?setg@?$basic_streambuf@DU?$char_traits@D@std@@@std@@IEAAXPEAD00@Z"`

_To Be Confirmed:_

* _should we import the system dlls like kernel32.dll that ghidra complains about having not found them?_
* _Should we use other options than the default options when importing a file?_
* _I wonder about the "Config..." button warning. Should we have configured ghidra a certain way first? Check in the ghidra doc._
* _Is it really ok to just ignore those warnings? If you know the answers to these questions, please let me know._

### Analyze the executable
In CodeBrowser, Analysis -> Auto-Analyze
Use the defaults option, and launch the analysis. Wait (around 10 minutes on my computer (10900KF cpu)).
File -> Save all.

### RTTI Demangling
After Auto-analysis RTTI data may be available to populate classes. It is only partially working. At a minimum, you need to modify Ghidra based on Rollingrock's up to this [latest commit](https://github.com/rollingrock/ghidra/commit/fac33ff4a037dbb04e6f6367213c1f19e372a480). This is a hack to get it to work and will eventually be PRed upstream once it's more clean. 

Run the following scripts:
1. RunRttiAnalyzerScript.java
2. FixUpRttiAnalysisScript.java
3. RecoverClassesFromRTTIScript.java (note, this can only be run once apparently).

## Reverse-engineering Skyrim
### Hooks
Mods modify skyrim behaviour through different ways: replacing resources like textures or sounds, adding plugins, or modifying directly the skyrim binary code. To modify the binary code, we declare new code which will begin when a certain memory address of the skyrim binary is attained, and will come back to (that|another?) address when it's finished running. We "hook" on these addresses.

Some mods use hardcoded addresses, for example FSMP: https://github.com/DaymareOn/hdtSMP64/blob/master/hdtSMP64/Offsets.h Some mods use address libraries:

* Address Library For SKSE Plugins: https://www.nexusmods.com/skyrimspecialedition/mods/32444
* CommonLibSSE: https://github.com/Ryan-rsm-McKenzie/CommonLibSSE
* CommonLibSSE-NG: https://github.com/CharmedBaryon/CommonLibSSE-NG
* SKSE: https://skse.silverlock.org/

For the project justifying this tutorial, I'm looking at 3 addresses for Skyrim 1.5.97 defined in the FSMP Offsets.h file above:

* 0x003D87B0: BSFaceGenNiNode_SkinAllGeometry
* 0x003D8840: BSFaceGenNiNode_SkinSingleGeometry
* BSFaceGenNiNode_SkinSingleGeometry_bug = BSFaceGenNiNode_SkinSingleGeometry + 0x96 The 2 first addresses are the beginning of two functions of the class BSFaceGenNiNode, that the FSMP code names SkinAllGeometry and SkinSingleGeometry. The class BSFaceGenNiNode has been defined by SKSE, on which FSMP is based.

# Credits
XXX

# Resources
## Skyrim
* [CommonlibSSE](https://github.com/powerof3/CommonLibSSE) - Latest SE
* [CommonlibVR](https://github.com/alandtse/CommonLibVR) - Latest VR and NG builds

### Fallout
* [CommonlibF4](https://github.com/shad0wshayd3-FO4/CommonLibF4) - Latest F4 Next Gen Update
* [CommonlibF4NG](https://github.com/alandtse/CommonLibF4) - Latest VR/Flat. Thisis meant for NG (single dll).

### Starfield
* [CommonlibSF](https://github.com/Starfield-Reverse-Engineering/CommonLibSF) - Latest Starfield

## Ghidra Scripts
* https://github.com/rollingrock/ghidraTools
* https://github.com/Thiago099/ghidra_scripts
* https://github.com/Thiago099/ghidra_scripts_fast

# TODO
* Bookmarks, comments, functions, function signatures, variables, types
* Version track to other versions (1.6.640, 1.6.353, VR)
* After done, do version tracking and do auto version analysis. That may take a few days to process though.
* There's a types.h floating on the the re server with 1.5.97 data structures from like 3 years ago to get started.
* We really need some tooling to just convert commonlib to something importable for types
* Convert the available Skyrim SE IDA rename scripts to be compatible with Ghidra. meh321 has made an IDA rename script for Skyrim SE 1.5.97.0 available in the utilities channel of the SkyrimSE RE server, and the Address Library Manager/Database will provide with rename scripts for Skyrim SE 1.6+. https://github.com/meh321/AddressLibraryDatabase
* The latest version of the Address Library Manager is available here: https://github.com/meh321/AddressLibraryManager/releases/tag/3
* look at the resources on MP reverse-engineering channel