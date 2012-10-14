RhinoCommon supports a build "flavor" that allows it to be a .NET SDK for the OpenNURBS library (www.opennurbs.org).  This allows you to write .NET applications that can read/write the .3dm file format and since you have access to the full source debug down to every little piece of code.

**NOTE: This is NOT meant for any Rhino plug-in development.  You should only be using this library if you are attempting to read/write 3dm files from an application other than Rhino!**

When built for OpenNURBS, RhinoCommon compiles will consist of two DLLs

1. Rhino3dmIO.DLL (C# DLL which .NET applications would reference)
1. rhino3dmio_native.DLL (Native C++ DLL which includes all of the opennurbs library)

Rhino3dmIO.DLL uses pInvoke to call C functions exported from rhino3dmio_native.DLL in order to do most of the "heavy lifting" in OpenNURBS. Make sure that both of these DLLs are in the same directory when used as a reference in your .NET application.

Currently, the only tested and supported compiled for the following process is Visual Studio 2010

# Steps
1. Get all of the source code for the RhinoCommon project on github (https://github.com/mcneel/rhinocommon)
1. Download the OpenNURBS C++ toolkit (www.opennurbs.org).  Unzip the source code and place it in the directory named opennurbs.  This is located in the RhinoCommon project under rhinocommon/c/opennurbs
1. Open the Rhino3dmIO.sln in Visual Studio 2010.  This solution contains the C# and C++ projects needed along with sample C# console applications for testing.  You should now be able to compile and test the samples.

If you have any questions, do not hesitate to contact me (steve@mcneel.com)