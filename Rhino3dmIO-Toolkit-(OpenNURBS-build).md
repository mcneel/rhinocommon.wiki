RhinoCommon supports a build "flavor" that allows it to be a .NET SDK for the OpenNURBS library (www.opennurbs.org).  This allows you to write .NET applications that can read/write the .3dm file format and since you have access to the full source debug down to every little piece of code.

**NOTE: This is NOT meant for any Rhino plug-in development.  You should only be using this library if you are attempting to read/write 3dm files from an application other than Rhino!**

When built for OpenNURBS, RhinoCommon compiles will consist of two DLLs

1. Rhino3dmIO.DLL (C# DLL which .NET applications would reference)
1. rhino3dmio_native.DLL (Native C++ DLL which includes all of the opennurbs library)

Rhino3dmIO.DLL uses pInvoke to call C functions exported from rhino3dmio_native.DLL in order to do most of the "heavy lifting" in OpenNURBS. Make sure that both of these DLLs are in the same directory when used as a reference in your .NET application.

There are two ways to use the Rhino3dmIO Toolkit.  You can either compile from the source code for maximum flexibility or you can install the Rhino3dmIO NuGet package into your project for simplicity.  

### Steps to compile from source
note: Currently, the only tested and supported compiled for the following process is Visual Studio 2010

1. Get all of the source code for the RhinoCommon project on github (https://github.com/mcneel/rhinocommon)
1. Download the OpenNURBS C++ toolkit (www.opennurbs.org).  Unzip the source code and place it in the directory named opennurbs.  This is located in the RhinoCommon project under rhinocommon/c/opennurbs
1. Open the Rhino3dmIO.sln in Visual Studio 2010.  This solution contains the C# and C++ projects needed along with sample C# console applications for testing.  You should now be able to compile and test the samples.

### Steps to install the NuGet package
  1. Install the NuGet package manager, if you haven't already, by following the instructions [here](http://docs.nuget.org/docs/start-here/installing-nuget).
  2. Right-Click your project file in Solution Explorer and select "Manage NuGet Packages ...".
  3. On the left side of the dialog expand the "Online" option and select nuget.org.
  4. In the top right search box type "Rhino3dmIO" and click on a Rhino3dmIO.dll option (there are 3: x86, x64, and AnyCPU) and click on the "Install" button.
  5. Close the Manage NuGet Packages dialog. The Nuget package is installed and ready to use.  

Changes that were made:  
  - the Rhino3dmIO NuGet package is  installed in your project
  - the project references the Rhino3dmIO assembly
  - the project's Post-build event has been modified so the rhino3dmio_native.dll gets copied to the same output directory as Rhino3dmIO.dll when the project is built.

If you have any questions, do not hesitate to contact me (steve@mcneel.com)