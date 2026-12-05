# IAPWS-IF97 Wrapper for Mathcad Prime 7.0 or later (64-bit)

IF97 Industrial Formulation for the properties of Water/Steam

This Mathcad Prime Add-in (Custom Function) provides direct IF97 calls for water properties.  It is the exact same backend used by CoolProp, but provided here as a stand-alone wrapper for the direct IF97 functions.

## Why?

- Water is an extremely important substance for the power industry, sometimes to the exclusion of all other materials.

- **Speed :** In addition to the extremely fast IF97 formulation, direct calls to the raw IF97 functions from Mathcad Prime can be faster than making the same calls through the CoolProp interface, even with low-level calls.  This wrapper removes the overhead of the full CoolProp package when only water properties are needed.  Low-level calls through the CoolProp `IF97` backend take about 40% longer than direct calls to the IF97 functions.  Direct calls run at about the same speed as low-level calls to the `SVDSBTL&IF97` backend (table lookup) in the CoolProp interface, without any interpolation error.  The `SVDSBTL&IF97` backend also does not implement the heat capacities (cp and cv).

<div align="center">

### Timing Between CoolProp Calls and Direct IF97 Calls <br> Prime 12, median of 5 recalculations, 4 properties h, s, rho, w
Sweep = 1,000 temperatures at 10 MPa, 4,000 values.

| Route | ms per sweep | vs direct |
| -- | --: | --: |
| Low level SVDSBTL&IF97 | 1.6 | 0.94x |
| Direct IF97 DLL | 1.7 | 1.0x |
| Low level IF97::Water | 2.3 | 1.4x |
| Low level HEOS | 7.4 | 4.4x |
| PropsSI IF97::Water | 11.9 | 7.0x |
| PropsSI HEOS (1 sweep) | 220.0 | 129.0x |
| PropsSI SVDSBTL&IF97 (100 points, scaled) | about 4,150 | about 2,400x |

</div>

- **Size :** This add-in DLL is less than 200 KB, vs. about 10 MB for the CoolProp Mathcad wrapper DLL.  The proportional memory consumed by the IF97 DLL is negligible on top of the memory footprint of Mathcad Prime itself.  This makes the loading and use of water properties within Mathcad extremely lightweight.

- **Functionality :** While there are 70+ individual functions in the IF97 DLL, Mathcad tools like [CustFunc](https://github.com/henningjp/CustFunc) exist to facilitate browsing and inserting the correct function and syntax.  Additionally, small unit wrapper functions exist to apply Mathcad units to the inputs and outputs of these functions.

# Requirements

- **OS:** **PTC Mathcad Prime** *only* runs on Windows and the latest releases only support Windows 11. [![Windows 11](https://img.shields.io/badge/Windows-11-0078D6?logo=windows11&logoColor=white)](https://www.microsoft.com/windows)

- **Mathcad Version:** PTC Mathcad Prime 3.0 or greater; however, versions 3.0 through 6.0 are deprecated and while the add-in DLL will work with any of these versions, the support files are saved in version 10.0.0.0 format and will only open in Prime 10.0 or greater. [![PTC Mathcad Prime](https://img.shields.io/badge/PTC%20Mathcad%20Prime-10.0%2B-5BB73B)](https://www.ptc.com/en/products/mathcad)

To Install the IF97 Add-in
==============================

- Download the `IF97-SI.dll` file from SourceForge and copy to "C:\\Program Files\\PTC\\Mathcad Prime `x.0.0.0`\\Custom Functions" folder, where `x.0.0.0` is replaced by the working version of Mathcad Prime on the machine.

   - Alternatively, build the DLL from the CoolProp/IF97 source following the instructions in the [IF97 Mathcad wrapper](https://github.com/CoolProp/IF97/tree/master/wrapper/Mathcad) directory on GitHub.

   > **IMPORTANT:** Remove any previously installed version of `IF97*.dll` if it exists in the Custom Functions folder.  IF97 DLLs (e.g. `IF97.dll`, `IF97-IAPWS.dll`, etc.) built with alternate configurations and name variations must not be loaded together as they define the same user functions in Mathcad.

- Download the `if97_Units_SI.mcdx` file and place it in `<Mathcad Prime Installation>\Custom Functions\docs` or an alternate local or shared filesystem folder.

- (Optional) Install the Custom Functions Add-in, [CustFunc](https://github.com/henningjp/CustFunc) and copy the associated `if97_SI_EN.xml` file to the `Custom Functions\docs` folder, creating it if it doesn't exist (this file is optional and for features in development). The [CustFunc](https://github.com/henningjp/CustFunc) add-in provides a pop-up (when pressing `<F3>`) that gives brief descriptions of each implemented function and its input parameters and facilitates inserting these functions into the worksheet.  Edit the XML file on line 520 to set `<params>if97_Units_SI.mcdx</params>` to the path of the downloaded Units file if it is stored in an alternate to the default location in the preceding instruction.

   > **IMPORTANT:** There are two versions of the xml file, `if97_SI_EN.xml` and `if97_IAPWS_EN.xml`.  These two files must not be installed together as they reference the same functions and descriptions with slightly different units in pressure and energy.  If `if97_IAPWS_EN.xml` is already in the `Custom Functions\docs` folder, remove it before installing the SI file.  The IF97 DLL and support files must be installed in only one of the following combinations:
   >
   > - `IF97-SI.dll` with `if97_Units_SI.mcdx` and `if97_SI_EN.xml`
   > - `IF97-IAPWS.dll` with `if97_Units_IAPWS.mcdx` and `if97_IAPWS_EN.xml`
   >
   > The DLL build, not its file name, determines the pairing: a DLL built from source with default settings is named `IF97.dll` but uses SI units, so it pairs with the SI files.  However, the SI versions of these files are recommended unless performing development testing for direct function comparison to the IAPWS-IF97 Release documents.

- Restart Mathcad Prime once the files are all installed.

Using the Example File
======================

The Mathcad Prime file, `if97_Usage_SI.mcdx`, demonstrates 

1. How to use the raw IF97 Mathcad Prime functions,
2. How to use the functions with Mathcad Prime Units,
3. How to call the unit wrapper functions in the `if97_Units_SI.mcdx` include file, and
4. How to make use of the optional [CustFunc](https://github.com/henningjp/CustFunc) add-in.

The worksheet files are saved in Prime 10.0 format so that they can be read in any Mathcad Prime version from 10.0 onward.

- Place the unit wrapper include file (`if97_Units_SI.mcdx`) in a reachable directory
- Open the `if97_Usage_SI.mcdx` file in Mathcad Prime
- Update the Include object to use the full path to the Units file location
> _**IMPORTANT!**_  
> Once the example file is loaded, press **`<Ctrl>-<F9>`** to force recalculation of the entire worksheet.  All IF97 functions in the example file should then evaluate properly.

- The example file covers high-level usage and function naming convention used in the Mathcad wrapper, but open and browse the `if97_Units_SI.mcdx` for a full listing of implemented IF97 functions.  Alternatively, use the [CustFunc](https://github.com/henningjp/CustFunc) add-in to provide a categorized list of the IF97 functions/descriptions for simplified worksheet insertion.