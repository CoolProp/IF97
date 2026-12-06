# IF97 Add-in (Wrapper) for PTC Mathcad Prime

[![GitHub release](https://img.shields.io/github/v/release/CoolProp/IF97)](https://github.com/CoolProp/IF97/releases)
  ![Static Badge](https://img.shields.io/badge/Language-C%2B%2B-blue?logo=cplusplus)

This wrapper will provide Custom Functions (user defined) in Mathcad Prime that provide the thermodynamic and transport properties for water/steam at specified state points based on the [IAPWS Industrial Formulation 1997 for the Properties of Water and Steam (IF97)](http://www.iapws.org/relguide/IF97-Rev.html).  While these properties can also be accessed through the [CoolProp add-in](https://github.com/CoolProp/CoolProp/tree/master/wrappers/MathCAD), this wrapper provides **_only_** these steam/water properties without the overhead of CoolProp.

> This wrapper has been developed and tested on Mathcad Prime 3.0 through 12.0, although only 7.0 through 12.0 are supported at this time. It **_may_** still work on **_Legacy Mathcad 15_**, but it has not been tested there since Legacy Mathcad was discontinued.

------

# Requirements

### To Use

- **OS:** **PTC Mathcad Prime** *only* runs on Windows and the latest releases only support Windows 11. [![Windows 11](https://img.shields.io/badge/Windows-11-0078D6?logo=windows11&logoColor=white)](https://www.microsoft.com/windows)

- **Mathcad Version:** PTC Mathcad Prime 3.0 or greater; however, versions 3.0 through 6.0 are deprecated, and while the add-in DLL will work with Prime 7.0 or greater, the support files are saved in version 10.0.0.0 format and will only open in Prime 10.0 or greater. [![PTC Mathcad Prime](https://img.shields.io/badge/PTC%20Mathcad%20Prime-10.0%2B-5BB73B)](https://www.ptc.com/en/products/mathcad)

### To Build

- **Compiler:** **_ONLY_** if you plan on building the IF97 wrapper (Custom Function), rather than downloading the Release DLL, you will need Microsoft Visual Studio 2022 or later, Professional or Community versions, to load the C++ solution files in the build directory. [![Visual Studio](https://img.shields.io/badge/Visual%20Studio-2022%2B-5C2D91?logo=visualstudio&logoColor=white)](https://visualstudio.microsoft.com/)

- **CMake:** CMake for Windows v3.20 or higher. [![CMake](https://img.shields.io/badge/CMake-3.20%2B-064F8C?logo=cmake&logoColor=white)](https://cmake.org/)

- **Git:** Install Git-SCM for Windows from [![Git for Windows](https://shields.io/badge/Git_for_Windows-2.43%2B-F05032)](https://gitforwindows.org/)

- **Mathcad Prime install:** The project looks for `MCADINCL.H` and `mcaduser.lib` in `C:\Program Files\PTC\Mathcad Prime X.X.X.X\Custom Functions`.  These files **must** be installed to compile the wrapper DLL.  These library and header files, *so far*, have been static and interchangeable across all Mathcad Prime versions.

------

# To Use (Pre-Built Binary Files)

- Download the IF97 binary DLL (**IF97-SI.dll**) from the CoolProp SourceForge repository using the [Nightly Build](https://sourceforge.net/projects/coolprop/files/CoolProp/nightly/MathcadPrime/IF97-only) directory or the same path under the latest [CoolProp Release](https://sourceforge.net/projects/coolprop/files/CoolProp/) (after 8.1.0).
  - Alternatively, build the Add-in DLL manually in VS2022 or later using the build instructions below.

- Install the Add-in DLL file by copying it to the **Custom Functions** folder under appropriate Mathcad Prime installation directory (e.g., `C:\Program Files\PTC\Mathcad Prime 12.0.0.0\Custom Functions`).  Each version of Mathcad Prime installed on the machine will have its own installation directory and associated **Custom Functions** folder.  Mathcad Prime will attempt to load any DLL files it finds in its own **Custom Functions** folder on startup.

  > **IMPORTANT:** Remove any previously installed version of `IF97*.dll` if it exists in the Custom Functions folder.  IF97 DLLs (e.g. `IF97.dll`, `IF97-IAPWS.dll`, etc. ) built with alternate configurations and name variations must not be loaded together as they define the same user functions in Mathcad.


- Download and view the `if97_Usage_SI.mcdx` worksheet (saved in Mathcad Prime 10 format; it requires Prime 10 or later) for examples of using the functions and the `if97_Units_SI.mcdx` include file for all function definitions.  In `if97_Usage_SI.mcdx`, update the Include object to the full or relative path of your local `if97_Units_SI.mcdx` before viewing the unit-aware examples. See `worksheets/README.md` for details.

**Optional for Usability**

- Copy the `if97_Units_SI.mcdx` file to `C:\Program Files\PTC\Mathcad Prime x.0.0.0\Custom Functions\docs` or an alternate local or shared filesystem folder.  _**Include**_ this file in any worksheet to provide unit wrapper functions for the raw IF97 functions that handle unit conversion on input parameters and return values with Mathcad units applied.  This file is maintained here in Mathcad Prime v10 format, compatible with all later versions of Mathcad Prime.

- Use the Custom Functions add-in [CustFunc](https://github.com/henningjp/CustFunc) to provide a Custom Function pop-up (by pressing `<F3>`) that gives descriptions and allows easy insertion of the raw if97_ functions as well as the unit aware wrapper functions in the `if97_Units_SI.mcdx` include file (discussed above).  The function descriptions are contained in `docs/if97_SI_EN.xml` and must be copied to the `Custom Functions\docs` folder.  Edit the XML file on line 520 to set `<params>if97_Units_SI.mcdx</params>` to the path of the downloaded Units file if it is stored in an alternate to the default location in the preceding instruction.  If `if97_IAPWS_EN.xml` is already in that folder from an earlier install, remove it first; the two catalogs describe the same functions with different units and must not be installed together.  This add-in greatly facilitates use of the IF97 add-in for Mathcad Prime by restoring the Insert Functions panel from Legacy Mathcad for Custom Functions.

------

# To Build the Custom Function Manually

Follow the build procedures below to create the IF97 add-in DLL files for Mathcad Prime.

Pre-Requisites
--------------

- See above for build pre-requisites.

## Download the IF97 Repository

- Open a Git bash window at the drive location where you want to create your local IF97 repository

- Clone the CoolProp/IF97 repository to a local repository:

    ```bash
    git clone https://github.com/CoolProp/IF97
    ```

- Change directory (cd) to the IF97 directory you just created:

    ```bash
    cd IF97
    ```

## Configure the Build for Mathcad Prime (any version above 3.0)

- Go to the top level IF97 directory and make a build directory (something like \build or \buildPrime) and change (cd) to that directory:

    ```bash
    mkdir buildPrime && cd buildPrime
    ```

- Build the makefile using CMake (Note: Mathcad Prime is 64-bit):

    ```bash
    cmake .. -DIF97_PRIME_MODULE=ON \
             -DIF97_PRIME_ROOT="C:/Program Files/PTC/Mathcad Prime 12.0.0.0" \
             -G "Visual Studio 17 2022" -A x64 \
             -DCMAKE_VERBOSE_MAKEFILE=ON
    ```
	     
	- Insert your version of Mathcad Prime in place of "12.0.0.0" (or omit to use the latest installation on the system).
    - Insert your version of Visual Studio for the `-G` option.
    - Note that Mathcad Prime is 64-bit and requires the `-A x64` switch after the generator.
    - Prior to VS 2017, use something like: `-G "Visual Studio 14 2015 Win64"`.
  
    > **NOTE:**
    > Specifying the Mathcad Prime root directory is optional.  CMake will attempt to find the most recent version of Mathcad Prime on the system and use that one to link the Mathcad Prime library and header file.  If a valid Mathcad Prime installation directory cannot be found, or you want to specify an older version on the system to link to, then supply the `-DIF97_PRIME_ROOT` flag as directed above.

    > **NOTE: Units and DLL name options (Mathcad Prime only)**
    > - `-DIF97_IAPWS_UNITS=ON` builds the add-in with IAPWS units (pressure in MPa, energy in kJ) instead of SI units (Pa, J); it replaces editing `IAPWS_UNITS` in `IF97.cpp`.
    > - `-DIF97_PRIME_DLL_NAME=<name>` sets the DLL name (default `IF97`, giving `IF97.dll`).  The name is used as the file name and in the DLL's version information, so only letters, digits, underscores, dots, and hyphens are accepted.  Windows reserved device names (`CON`, `PRN`, `AUX`, `NUL`, `COM0` to `COM9`, and `LPT0` to `LPT9`, with or without an extension) are rejected.  CoolProp's CI builds only `IF97-SI`.
    > - `IF97_PRIME_DLL_NAME` is a CMake cache variable, so reconfiguring an existing build directory keeps the earlier name unless it is passed again.  Use a separate build directory for each build, or pass both options every time.
    > - `IF97_PRIME_ROOT` only needs a `Custom Functions` folder holding `mcaduser.lib` and `MCADINCL.H`; a full Mathcad Prime installation is not required.
    > - Mathcad 15 builds ignore these options.

<br>

----
<details>
<summary><b>Legacy Mathcad Builds (click to expand)</b></summary>

Make the Build for Legacy Mathcad 15 (Discontinued by PTC)
----------------------------------------------------------

* Go to the top level IF97 directory and make a build directory (something like \build15):

    ```bash
    mkdir build15 
    cd build15
    ```

* Build the makefile using CMake (Note: Mathcad 15 is 32-bit):

    ```bash
    cmake .. -DIF97_MATHCAD15_MODULE=ON \
             -DIF97_MATHCAD15_ROOT="C:/Program Files (x86)/Mathcad/Mathcad 15" \
             -G "Visual Studio 17 2022" -A Win32 \
             -DCMAKE_VERBOSE_MAKEFILE=ON
    ```
         
	- Insert your version of Visual Studio for the -G option.  
    - Legacy Mathcad was 32-bit and requires a 32-bit add-in DLL.  
    - Prior to VS2017, use something like `-G "Visual Studio 14 2015"` as 32-bit was the default.

</details>

## Build the Project

Open the resulting IF97.sln file in Visual Studio and build the IF97 project, making sure that `Release` configuration is selected in the VS menu toolbar and that the platform is set to `x64` for use with Mathcad Prime (64-bit).  

Alternatively, you can build the dynamic library (DLL) from the command line using cmake:

   ```cmake
    cmake --build . --config Release
   ```

------
  
## Installing

Build the IF97 DLL as indicated above and then copy the wrapper files to the appropriate Mathcad Prime (or Mathcad 15) directories as follows.

- Copy the `Release\IF97.dll` file (or `Release\<name>.dll` when `IF97_PRIME_DLL_NAME` is set to `<name>`) to `C:\Program Files\PTC\Mathcad Prime 7.0.0.0\Custom Functions` or equivalent for your version of Mathcad Prime.  

  > **IMPORTANT:** Remove any previously installed version of `IF97*.dll` if it exists in the Custom Functions folder.  IF97 DLLs (e.g. `IF97.dll`, `IF97-IAPWS.dll`, etc. ) built with alternate configurations and name variations must not be loaded together as they define the same user functions in Mathcad.

Optional:

- Copy the `.\Units\if97_Units_SI.mcdx` file to a local or shared filesystem folder.  Include this file in any worksheet to provide unit-handling wrapper functions for the raw IF97 functions.  These Mathcad user functions will handle unit conversion on input parameters and return values with the correct Mathcad units applied.  This file is only provided here for Mathcad Prime v10 or later.  IF97 **_must_** be compiled with the default SI units enabled (`IAPWS_UNITS` **_not_** _defined_) for this include file to be accurate.  The include file shows the add-in in use with `if97_getvers(0)`; the IAPWS-units build appends " (IAPWS Units)" to the version string, so it is easy to tell which DLL is loaded.  

   > **WARNING:** Never install the SI and IAPWS DLLs at the same time, since they define the same functions and will conflict in Mathcad.

- For legacy **_Insert Custom Function_** capability in Mathcad Prime, download and install the [CustFunc add-in DLL](https://github.com/henningjp/CustFunc), which will provide a pop-up panel on pressing `<F3>` for inserting the custom functions into your worksheet at the cursor location.  

- For CustFunc to work with IF97, copy the `.\docs\if97_SI_EN.xml` file from this directory to `C:\Program Files\PTC\Mathcad Prime 10.0.0.0\Custom Functions\docs`; _switch out `10.0.0.0` for your working version of Mathcad Prime_.  Functions and descriptions will then be available in the Mathcad interface via **_hot-key_** `<F3>`.  See the README for the [CustFunc add-in DLL](https://github.com/henningjp/CustFunc) for further installation and usage instructions.  IF97 **_must_** be compiled with the default SI units enabled (`IAPWS_UNITS` not defined) for this XML file to be accurate.  The `INCLUDE` entry in the XML file names the units worksheet without a path, so CustFunc looks for it in the same `Custom Functions\docs` folder.  Copy `if97_Units_SI.mcdx` there, or edit line 520 of the XML file (`<params>`) to the full path of the worksheet if it is stored elsewhere.  

   > NOTE: If compiling the IF97 Add-in with `IAPWS_UNITS` defined, use the `.\Units\if97_Units_IAPWS.mcdx` file from this repository and the `.\docs\if97_IAPWS_EN.xml` file (and remove `if97_SI_EN.xml` from the `Custom Functions\docs` folder).  As above, copy `if97_Units_IAPWS.mcdx` to `Custom Functions\docs` or edit line 520 of `if97_IAPWS_EN.xml` to its full path.
  
<br>

----
<details>
<summary><b>Legacy Mathcad Installation (click to expand)</b></summary>

## Installing in Legacy Mathcad 15 (Discontinued)

- Copy the `Release\IF97.dll` file to `C:\Program Files (x86)\Mathcad\Mathcad 15\userefi` or equivalent for your version of Legacy Mathcad, replacing any existing versions of the `IF97.dll` that already exist in that directory.

- **Legacy Mathcad Only:** Copy the `.\docs\Legacy\if97_Legacy_EN.xml` to `C:\Program Files (x86)\Mathcad\Mathcad 15\doc\funcdoc`.  Functions and descriptions will then be available in the Mathcad 15 interface under Insert|Function or the Functions button on the toolbar.  

</details>

------

<br>

------

# Compiler Flags

### REGION3_NO_ITERATE

The Mathcad wrapper code uses the default iterative calculation of density in Region 3 (mostly super-critical), which is more accurate but slightly slower, but it uses the IAPWS-IF97 reverse function of T and P in Region 3 as its initial guess, resulting in 10 or fewer iterations.  When  ``REGION3_NO_ITERATE`` is defined, the code will still use the IAPWS-IF97 reverse function of T and P, but will not iterate to the exact solution, resulting in errors of around 1e-6 from all forward equations at the IAPWS-IF97 Release verification points; instead of 1e-10 or smaller when iterating.  However, it has been determined that the looser tolerance on density can result in enthalpy and entropy errors of several kJ/kg (kJ/kg/K) for pressures within about 1% of the critical point.

> **WARNING:** Defining REGION3_NO_ITERATE can make `if97_phs`, `if97_ths`, and `if97_xhs` inaccurate near the critical point. Those functions rely on determination of the saturated enthalpy boundary as a function of entropy, which can return enthalpies with an error of several kJ/kg near the critical point. These functions are unsafe to use near the critical point with this flag as they can return values in the wrong IF97 region.

### IAPWS_UNITS

The Mathcad wrapper code does **_not_** use the `IAPWS_UNITS` flag by default, leaving all input/output values in SI units.  The `IAPWS_UNITS` flag can be set to input and output IAPWS units (Pressures in MPa and energy in kJ) for easy comparison with IAPWS release documents.  This flag can be set (uncommented) in the top of the `wrapper/Mathcad/IF97.cpp` file, or by applying the `-DIF97_IAPWS_UNITS=ON` switch in the build configuration step.

> **NOTE:** Transport properties of Viscosity [Pa-s], Thermal Conductivity [W/m-K], and Surface Tension [N/m] always return values in these SI units, independent of the condition of the `IAPWS_UNITS` flag. However pressure **_input_** values **_will_** depend on the condition of the `IAPWS_UNITS` compiler flag.
